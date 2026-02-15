# Design Document: Indian Legal AI

## Overview

Indian Legal AI is an AI-powered paralegal system built on AWS serverless infrastructure, designed to democratize high-end legal analysis for independent Indian lawyers and legal aid volunteers. The system employs a Hybrid RAG (Retrieval-Augmented Generation) architecture that uniquely combines private case facts with public law corpus, enabling contextually relevant legal research and analysis.

The architecture follows an event-driven, agentic workflow pattern with two specialized agents: the Structural Reasoning Engine (Agent A) for public law research and the Case File Analyzer (Agent B) for private document analysis. This dual-agent approach ensures clear separation of concerns while enabling sophisticated cross-referencing between user case files and 70+ years of Indian judicial precedents.

Key architectural principles:
- **Serverless-First**: Zero idle costs, automatic scaling, pay-per-use model
- **Session-Based Isolation**: Temporary indices and automatic cleanup for data privacy
- **Event-Driven Processing**: S3 triggers → Lambda → OpenSearch pipeline
- **Cost-Optimized**: Target < ₹5 per query through caching and efficient embedding
- **Safety-First**: Bedrock Guardrails prevent hallucinated citations

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[Next.js Frontend<br/>AWS Amplify]
    end

    subgraph "Authentication"
        Cognito[Amazon Cognito<br/>User Pools]
    end

    subgraph "API Layer"
        APIGW[API Gateway<br/>REST + WebSocket]
    end

    subgraph "Orchestration Layer"
        BedrockAgents[Amazon Bedrock Agents]
        AgentA[Agent A:<br/>Structural Reasoning Engine<br/>Public Law Research]
        AgentB[Agent B:<br/>Case File Analyzer<br/>Private Document Analysis]
        BedrockAgents --> AgentA
        BedrockAgents --> AgentB
    end

    subgraph "LLM Layer"
        Claude[Claude 3.5 Sonnet<br/>via Bedrock]
        Guardrails[Bedrock Guardrails<br/>Citation Verification]
        Claude --> Guardrails
    end

    subgraph "Compute Layer"
        Lambda1[Lambda: Document Parser<br/>LeGen Parser]
        Lambda2[Lambda: Embedding Generator]
        Lambda3[Lambda: Chronology Extractor]
        Lambda4[Lambda: PDF Generator]
    end

    subgraph "Storage Layer"
        S3Public[S3: Public Law Corpus<br/>Read-Only]
        S3Private[S3: User Documents<br/>user-id/session-id/]
        S3Private -.Lifecycle Policy<br/>30 days.-> S3Private
    end

    subgraph "Vector Store Layer"
        OSPublic[OpenSearch Serverless<br/>public-law-index<br/>Pre-indexed, Persistent]
        OSPrivate[OpenSearch Serverless<br/>private-user-index<br/>Session-based, Temporary]
    end

    subgraph "Integration Layer"
        GCal[Google Calendar API]
        EventBridge[EventBridge<br/>Scheduled Events]
    end

    UI --> Cognito
    UI --> APIGW
    APIGW --> BedrockAgents
    BedrockAgents --> Claude
    
    AgentA --> OSPublic
    AgentB --> OSPrivate
    
    UI --> S3Private
    S3Private -->|S3 Event| Lambda1
    Lambda1 --> Lambda2
    Lambda2 --> OSPrivate
    
    BedrockAgents --> Lambda3
    BedrockAgents --> Lambda4
    
    EventBridge --> Lambda3
    Lambda3 --> GCal
    
    OSPublic -.Pre-loaded.-> S3Public

    style AgentA fill:#e1f5ff
    style AgentB fill:#fff4e1
    style OSPublic fill:#d4edda
    style OSPrivate fill:#fff3cd
    style S3Private fill:#f8d7da
```



### AWS Service Mapping

| Component | AWS Service | Purpose |
|-----------|-------------|---------|
| Frontend Hosting | AWS Amplify | Next.js deployment, CDN, CI/CD |
| Authentication | Amazon Cognito | User pools, JWT tokens, MFA |
| API Gateway | API Gateway | REST endpoints, WebSocket for real-time chat |
| Agent Orchestration | Amazon Bedrock Agents | Multi-agent coordination, tool calling |
| LLM | Amazon Bedrock (Claude 3.5 Sonnet) | Text generation, reasoning, analysis |
| Safety Layer | Bedrock Guardrails | Citation verification, content filtering |
| Document Processing | AWS Lambda (Python) | PDF parsing, text extraction |
| Embedding Generation | AWS Lambda + Bedrock | Vector embedding creation |
| Vector Database | OpenSearch Serverless | Semantic search, RAG retrieval |
| Document Storage | Amazon S3 | User uploads, public corpus |
| Event Processing | S3 Event Notifications | Trigger document processing pipeline |
| Scheduling | EventBridge | Client communication reminders |
| Monitoring | CloudWatch | Logs, metrics, alarms |
| Security | AWS KMS, IAM | Encryption, access control |
| Audit | CloudTrail | Compliance logging |

### Event-Driven Processing Flow

```mermaid
sequenceDiagram
    participant User
    participant Amplify as Next.js UI
    participant S3 as S3 Bucket
    participant Lambda1 as LeGen Parser
    participant Lambda2 as Embedder
    participant OS as OpenSearch
    participant Agent as Bedrock Agent
    participant Claude as Claude 3.5

    User->>Amplify: Upload case files (ZIP/PDF)
    Amplify->>S3: PUT /user-123/session-456/doc.pdf
    S3-->>Lambda1: S3 Event Trigger
    Lambda1->>Lambda1: Extract text from PDF
    Lambda1->>Lambda2: Send extracted text
    Lambda2->>Claude: Generate embeddings
    Claude-->>Lambda2: Return vectors
    Lambda2->>OS: Index to private-user-index<br/>(session-456)
    OS-->>Amplify: Indexing complete notification
    Amplify->>User: Documents ready for analysis
    
    User->>Amplify: Query: "Does witness testimony<br/>meet provocation criteria?"
    Amplify->>Agent: Route query
    Agent->>OS: Search private-user-index<br/>(witness testimony)
    Agent->>OS: Search public-law-index<br/>(provocation criteria)
    OS-->>Agent: Return relevant chunks
    Agent->>Claude: Generate response with context
    Claude-->>Agent: Response with citations
    Agent->>Agent: Verify citations via Guardrails
    Agent-->>Amplify: Final response
    Amplify->>User: Display answer with sources
```



## Components and Interfaces

### 1. Frontend Application (Next.js on Amplify)

**Responsibilities:**
- Render chat interface with message history
- Handle file uploads with progress tracking
- Display document sidebar with case file organization
- Render timeline view for chronologies
- Manage authentication state and token refresh
- Provide export functionality for generated content

**Key Interfaces:**
```typescript
interface ChatMessage {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  citations: Citation[];
  timestamp: Date;
}

interface Citation {
  type: 'public' | 'private';
  source: string;
  caseNumber?: string;
  year?: number;
  court?: string;
  benchStrength?: number;
  excerpt: string;
  pageNumber?: number;
}

interface DocumentUpload {
  sessionId: string;
  files: File[];
  status: 'uploading' | 'processing' | 'indexed' | 'error';
  progress: number;
}

interface ChronologyEntry {
  date: Date;
  events: string[];
  sources: string[];
  editable: boolean;
}
```

**API Endpoints:**
- `POST /api/auth/login` - Authenticate user
- `POST /api/documents/upload` - Upload case files
- `GET /api/documents/status/:sessionId` - Check indexing status
- `POST /api/chat` - Send query to hybrid RAG
- `POST /api/chronology/generate` - Generate chronology
- `POST /api/drafting/arguments` - Generate legal arguments
- `POST /api/drafting/court-docs` - Generate court-mandated pages
- `GET /api/export/:type/:id` - Export content

### 2. Authentication Service (Amazon Cognito)

**Responsibilities:**
- User registration and login
- JWT token generation and validation
- Multi-factor authentication (optional)
- Session management and timeout
- Password reset and account recovery

**Configuration:**
```json
{
  "userPoolConfig": {
    "mfaConfiguration": "OPTIONAL",
    "passwordPolicy": {
      "minimumLength": 12,
      "requireUppercase": true,
      "requireNumbers": true,
      "requireSymbols": true
    },
    "sessionTimeout": 28800,
    "tokenValidityUnits": {
      "accessToken": "hours",
      "idToken": "hours",
      "refreshToken": "days"
    }
  }
}
```

### 3. API Gateway

**Responsibilities:**
- Route HTTP requests to appropriate Lambda functions
- Maintain WebSocket connections for real-time chat
- Validate JWT tokens from Cognito
- Implement rate limiting (100 requests/hour per user)
- Transform requests/responses

**WebSocket Routes:**
- `$connect` - Establish connection with authentication
- `$disconnect` - Clean up connection state
- `sendMessage` - Send chat message
- `$default` - Handle unknown routes

### 4. Bedrock Agent Orchestrator

**Responsibilities:**
- Coordinate Agent A (Structural Reasoning Engine) and Agent B (Case File Analyzer)
- Route queries based on intent classification
- Synthesize responses from multiple agents
- Manage conversation context and memory
- Invoke Lambda tools for specialized tasks

**Agent A: Structural Reasoning Engine**

Purpose: Public law research and precedent analysis

Tools:
- `search_public_law(query, filters)` - Search public law index
- `rank_by_bench_strength(results)` - Apply hierarchical ranking
- `get_full_judgment(case_id)` - Retrieve complete judgment text
- `verify_citation(case_reference)` - Validate citation exists

**Agent B: Case File Analyzer**

Purpose: Private document analysis and fact extraction

Tools:
- `search_case_files(query, session_id)` - Search user's documents
- `extract_facts(document_id)` - Extract key facts from document
- `identify_parties(session_id)` - Extract party names
- `find_dates(session_id)` - Extract dates for chronology

**Orchestration Logic:**
```python
def route_query(query: str, session_id: str) -> Response:
    intent = classify_intent(query)
    
    if intent == "hybrid":
        # Query requires both public law and private facts
        private_context = agent_b.search_case_files(query, session_id)
        public_precedents = agent_a.search_public_law(query)
        return synthesize_response(private_context, public_precedents)
    
    elif intent == "public_law_only":
        return agent_a.search_public_law(query)
    
    elif intent == "case_analysis_only":
        return agent_b.search_case_files(query, session_id)
    
    elif intent == "chronology":
        return agent_b.find_dates(session_id)
    
    elif intent == "drafting":
        facts = agent_b.extract_facts(session_id)
        law = agent_a.search_public_law(query)
        return generate_arguments(facts, law)
```

### 5. Document Processing Pipeline

**Component: LeGen Parser (Lambda)**

Responsibilities:
- Extract text from PDF documents
- Preserve document structure (headings, paragraphs)
- Handle scanned documents with OCR
- Extract metadata (title, date, parties)

Technology: Python with PyPDF2, pdfplumber, Tesseract OCR

**Component: Embedding Generator (Lambda)**

Responsibilities:
- Chunk documents into semantic units (500 tokens with 50 token overlap)
- Generate embeddings using Bedrock (Titan Embeddings)
- Batch process for cost efficiency
- Handle embedding failures with retry logic

**Component: Indexer (Lambda)**

Responsibilities:
- Write embeddings to OpenSearch with metadata
- Create session-specific index if not exists
- Update document status in DynamoDB
- Trigger completion notification

**Processing Pipeline:**
```mermaid
graph LR
    A[S3 Upload] -->|Event| B[LeGen Parser]
    B --> C{Document Type}
    C -->|PDF| D[Extract Text]
    C -->|Scanned| E[OCR Processing]
    D --> F[Chunk Text]
    E --> F
    F --> G[Generate Embeddings]
    G --> H[Index to OpenSearch]
    H --> I[Update Status]
    I --> J[Notify User]
```

### 6. Vector Store Architecture

**Public Law Index (OpenSearch Serverless)**

Structure:
```json
{
  "index": "public-law-index",
  "mappings": {
    "properties": {
      "case_id": {"type": "keyword"},
      "case_name": {"type": "text"},
      "year": {"type": "integer"},
      "court": {"type": "keyword"},
      "bench_strength": {"type": "integer"},
      "judges": {"type": "text"},
      "content": {"type": "text"},
      "embedding": {
        "type": "knn_vector",
        "dimension": 1536
      },
      "paragraph_number": {"type": "integer"},
      "legal_principles": {"type": "text"}
    }
  }
}
```

**Private User Index (OpenSearch Serverless)**

Structure:
```json
{
  "index": "private-user-index",
  "mappings": {
    "properties": {
      "user_id": {"type": "keyword"},
      "session_id": {"type": "keyword"},
      "document_id": {"type": "keyword"},
      "document_name": {"type": "text"},
      "content": {"type": "text"},
      "embedding": {
        "type": "knn_vector",
        "dimension": 1536
      },
      "page_number": {"type": "integer"},
      "document_type": {"type": "keyword"},
      "upload_timestamp": {"type": "date"}
    }
  }
}
```

**Search Query Pattern:**
```python
def hybrid_search(query: str, user_id: str, session_id: str):
    # Generate query embedding
    query_embedding = bedrock.embed(query)
    
    # Search private documents
    private_results = opensearch.search(
        index="private-user-index",
        body={
            "query": {
                "bool": {
                    "must": [
                        {"term": {"user_id": user_id}},
                        {"term": {"session_id": session_id}},
                        {
                            "knn": {
                                "embedding": {
                                    "vector": query_embedding,
                                    "k": 5
                                }
                            }
                        }
                    ]
                }
            }
        }
    )
    
    # Search public law
    public_results = opensearch.search(
        index="public-law-index",
        body={
            "query": {
                "knn": {
                    "embedding": {
                        "vector": query_embedding,
                        "k": 10
                    }
                }
            },
            "sort": [
                {"bench_strength": {"order": "desc"}},
                {"_score": {"order": "desc"}}
            ]
        }
    )
    
    return {
        "private": private_results,
        "public": public_results
    }
```

### 7. Chronology Agent

**Responsibilities:**
- Extract dates using NER (Named Entity Recognition)
- Associate events with extracted dates
- Identify source documents for each event
- Generate interactive timeline visualization
- Support manual editing and corrections

**Implementation Approach:**
```python
def extract_chronology(session_id: str) -> List[ChronologyEntry]:
    # Retrieve all documents for session
    documents = get_session_documents(session_id)
    
    chronology = []
    
    for doc in documents:
        # Use Claude with specialized prompt for date extraction
        prompt = f"""Extract all dates and associated events from this legal document.
        Format: DATE | EVENT | SOURCE
        
        Document: {doc.content}
        """
        
        response = bedrock.invoke_claude(prompt)
        entries = parse_chronology_response(response)
        
        for entry in entries:
            chronology.append({
                "date": entry.date,
                "event": entry.event,
                "source": doc.name,
                "page": entry.page_number
            })
    
    # Sort chronologically
    chronology.sort(key=lambda x: x["date"])
    
    return chronology
```

### 8. Smart Drafting Engine

**Responsibilities:**
- Generate legal arguments combining facts and law
- Structure arguments using IRAC (Issue, Rule, Application, Conclusion)
- Cite specific paragraphs from case files
- Cite relevant precedents with proper format
- Generate court-mandated documents

**Argument Generation Flow:**
```python
def generate_legal_argument(issue: str, session_id: str) -> str:
    # Extract relevant facts from case files
    facts = agent_b.extract_facts(session_id, issue)
    
    # Find relevant legal principles
    precedents = agent_a.search_public_law(issue)
    
    # Generate structured argument
    prompt = f"""Generate a legal argument using IRAC structure:
    
    Issue: {issue}
    
    Relevant Facts:
    {facts}
    
    Relevant Precedents:
    {precedents}
    
    Structure:
    1. Issue: State the legal question
    2. Rule: Cite applicable legal principles with case law
    3. Application: Apply the rule to the facts
    4. Conclusion: State the outcome
    
    Use proper legal citation format. Quote specific paragraphs from case files.
    """
    
    argument = bedrock.invoke_claude(prompt)
    
    # Verify all citations
    verified_argument = guardrails.verify_citations(argument)
    
    return verified_argument
```

**Court Document Generation:**
```python
def generate_court_document(doc_type: str, session_id: str) -> bytes:
    if doc_type == "index":
        documents = get_session_documents(session_id)
        content = format_index(documents)
    
    elif doc_type == "memo_of_parties":
        parties = agent_b.identify_parties(session_id)
        content = format_memo_of_parties(parties)
    
    elif doc_type == "list_of_dates":
        chronology = extract_chronology(session_id)
        content = format_list_of_dates(chronology)
    
    # Generate PDF using Lambda
    pdf_bytes = lambda_pdf_generator.invoke(content)
    
    return pdf_bytes
```



## Data Models

### User Model
```typescript
interface User {
  userId: string;              // Cognito user ID
  email: string;
  name: string;
  phoneNumber?: string;
  role: 'lawyer' | 'legal_aid_volunteer';
  registrationDate: Date;
  lastLoginDate: Date;
  mfaEnabled: boolean;
  preferences: UserPreferences;
}

interface UserPreferences {
  darkMode: boolean;
  notificationSettings: {
    email: boolean;
    calendar: boolean;
    deadlineReminders: boolean;
  };
  defaultCourt: string;
  autoDeleteDays: number;      // Default: 30
}
```

### Session Model
```typescript
interface Session {
  sessionId: string;            // UUID
  userId: string;
  caseName: string;
  caseNumber?: string;
  createdAt: Date;
  lastAccessedAt: Date;
  status: 'active' | 'archived' | 'deleted';
  documents: Document[];
  indexingStatus: 'pending' | 'in_progress' | 'completed' | 'failed';
  metadata: {
    court: string;
    parties: Party[];
    caseType: string;
  };
}

interface Party {
  name: string;
  role: 'petitioner' | 'respondent' | 'appellant' | 'defendant';
}
```

### Document Model
```typescript
interface Document {
  documentId: string;           // UUID
  sessionId: string;
  userId: string;
  fileName: string;
  fileType: 'pdf' | 'docx' | 'jpg' | 'png';
  s3Key: string;                // S3 object key
  uploadedAt: Date;
  processedAt?: Date;
  status: 'uploaded' | 'processing' | 'indexed' | 'failed';
  metadata: {
    pageCount: number;
    fileSize: number;
    documentType: 'petition' | 'evidence' | 'order' | 'affidavit' | 'other';
    extractedText?: string;
    chunkCount?: number;
  };
  error?: string;
}
```

### Chat Conversation Model
```typescript
interface Conversation {
  conversationId: string;       // UUID
  sessionId: string;
  userId: string;
  messages: Message[];
  createdAt: Date;
  updatedAt: Date;
}

interface Message {
  messageId: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  citations: Citation[];
  metadata: {
    tokensUsed: number;
    latencyMs: number;
    agentsInvoked: ('agent_a' | 'agent_b')[];
  };
}

interface Citation {
  citationId: string;
  type: 'public_law' | 'private_document';
  
  // For public law citations
  caseName?: string;
  caseNumber?: string;
  year?: number;
  court?: string;
  benchStrength?: number;
  judges?: string[];
  paragraphNumber?: number;
  
  // For private document citations
  documentId?: string;
  documentName?: string;
  pageNumber?: number;
  
  // Common fields
  excerpt: string;
  relevanceScore: number;
  verified: boolean;
}
```

### Chronology Model
```typescript
interface Chronology {
  chronologyId: string;
  sessionId: string;
  userId: string;
  entries: ChronologyEntry[];
  generatedAt: Date;
  lastModifiedAt: Date;
  status: 'draft' | 'finalized';
}

interface ChronologyEntry {
  entryId: string;
  date: Date;
  events: string[];
  sources: DocumentReference[];
  userEdited: boolean;
  notes?: string;
}

interface DocumentReference {
  documentId: string;
  documentName: string;
  pageNumber: number;
}
```

### Public Law Judgment Model
```typescript
interface Judgment {
  judgmentId: string;           // Unique identifier
  caseName: string;             // e.g., "State of Maharashtra v. Praful Desai"
  caseNumber: string;           // e.g., "Criminal Appeal No. 1234 of 2020"
  year: number;
  court: 'Supreme Court' | 'High Court';
  highCourtName?: string;       // If High Court
  benchStrength: number;        // Number of judges
  judges: string[];
  dateOfJudgment: Date;
  headnotes: string;
  legalPrinciples: string[];
  fullText: string;
  paragraphs: Paragraph[];
  citations: string[];          // Cases cited in this judgment
  indexed: boolean;
  embeddingGenerated: boolean;
}

interface Paragraph {
  paragraphNumber: number;
  content: string;
  embedding?: number[];         // 1536-dimensional vector
  legalPrinciple?: string;
}
```

### Cost Tracking Model
```typescript
interface CostMetrics {
  userId: string;
  date: Date;
  queries: number;
  tokensUsed: {
    input: number;
    output: number;
  };
  embeddingsGenerated: number;
  documentsProcessed: number;
  estimatedCost: number;        // In INR
  breakdown: {
    bedrockCost: number;
    openSearchCost: number;
    lambdaCost: number;
    s3Cost: number;
  };
}
```

### Audit Log Model
```typescript
interface AuditLog {
  logId: string;
  userId: string;
  timestamp: Date;
  eventType: 'login' | 'logout' | 'document_upload' | 'document_delete' | 
             'query' | 'export' | 'session_create' | 'session_delete';
  details: {
    sessionId?: string;
    documentId?: string;
    query?: string;
    ipAddress: string;
    userAgent: string;
  };
  result: 'success' | 'failure';
  errorMessage?: string;
}
```

## Data Flow Diagrams

### Document Upload and Indexing Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Next.js UI
    participant S3
    participant EventBridge
    participant Parser as LeGen Parser
    participant Embedder
    participant OS as OpenSearch
    participant DDB as DynamoDB

    User->>UI: Upload documents
    UI->>UI: Validate files
    UI->>S3: PUT /user-123/session-456/doc.pdf
    S3-->>UI: Upload complete
    UI->>DDB: Create document record (status: uploaded)
    
    S3->>EventBridge: S3 Event Notification
    EventBridge->>Parser: Trigger Lambda
    Parser->>S3: GET document
    Parser->>Parser: Extract text (PyPDF2/OCR)
    Parser->>DDB: Update status (processing)
    Parser->>Embedder: Send text chunks
    
    Embedder->>Embedder: Chunk text (500 tokens)
    Embedder->>Bedrock: Generate embeddings
    Bedrock-->>Embedder: Return vectors
    Embedder->>OS: Bulk index with metadata
    OS-->>Embedder: Index success
    
    Embedder->>DDB: Update status (indexed)
    Embedder->>UI: Send WebSocket notification
    UI->>User: Documents ready
```

### Hybrid RAG Query Flow

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant APIGW as API Gateway
    participant Agent as Bedrock Agent
    participant AgentA as Agent A<br/>(Public Law)
    participant AgentB as Agent B<br/>(Case Files)
    participant OS as OpenSearch
    participant Claude
    participant Guardrails

    User->>UI: "Does witness testimony<br/>meet provocation criteria?"
    UI->>APIGW: POST /api/chat
    APIGW->>Agent: Route query
    
    Agent->>Agent: Classify intent: HYBRID
    
    par Parallel Search
        Agent->>AgentB: Search case files
        AgentB->>OS: Query private-user-index
        OS-->>AgentB: Witness testimony excerpts
    and
        Agent->>AgentA: Search public law
        AgentA->>OS: Query public-law-index
        OS-->>AgentA: Provocation precedents<br/>(ranked by bench strength)
    end
    
    Agent->>Agent: Synthesize context
    Agent->>Claude: Generate response with context
    Claude-->>Agent: Draft response with citations
    
    Agent->>Guardrails: Verify citations
    Guardrails->>OS: Check citation existence
    OS-->>Guardrails: Verification results
    Guardrails-->>Agent: Verified response
    
    Agent-->>APIGW: Final response
    APIGW-->>UI: Return JSON
    UI->>User: Display answer with sources
```

### Session Cleanup Flow

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Lambda as Cleanup Lambda
    participant OS as OpenSearch
    participant S3
    participant DDB as DynamoDB

    User->>UI: End session / Logout
    UI->>Lambda: Trigger cleanup (session-456)
    
    Lambda->>DDB: Get session documents
    DDB-->>Lambda: Document list
    
    Lambda->>OS: Delete session index
    Note over OS: DELETE /private-user-index<br/>WHERE session_id = 456
    OS-->>Lambda: Deletion confirmed
    
    Lambda->>S3: Apply immediate deletion tag
    Note over S3: Tag: delete-immediately=true
    S3-->>Lambda: Tagged
    
    Lambda->>DDB: Update session status (deleted)
    Lambda-->>UI: Cleanup complete
    UI->>User: Session ended
    
    Note over S3: S3 Lifecycle Policy<br/>deletes tagged objects<br/>within 24 hours
```



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Authentication Security

*For any* authentication attempt with invalid credentials, the system should deny access and redirect to login, maintaining security boundaries.

**Validates: Requirements 1.2**

### Property 2: Session Management

*For any* authenticated user session, the system should enforce timeout after 8 hours of inactivity, ensuring automatic session expiration.

**Validates: Requirements 1.4**

### Property 3: File Type Acceptance

*For any* uploaded file with valid format (PDF or ZIP), the system should accept and process it, while rejecting invalid formats.

**Validates: Requirements 2.1**

### Property 4: ZIP Extraction Completeness

*For any* uploaded ZIP file containing N documents, the system should extract and process all N documents individually.

**Validates: Requirements 2.2**

### Property 5: Data Isolation Invariant

*For any* user's uploaded document, the system should store it with a user-specific S3 prefix and ensure Agent B only accesses that user's Private_User_Index, never accessing other users' data.

**Validates: Requirements 2.3, 5.6, 10.1, 10.2**

### Property 6: Event-Driven Processing

*For any* document uploaded to S3, the system should trigger Lambda processing functions via S3 event notifications.

**Validates: Requirements 2.4**

### Property 7: Malware Rejection

*For any* uploaded file containing malicious patterns, the system should reject it and prevent storage.

**Validates: Requirements 2.5**

### Property 8: Batch Upload Capacity

*For any* batch upload of up to 50 documents, the system should accept and process all documents successfully.

**Validates: Requirements 2.7**

### Property 9: Document Processing Pipeline

*For any* PDF document uploaded to S3, the system should extract text, generate embeddings, and index to OpenSearch with session identifiers.

**Validates: Requirements 3.1, 3.2, 3.4**

### Property 10: Session Index Creation

*For any* new session, the system should create a temporary session-specific index in OpenSearch Serverless.

**Validates: Requirements 3.3**

### Property 11: Indexing Completion Notification

*For any* document that completes indexing, the system should notify the user that documents are ready for analysis.

**Validates: Requirements 3.5**

### Property 12: Indexing Error Handling

*For any* indexing failure, the system should log the error and notify the user with actionable guidance.

**Validates: Requirements 3.7**

### Property 13: Hybrid Search Execution

*For any* user query, the system should search both Public_Law_Index and Private_User_Index, retrieving relevant passages from both sources based on semantic similarity.

**Validates: Requirements 4.1, 4.2, 4.3**

### Property 14: Citation Completeness

*For any* generated response, all citations should include required metadata: for public law (case name, year, court, bench composition, paragraph number) and for private documents (document name, page number), with excerpts and relevance scores.

**Validates: Requirements 4.4, 4.6, 7.4, 7.5, 11.4, 11.5**

### Property 15: Bench Strength Ranking

*For any* set of public law citations, the system should rank them by bench strength (5-Judge > 3-Judge > 2-Judge) as primary criterion, then by relevance score as secondary criterion, with Supreme Court prioritized over High Court for equal bench strength.

**Validates: Requirements 4.5, 12.2, 12.3, 12.4, 12.7**

### Property 16: Conversation Context Preservation

*For any* sequence of queries within a session, the system should maintain conversation context across all queries.

**Validates: Requirements 4.8**

### Property 17: Agent Routing

*For any* query classified as requiring public law research, the system should route to Agent A; for case file analysis, route to Agent B; for hybrid queries, orchestrate both agents and synthesize results.

**Validates: Requirements 5.3, 5.4, 5.5**

### Property 18: Chronology Generation Completeness

*For any* set of uploaded documents, the chronology agent should extract all dates, associate events with each date, identify source documents, sort entries chronologically, and group events occurring on the same date.

**Validates: Requirements 6.1, 6.2, 6.3, 6.6, 6.7**

### Property 19: Chronology Mutability

*For any* chronology entry, users should be able to edit, add, or remove it, with changes persisted.

**Validates: Requirements 6.5**

### Property 20: Chronology Export

*For any* generated chronology, the system should export it in court-acceptable formats (PDF, DOCX).

**Validates: Requirements 6.8**

### Property 21: Argument Generation Hybrid Sources

*For any* argument generation request, the system should analyze case facts from Private_User_Index and identify relevant legal principles from Public_Law_Index, combining both in structured arguments.

**Validates: Requirements 7.1, 7.2, 7.3**

### Property 22: IRAC Structure

*For any* generated legal argument, the system should organize it in IRAC sequence: Issue → Rule → Application → Conclusion.

**Validates: Requirements 7.6**

### Property 23: Argument Regeneration

*For any* generated argument, the system should allow regeneration with different emphasis or approach, producing varied outputs.

**Validates: Requirements 7.7**

### Property 24: Court Document Generation

*For any* request for court-mandated documents (Index, Memo of Parties, List of Dates), the system should generate them in PDF format according to court rules.

**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5**

### Property 25: Document Regeneration with Corrections

*For any* generated court document, the system should support regeneration with user corrections applied.

**Validates: Requirements 8.7**

### Property 26: Deadline Notifications

*For any* case deadline that approaches, the system should send calendar notifications.

**Validates: Requirements 9.2**

### Property 27: Status Update Prompts

*For any* configurable interval, the system should prompt users to provide case status updates.

**Validates: Requirements 9.3**

### Property 28: Legal Jargon Simplification

*For any* user-provided status update containing legal jargon, the system should convert it to plain language in client-friendly summaries.

**Validates: Requirements 9.4, 9.5**

### Property 29: Communication Logging

*For any* client communication, the system should maintain a log entry.

**Validates: Requirements 9.7**

### Property 30: Session Cleanup

*For any* session that ends, the system should delete the Private_User_Index for that session.

**Validates: Requirements 10.3**

### Property 31: Lifecycle Policy Application

*For any* uploaded document, the system should apply S3 Lifecycle Policies to automatically delete it after 30 days.

**Validates: Requirements 10.4**

### Property 32: Manual Deletion

*For any* user-triggered deletion request, the system should delete case files immediately.

**Validates: Requirements 10.5**

### Property 33: Comprehensive Audit Logging

*For any* user authentication event, document upload/deletion, query, or data access, the system should log it with timestamp and relevant details.

**Validates: Requirements 10.8, 17.1, 17.2, 17.3, 17.4**

### Property 34: Citation Verification

*For any* case citation in a generated response, the system should verify it against the Public_Law_Index before presenting, suppress any hallucinated citations, and omit unverified citations.

**Validates: Requirements 11.1, 11.2, 11.3**

### Property 35: Bench Composition Extraction

*For any* judgment in the Public_Law_Index, the system should extract bench composition from metadata.

**Validates: Requirements 12.1**

### Property 36: Bench Strength Filtering

*For any* search with minimum bench strength filter, the system should return only results meeting or exceeding that threshold.

**Validates: Requirements 12.6**

### Property 37: Metadata Validation

*For any* judgment being indexed to Public_Law_Index, the system should validate metadata (case name, year, court, bench) before indexing.

**Validates: Requirements 13.3**

### Property 38: Judgment Deduplication

*For any* judgment being indexed, the system should detect duplicates and prevent redundant entries.

**Validates: Requirements 13.4**

### Property 39: Precedent Caching

*For any* frequently accessed public law precedent, the system should cache it for faster retrieval on subsequent access.

**Validates: Requirements 14.2**

### Property 40: Query Result Caching

*For any* identical query within 24 hours, the system should return cached results.

**Validates: Requirements 14.4**

### Property 41: Cost Monitoring

*For any* query exceeding ₹5 cost threshold, the system should alert.

**Validates: Requirements 14.5**

### Property 42: Batch Cost Estimation

*For any* large document batch, the system should provide cost estimates before processing.

**Validates: Requirements 14.6**

### Property 43: Request Queuing on Overload

*For any* request when system load exceeds capacity, the system should queue it and notify the user of wait time.

**Validates: Requirements 15.6**

### Property 44: Rate Limiting

*For any* user exceeding 100 queries per hour, the system should reject additional queries until the rate limit resets.

**Validates: Requirements 15.7**

### Property 45: Error Message Specificity

*For any* document parsing failure, the system should provide specific error messages indicating the issue in user-friendly language without exposing technical details.

**Validates: Requirements 16.1, 16.6**

### Property 46: Retry with Exponential Backoff

*For any* Bedrock API call failure, the system should retry with exponential backoff up to 3 attempts, and if all retries fail, log errors and notify the user.

**Validates: Requirements 16.3, 16.4**

### Property 47: Graceful Degradation

*For any* non-critical service outage, the system should maintain partial functionality.

**Validates: Requirements 16.5**

### Property 48: Circuit Breaker

*For any* service experiencing repeated failures, the system should implement circuit breakers to prevent cascading failures.

**Validates: Requirements 16.7**

### Property 49: Audit Log Export

*For any* user requesting their audit logs, the system should allow export of their own logs.

**Validates: Requirements 17.6**

### Property 50: Keyboard Shortcuts

*For any* common action, the system should support keyboard shortcuts for execution.

**Validates: Requirements 18.5**

### Property 51: Export Format Preservation

*For any* exported content (chat conversations, chronologies, arguments), the system should preserve citations, hyperlinks, and formatting according to court standards in the specified format (PDF/DOCX).

**Validates: Requirements 19.1, 19.2, 19.3, 19.4, 19.5**

### Property 52: Partial Export

*For any* conversation, users should be able to select and export specific portions.

**Validates: Requirements 19.6**

### Property 53: Contextual Help

*For any* user action, the system should offer contextual tips relevant to that action.

**Validates: Requirements 20.5**



## Error Handling

### Error Categories and Strategies

#### 1. Document Processing Errors

**Scenarios:**
- Corrupted PDF files
- Unsupported file formats
- OCR failures on scanned documents
- Files exceeding size limits

**Handling Strategy:**
```python
class DocumentProcessingError(Exception):
    def __init__(self, document_id, error_type, details):
        self.document_id = document_id
        self.error_type = error_type
        self.details = details

def process_document(document_id):
    try:
        document = s3.get_object(document_id)
        text = extract_text(document)
        
        if not text or len(text) < 10:
            raise DocumentProcessingError(
                document_id,
                "EMPTY_CONTENT",
                "Document appears to be empty or unreadable"
            )
        
        return text
        
    except PDFReadError as e:
        log_error(document_id, "PDF_CORRUPTED", str(e))
        notify_user(
            "Unable to read PDF. The file may be corrupted. "
            "Please try re-uploading or converting to a different format."
        )
        update_document_status(document_id, "failed")
        
    except OCRError as e:
        log_error(document_id, "OCR_FAILED", str(e))
        notify_user(
            "Unable to extract text from scanned document. "
            "Please ensure the scan quality is sufficient."
        )
        update_document_status(document_id, "failed")
```

**User Communication:**
- Specific error messages without technical jargon
- Actionable guidance for resolution
- Option to retry or skip failed documents

#### 2. Indexing Failures

**Scenarios:**
- OpenSearch unavailable
- Embedding generation failures
- Network timeouts
- Index capacity exceeded

**Handling Strategy:**
```python
class IndexingError(Exception):
    pass

def index_document_with_retry(document_id, text, max_retries=3):
    retry_count = 0
    backoff_seconds = 1
    
    while retry_count < max_retries:
        try:
            chunks = chunk_text(text)
            embeddings = generate_embeddings(chunks)
            opensearch.bulk_index(embeddings)
            
            update_document_status(document_id, "indexed")
            notify_user(f"Document {document_id} ready for analysis")
            return True
            
        except OpenSearchUnavailableError:
            retry_count += 1
            if retry_count < max_retries:
                time.sleep(backoff_seconds)
                backoff_seconds *= 2
            else:
                # Queue for later retry
                sqs.send_message({
                    "document_id": document_id,
                    "text": text,
                    "retry_after": datetime.now() + timedelta(minutes=5)
                })
                notify_user(
                    "Indexing temporarily delayed due to high load. "
                    "Your document will be processed shortly."
                )
                
        except EmbeddingGenerationError as e:
            log_error(document_id, "EMBEDDING_FAILED", str(e))
            notify_user(
                "Unable to process document for search. "
                "Please contact support if this persists."
            )
            return False
```

**Retry Logic:**
- Exponential backoff: 1s, 2s, 4s
- Queue for delayed retry after 3 failures
- User notification of delays

#### 3. Query Processing Errors

**Scenarios:**
- Bedrock API rate limits
- Claude model unavailable
- Empty search results
- Timeout on long-running queries

**Handling Strategy:**
```python
def process_query_with_circuit_breaker(query, session_id):
    circuit_breaker = get_circuit_breaker("bedrock")
    
    if circuit_breaker.is_open():
        return {
            "error": "Service temporarily unavailable. Please try again in a moment.",
            "retry_after": circuit_breaker.reset_time
        }
    
    try:
        # Search both indices
        private_results = search_private_index(query, session_id)
        public_results = search_public_index(query)
        
        if not private_results and not public_results:
            return {
                "response": "I couldn't find relevant information in your case files or legal precedents for this query. Could you rephrase or provide more context?",
                "citations": []
            }
        
        # Generate response
        response = bedrock.invoke_claude(
            query=query,
            context=private_results + public_results,
            timeout=30
        )
        
        # Verify citations
        verified_response = guardrails.verify_citations(response)
        
        circuit_breaker.record_success()
        return verified_response
        
    except BedrockRateLimitError:
        circuit_breaker.record_failure()
        return {
            "error": "Too many requests. Please wait a moment and try again.",
            "retry_after": 60
        }
        
    except BedrockTimeoutError:
        return {
            "error": "Query is taking longer than expected. Try simplifying your question.",
            "partial_results": private_results + public_results
        }
        
    except Exception as e:
        circuit_breaker.record_failure()
        log_error(session_id, "QUERY_FAILED", str(e))
        return {
            "error": "Unable to process query. Please try again.",
            "support_reference": generate_support_id()
        }
```

**Circuit Breaker Configuration:**
- Failure threshold: 5 failures in 60 seconds
- Open duration: 30 seconds
- Half-open test: Single request to check recovery

#### 4. Citation Verification Errors

**Scenarios:**
- Hallucinated case citations
- Incorrect case numbers
- Mismatched excerpts

**Handling Strategy:**
```python
def verify_citations(response_text, citations):
    verified_citations = []
    
    for citation in citations:
        if citation.type == "public_law":
            # Verify against Public_Law_Index
            exists = opensearch.exists(
                index="public-law-index",
                query={"term": {"case_id": citation.case_id}}
            )
            
            if not exists:
                log_warning(f"Hallucinated citation detected: {citation.case_name}")
                # Remove from response
                response_text = response_text.replace(citation.text, "")
                continue
            
            # Verify excerpt matches
            judgment = opensearch.get(citation.case_id)
            if citation.excerpt not in judgment.full_text:
                log_warning(f"Mismatched excerpt: {citation.case_id}")
                # Fetch correct excerpt
                citation.excerpt = extract_relevant_excerpt(
                    judgment.full_text,
                    citation.paragraph_number
                )
        
        verified_citations.append(citation)
    
    return response_text, verified_citations
```

**Guardrails Configuration:**
- 100% verification of public law citations
- Automatic removal of unverified citations
- Logging of hallucination attempts for model improvement

#### 5. Data Privacy Errors

**Scenarios:**
- Cross-user data access attempts
- Session ID mismatches
- Unauthorized document access

**Handling Strategy:**
```python
def enforce_data_isolation(user_id, session_id, document_id):
    # Verify session belongs to user
    session = dynamodb.get_item(
        TableName="sessions",
        Key={"session_id": session_id}
    )
    
    if session["user_id"] != user_id:
        log_security_violation(user_id, session_id, "SESSION_MISMATCH")
        raise UnauthorizedAccessError(
            "You don't have permission to access this session"
        )
    
    # Verify document belongs to session
    document = dynamodb.get_item(
        TableName="documents",
        Key={"document_id": document_id}
    )
    
    if document["session_id"] != session_id:
        log_security_violation(user_id, document_id, "DOCUMENT_MISMATCH")
        raise UnauthorizedAccessError(
            "You don't have permission to access this document"
        )
    
    return True
```

**Security Measures:**
- All data access checks user_id and session_id
- Security violations logged to CloudTrail
- Automatic session termination on repeated violations

#### 6. Export Generation Errors

**Scenarios:**
- PDF generation failures
- Formatting errors
- Large document timeouts

**Handling Strategy:**
```python
def generate_export_with_fallback(content, format_type):
    try:
        if format_type == "pdf":
            pdf_bytes = lambda_pdf_generator.invoke(
                content,
                timeout=30
            )
            return pdf_bytes
            
    except TimeoutError:
        # Fallback to simpler formatting
        simplified_content = remove_complex_formatting(content)
        pdf_bytes = lambda_pdf_generator.invoke(
            simplified_content,
            timeout=30
        )
        notify_user(
            "Export generated with simplified formatting due to complexity. "
            "Some advanced formatting may be missing."
        )
        return pdf_bytes
        
    except PDFGenerationError as e:
        log_error("EXPORT_FAILED", str(e))
        # Offer alternative format
        return {
            "error": "Unable to generate PDF. Would you like to export as DOCX instead?",
            "alternative_formats": ["docx", "txt"]
        }
```

### Error Monitoring and Alerting

**CloudWatch Alarms:**
- Document processing failure rate > 5%
- Query error rate > 2%
- Citation verification failures > 0.1%
- Average query latency > 10 seconds
- Cost per query > ₹7 (alert before hitting ₹5 target)

**Error Dashboards:**
- Real-time error rates by category
- Failed document processing queue depth
- Circuit breaker status
- User-reported issues



## Testing Strategy

### Dual Testing Approach

The Indian Legal AI system requires comprehensive testing through both unit tests and property-based tests. These approaches are complementary:

- **Unit tests** verify specific examples, edge cases, and integration points
- **Property-based tests** verify universal properties across all inputs through randomization

Together, they provide comprehensive coverage: unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Framework

**Technology Selection:**
- **Python**: Hypothesis library
- **TypeScript/JavaScript**: fast-check library

**Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: indian-legal-ai, Property {number}: {property_text}`

### Property-Based Test Examples

#### Property 5: Data Isolation Invariant

```python
from hypothesis import given, strategies as st
import boto3

# Feature: indian-legal-ai, Property 5: Data Isolation Invariant
@given(
    user_id=st.uuids(),
    other_user_id=st.uuids(),
    document_content=st.text(min_size=100),
    session_id=st.uuids()
)
def test_data_isolation_invariant(user_id, other_user_id, document_content, session_id):
    """
    For any user's uploaded document, the system should store it with a 
    user-specific S3 prefix and ensure Agent B only accesses that user's 
    Private_User_Index, never accessing other users' data.
    """
    # Assume user_id != other_user_id
    if user_id == other_user_id:
        return
    
    # Upload document as user_id
    document_id = upload_document(user_id, session_id, document_content)
    
    # Verify S3 key contains user_id
    s3_key = get_document_s3_key(document_id)
    assert user_id in s3_key, "S3 key must contain user ID"
    
    # Attempt to access as other_user_id (should fail)
    with pytest.raises(UnauthorizedAccessError):
        access_document(other_user_id, document_id)
    
    # Verify Agent B search only returns user's documents
    results = agent_b_search(user_id, session_id, "test query")
    for result in results:
        assert result.user_id == user_id, "Agent B returned other user's data"
```

#### Property 9: Document Processing Pipeline

```python
from hypothesis import given, strategies as st

# Feature: indian-legal-ai, Property 9: Document Processing Pipeline
@given(
    pdf_content=st.binary(min_size=1000, max_size=100000),
    session_id=st.uuids(),
    user_id=st.uuids()
)
def test_document_processing_pipeline(pdf_content, session_id, user_id):
    """
    For any PDF document uploaded to S3, the system should extract text, 
    generate embeddings, and index to OpenSearch with session identifiers.
    """
    # Create valid PDF
    pdf_file = create_pdf_from_bytes(pdf_content)
    
    # Upload to S3
    s3_key = f"{user_id}/{session_id}/{uuid.uuid4()}.pdf"
    s3.put_object(Bucket="user-documents", Key=s3_key, Body=pdf_file)
    
    # Wait for processing (with timeout)
    document_id = wait_for_processing(s3_key, timeout=120)
    
    # Verify text extraction occurred
    document = get_document_metadata(document_id)
    assert document.status == "indexed", "Document should be indexed"
    assert document.metadata.extractedText is not None, "Text should be extracted"
    
    # Verify embeddings generated
    assert document.metadata.chunkCount > 0, "Chunks should be created"
    
    # Verify indexed to OpenSearch with session ID
    search_result = opensearch.search(
        index="private-user-index",
        body={
            "query": {
                "bool": {
                    "must": [
                        {"term": {"session_id": str(session_id)}},
                        {"term": {"document_id": document_id}}
                    ]
                }
            }
        }
    )
    
    assert search_result["hits"]["total"]["value"] > 0, "Document should be in OpenSearch"
```

#### Property 13: Hybrid Search Execution

```python
from hypothesis import given, strategies as st

# Feature: indian-legal-ai, Property 13: Hybrid Search Execution
@given(
    query=st.text(min_size=10, max_size=200),
    session_id=st.uuids(),
    user_id=st.uuids()
)
def test_hybrid_search_execution(query, session_id, user_id):
    """
    For any user query, the system should search both Public_Law_Index and 
    Private_User_Index, retrieving relevant passages from both sources.
    """
    # Setup: Upload some documents for private index
    setup_session_with_documents(user_id, session_id)
    
    # Execute query
    response = process_query(query, session_id, user_id)
    
    # Verify both indices were searched
    assert response.metadata.agentsInvoked, "Agents should be invoked"
    
    # Check citations from both sources
    public_citations = [c for c in response.citations if c.type == "public_law"]
    private_citations = [c for c in response.citations if c.type == "private_document"]
    
    # At least one source should have results (unless truly no matches)
    if response.citations:
        assert len(public_citations) > 0 or len(private_citations) > 0, \
            "Should have citations from at least one source"
    
    # Verify all citations have required fields
    for citation in response.citations:
        assert citation.excerpt, "Citation should have excerpt"
        assert citation.relevanceScore >= 0, "Citation should have relevance score"
```

#### Property 15: Bench Strength Ranking

```python
from hypothesis import given, strategies as st

# Feature: indian-legal-ai, Property 15: Bench Strength Ranking
@given(
    judgments=st.lists(
        st.fixed_dictionaries({
            "case_name": st.text(min_size=10),
            "bench_strength": st.integers(min_value=1, max_value=9),
            "court": st.sampled_from(["Supreme Court", "High Court"]),
            "relevance_score": st.floats(min_value=0.0, max_value=1.0)
        }),
        min_size=5,
        max_size=20
    )
)
def test_bench_strength_ranking(judgments):
    """
    For any set of public law citations, the system should rank them by 
    bench strength as primary criterion, then by relevance score as secondary 
    criterion, with Supreme Court prioritized over High Court for equal bench strength.
    """
    # Index test judgments
    for judgment in judgments:
        index_judgment(judgment)
    
    # Search and get results
    results = search_public_law("test query")
    
    # Verify ranking
    for i in range(len(results) - 1):
        current = results[i]
        next_result = results[i + 1]
        
        # Primary: Bench strength (higher is better)
        if current.bench_strength != next_result.bench_strength:
            assert current.bench_strength > next_result.bench_strength, \
                "Results should be sorted by bench strength descending"
        
        # Secondary: Court hierarchy (Supreme Court > High Court)
        elif current.bench_strength == next_result.bench_strength:
            if current.court != next_result.court:
                if current.court == "High Court":
                    assert next_result.court != "Supreme Court", \
                        "Supreme Court should rank higher than High Court"
            
            # Tertiary: Relevance score
            else:
                assert current.relevance_score >= next_result.relevance_score, \
                    "Equal bench strength should sort by relevance"
```

#### Property 18: Chronology Generation Completeness

```python
from hypothesis import given, strategies as st
from datetime import datetime

# Feature: indian-legal-ai, Property 18: Chronology Generation Completeness
@given(
    documents=st.lists(
        st.fixed_dictionaries({
            "content": st.text(min_size=100),
            "dates": st.lists(st.datetimes(), min_size=1, max_size=10),
            "events": st.lists(st.text(min_size=10), min_size=1, max_size=10)
        }),
        min_size=1,
        max_size=5
    ),
    session_id=st.uuids()
)
def test_chronology_generation_completeness(documents, session_id):
    """
    For any set of uploaded documents, the chronology agent should extract 
    all dates, associate events with each date, identify source documents, 
    sort entries chronologically, and group events on the same date.
    """
    # Upload documents with known dates
    expected_dates = set()
    for doc in documents:
        upload_document_with_dates(session_id, doc["content"], doc["dates"], doc["events"])
        expected_dates.update(doc["dates"])
    
    # Generate chronology
    chronology = generate_chronology(session_id)
    
    # Verify all dates extracted
    extracted_dates = {entry.date for entry in chronology.entries}
    assert expected_dates.issubset(extracted_dates), \
        "All dates should be extracted"
    
    # Verify events associated with dates
    for entry in chronology.entries:
        assert len(entry.events) > 0, "Each date should have associated events"
        assert len(entry.sources) > 0, "Each entry should have source documents"
    
    # Verify chronological sorting
    dates = [entry.date for entry in chronology.entries]
    assert dates == sorted(dates), "Entries should be sorted chronologically"
    
    # Verify grouping of same-date events
    date_counts = {}
    for entry in chronology.entries:
        if entry.date in date_counts:
            # Same date should be in same entry (grouped)
            assert False, "Same dates should be grouped in single entry"
        date_counts[entry.date] = len(entry.events)
```

#### Property 34: Citation Verification

```python
from hypothesis import given, strategies as st

# Feature: indian-legal-ai, Property 34: Citation Verification
@given(
    response_with_citations=st.fixed_dictionaries({
        "text": st.text(min_size=100),
        "citations": st.lists(
            st.fixed_dictionaries({
                "case_id": st.uuids(),
                "case_name": st.text(min_size=10),
                "excerpt": st.text(min_size=20),
                "exists": st.booleans()  # Whether citation actually exists
            }),
            min_size=1,
            max_size=10
        )
    })
)
def test_citation_verification(response_with_citations):
    """
    For any case citation in a generated response, the system should verify 
    it against the Public_Law_Index before presenting, suppress any 
    hallucinated citations, and omit unverified citations.
    """
    # Setup: Index only citations marked as existing
    for citation in response_with_citations["citations"]:
        if citation["exists"]:
            index_judgment({
                "case_id": str(citation["case_id"]),
                "case_name": citation["case_name"],
                "full_text": citation["excerpt"]
            })
    
    # Process response through guardrails
    verified_response = guardrails.verify_citations(
        response_with_citations["text"],
        response_with_citations["citations"]
    )
    
    # Verify only existing citations remain
    for citation in verified_response.citations:
        original = next(c for c in response_with_citations["citations"] 
                       if c["case_id"] == citation.case_id)
        assert original["exists"], "Only verified citations should remain"
    
    # Verify hallucinated citations removed
    hallucinated_count = sum(1 for c in response_with_citations["citations"] 
                            if not c["exists"])
    removed_count = len(response_with_citations["citations"]) - len(verified_response.citations)
    
    assert removed_count >= hallucinated_count, \
        "All hallucinated citations should be removed"
```

### Unit Testing Strategy

Unit tests complement property tests by focusing on:
- Specific edge cases
- Integration points between components
- Error conditions
- UI interactions

#### Example Unit Tests

```python
def test_empty_document_rejection():
    """Test that empty PDFs are rejected with appropriate error message"""
    empty_pdf = create_empty_pdf()
    
    with pytest.raises(DocumentProcessingError) as exc_info:
        process_document(empty_pdf)
    
    assert exc_info.value.error_type == "EMPTY_CONTENT"
    assert "empty or unreadable" in exc_info.value.details.lower()

def test_session_timeout_enforcement():
    """Test that sessions expire after 8 hours of inactivity"""
    session = create_session()
    
    # Simulate 8 hours passing
    with freeze_time(datetime.now() + timedelta(hours=8, minutes=1)):
        with pytest.raises(SessionExpiredError):
            access_session(session.session_id)

def test_malware_detection():
    """Test that files with malicious patterns are rejected"""
    malicious_file = create_file_with_malware_signature()
    
    with pytest.raises(SecurityError) as exc_info:
        upload_document(malicious_file)
    
    assert "suspicious content" in str(exc_info.value).lower()

def test_no_results_message():
    """Test explicit message when no precedents found"""
    # Query with no matching precedents
    response = process_query("extremely obscure legal concept xyz123", session_id)
    
    assert "couldn't find relevant information" in response.response.lower()
    assert len(response.citations) == 0

def test_first_login_tutorial():
    """Test that new users see tutorial on first login"""
    user = create_new_user()
    
    response = login(user.email, user.password)
    
    assert response.show_tutorial == True
    assert "interactive tutorial" in response.message.lower()
```

### Integration Testing

**Test Scenarios:**
1. End-to-end document upload → indexing → query → response flow
2. Multi-agent orchestration for hybrid queries
3. Chronology generation from multiple documents
4. Export generation with citations
5. Session cleanup and data deletion

**Test Environment:**
- Dedicated AWS account for testing
- Smaller OpenSearch indices with sample data
- Mock Bedrock responses for cost control
- Automated teardown after tests

### Performance Testing

**Load Testing:**
- Simulate 1000 concurrent users
- Measure query latency under load
- Verify auto-scaling behavior
- Monitor cost per query at scale

**Stress Testing:**
- Large document uploads (100MB+)
- Complex queries requiring extensive search
- Bulk chronology generation
- Concurrent export requests

**Tools:**
- AWS Load Testing Solution
- Locust for user simulation
- CloudWatch for metrics collection

### Security Testing

**Penetration Testing:**
- Attempt cross-user data access
- Test session hijacking prevention
- Verify encryption at rest and in transit
- Test rate limiting and abuse prevention

**Compliance Testing:**
- Verify audit log completeness
- Test data deletion workflows
- Validate retention policies
- Check PII handling

### Continuous Integration

**CI/CD Pipeline:**
1. Unit tests run on every commit
2. Property tests run on every PR
3. Integration tests run on merge to main
4. Performance tests run nightly
5. Security scans run weekly

**Quality Gates:**
- 80% code coverage minimum
- All property tests pass (100 iterations each)
- No critical security vulnerabilities
- Query latency < 5 seconds (p95)
- Cost per query < ₹5

### Test Data Management

**Public Law Corpus:**
- Sample dataset of 1000 representative judgments
- Covering various bench strengths and courts
- Includes edge cases (single judge, constitutional benches)

**Private Documents:**
- Synthetic case files generated for testing
- Various document types (petitions, evidence, orders)
- Different formats and quality levels

**Test Data Privacy:**
- No real case files used in testing
- Synthetic data generated with realistic patterns
- Automatic cleanup after test runs

