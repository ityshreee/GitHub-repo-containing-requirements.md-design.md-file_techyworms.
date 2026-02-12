# MisinfoGuard - Technical Design Document

**Version:** 1.0  
**Last Updated:** February 7, 2026  
**Status:** Design Phase  
**Document Owner:** MisinfoGuard Architecture Team

---

## Table of Contents

1. [System Architecture](#1-system-architecture)
2. [Database Schema](#2-database-schema)
3. [Component Structure](#3-component-structure)
4. [API Design](#4-api-design)
5. [UI/UX Design](#5-uiux-design)
6. [AI Processing Pipeline](#6-ai-processing-pipeline)
7. [Multi-Language Support Design](#7-multi-language-support-design)
8. [Caching Strategy](#8-caching-strategy)
9. [Security & Privacy Design](#9-security--privacy-design)
10. [Future Features Architecture](#10-future-features-architecture)

---

## 1. System Architecture

### 1.1 High-Level Architecture Overview

MisinfoGuard follows a modern serverless architecture pattern with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Next.js 14 Frontend (React 18 + TypeScript)             │   │
│  │  - Server-Side Rendering (SSR)                           │   │
│  │  - Client-Side Hydration                                 │   │
│  │  - Tailwind CSS + shadcn/ui                              │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ↓ HTTPS
┌─────────────────────────────────────────────────────────────────┐
│                      API LAYER (Vercel)                          │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Next.js API Routes (Serverless Functions)               │   │
│  │  - /api/verify/text                                      │   │
│  │  - /api/verify/audio                                     │   │
│  │  - /api/cache/check                                      │   │
│  │  - /api/health                                           │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES LAYER                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Gemini     │  │  Fact Check  │  │     Supabase         │  │
│  │  2.0 Flash   │  │  Tools API   │  │   PostgreSQL         │  │
│  │              │  │              │  │                      │  │
│  │ - Analysis   │  │ - Fact Check │  │ - Cache Storage      │  │
│  │ - Transcribe │  │ - Sources    │  │ - Analytics          │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**Architecture Decisions:**


1. **Serverless Architecture**: Chosen for automatic scaling, zero infrastructure management, and cost efficiency (pay-per-use)
2. **Next.js 14**: Provides SSR for SEO, API routes for backend, and excellent developer experience
3. **Vercel Deployment**: Seamless integration with Next.js, global CDN, and edge functions
4. **Supabase**: Open-source Firebase alternative with PostgreSQL, real-time capabilities, and generous free tier

### 1.2 Component Breakdown

#### 1.2.1 Frontend Layer

**Technology Stack:**
- **Framework**: Next.js 14 with App Router
- **UI Library**: React 18 with TypeScript
- **Styling**: Tailwind CSS 3.x
- **Components**: shadcn/ui (headless, accessible)
- **State Management**: React Context API + hooks
- **Form Handling**: React Hook Form + Zod validation

**Responsibilities:**
- Render user interface with SSR for initial load
- Handle user input (text paste, audio upload)
- Display verification results with visual indicators
- Manage client-side state and form validation
- Provide responsive, accessible UI across devices

**Key Pages:**
```
/                    → Home page with verification interface
/about               → About MisinfoGuard and methodology
/privacy             → Privacy policy
/terms               → Terms of service
```

#### 1.2.2 API Layer

**Technology**: Next.js API Routes (Serverless Functions on Vercel)

**Endpoints:**

| Endpoint | Method | Purpose | Timeout |
|----------|--------|---------|---------|
| `/api/verify/text` | POST | Text content verification | 60s |
| `/api/verify/audio` | POST | Audio file verification | 60s |
| `/api/cache/check` | GET | Check if content cached | 10s |
| `/api/health` | GET | Health check endpoint | 5s |

**Responsibilities:**
- Validate incoming requests
- Implement rate limiting
- Generate content hashes
- Query cache database
- Orchestrate external API calls
- Calculate credibility scores
- Format and return responses
- Handle errors gracefully

**Execution Environment:**
- Runtime: Node.js 18.x
- Memory: 1024 MB
- Region: Auto (closest to user)
- Concurrency: 100 (Vercel free tier)

#### 1.2.3 External Services Layer

**Google Gemini 2.0 Flash API**

**Purpose**: AI-powered content analysis and audio transcription

**Capabilities Used:**
- Text analysis and claim extraction
- Misinformation pattern detection
- Language detection (10+ Indian languages)
- Audio-to-text transcription
- Context-aware reasoning

**Integration Details:**
- Endpoint: `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent`
- Authentication: API key in header
- Rate Limits: 15 req/min, 1,500 req/day (free tier)
- Response Format: JSON with structured output

**Google Fact Check Tools API**

**Purpose**: Retrieve verified fact-check articles

**Capabilities Used:**
- Search fact-check claims database
- Filter by language and region
- Access IFCN-certified sources

**Integration Details:**
- Endpoint: `https://factchecktools.googleapis.com/v1alpha1/claims:search`
- Authentication: API key in query parameter
- Rate Limits: 10,000 queries/day
- Response Format: JSON with claim reviews

**Supabase PostgreSQL**

**Purpose**: Cache storage and analytics

**Capabilities Used:**
- PostgreSQL database for structured data
- Real-time subscriptions (future)
- Row-level security
- Automatic backups

**Integration Details:**
- Client: `@supabase/supabase-js`
- Authentication: Service role key (server-side only)
- Connection: Pooled connections via PostgREST
- Region: Closest to Vercel deployment

### 1.3 Data Flow Diagrams

#### 1.3.1 Text Verification Workflow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant Cache
    participant Gemini
    participant FactCheck
    
    User->>Frontend: Paste text content
    Frontend->>Frontend: Validate input (50-10k chars)
    Frontend->>API: POST /api/verify/text
    
    API->>API: Generate SHA-256 hash
    API->>Cache: Query by hash
    
    alt Cache Hit
        Cache-->>API: Return cached results
        API-->>Frontend: 200 OK (cached)
        Frontend-->>User: Display results (fast)
    else Cache Miss
        API->>Gemini: Analyze content
        Gemini-->>API: Claims + patterns + language
        
        API->>FactCheck: Search claims
        FactCheck-->>API: Fact-check articles
        
        API->>API: Calculate credibility score
        API->>Cache: Store results
        Cache-->>API: Confirm stored
        
        API-->>Frontend: 200 OK (new)
        Frontend-->>User: Display results
    end
```


#### 1.3.2 Audio Verification Workflow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant Gemini
    participant Cache
    participant FactCheck
    
    User->>Frontend: Upload audio file
    Frontend->>Frontend: Validate (format, size)
    Frontend->>API: POST /api/verify/audio (multipart)
    
    API->>API: Convert to base64
    API->>Gemini: Transcribe audio
    Gemini-->>API: Text transcription + language
    
    API->>Frontend: Return transcription (preview)
    Frontend-->>User: Show transcription
    
    API->>API: Generate hash from transcription
    API->>Cache: Query by hash
    
    alt Cache Hit
        Cache-->>API: Return cached results
    else Cache Miss
        API->>Gemini: Analyze transcription
        Gemini-->>API: Claims + patterns
        
        API->>FactCheck: Search claims
        FactCheck-->>API: Fact-check articles
        
        API->>API: Calculate score
        API->>Cache: Store results
    end
    
    API-->>Frontend: 200 OK with results
    Frontend-->>User: Display verification
```

**Workflow Steps Explained:**

1. **Upload & Validation** (Client-side)
   - Check file format (MP3, WAV, M4A, OGG, FLAC)
   - Verify file size (< 25 MB)
   - Show upload progress

2. **Transcription** (Server-side)
   - Convert audio to base64
   - Send to Gemini API with audio prompt
   - Receive text transcription
   - Detect language automatically

3. **Verification** (Server-side)
   - Hash transcribed text
   - Check cache for duplicate
   - If not cached, proceed with full analysis
   - Store results for future requests

4. **Response** (Client-side)
   - Display transcription for user review
   - Show verification results
   - Allow user to edit transcription and re-verify

### 1.4 Deployment Architecture on Vercel

```
┌─────────────────────────────────────────────────────────────┐
│                    Vercel Edge Network                      
                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Global CDN (275+ Edge Locations)           │  │
│  │  - Static Assets (JS, CSS, Images)                   │  │
│  │  - Edge Caching                                      │  │
│  │  - DDoS Protection                                   │  │
│  └──────────────────────────────────────────────────────┘  │
│                           ↓                                 │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         Serverless Functions (Auto-scaling)          │  │
│  │  - API Routes (Node.js 18)                           │  │
│  │  - 1024 MB Memory                                    │  │
│  │  - 60s Timeout                                       │  │
│  │  - Auto-scaling based on traffic                     │  │
│  └──────────────────────────────────────────────────────┘  │
│                           ↓                                 │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Environment Variables                    │  │
│  │  - GEMINI_API_KEY                                    │  │
│  │  - FACT_CHECK_API_KEY                                │  │
│  │  - SUPABASE_URL                                      │  │
│  │  - SUPABASE_SERVICE_KEY                              │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

**Vercel Edge Network Features:**

| Feature | Description | Benefit for MisinfoGuard |
|---------|-------------|-------------------------|
| **Global CDN** | 275+ edge locations worldwide | Fast page loads for Indian users (Mumbai, Delhi, Bangalore, Chennai) |
| **Edge Caching** | Static assets cached at edge | Reduced bandwidth costs, faster asset delivery |
| **Automatic SSL** | Free SSL certificates | Secure HTTPS connections |
| **DDoS Protection** | Built-in protection | Security against attacks |
| **Auto-scaling** | Scales to zero, scales to millions | Handle traffic spikes during viral content |
| **Edge Middleware** | Run code before request | Fast rate limiting, authentication |
| **Analytics** | Built-in performance monitoring | Track Core Web Vitals, API performance |

**Deployment Regions:**
- **Primary**: Auto (Vercel chooses closest region)
- **Edge Locations in India**: Mumbai, Delhi, Bangalore, Chennai
- **Latency**: 10-50ms for most Indian users

---

## 2. Database Schema

### 2.1 Supabase PostgreSQL Schema

#### Table: `verification_cache`

**Purpose**: Store verification results to reduce API costs and improve response time

```sql
CREATE TABLE verification_cache (
  -- Primary Key
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  
  -- Content Identification
  content_hash VARCHAR(64) UNIQUE NOT NULL,
  content_snippet TEXT NOT NULL,
  content_type VARCHAR(10) NOT NULL CHECK (content_type IN ('text', 'audio')),
  language VARCHAR(10),
  
  -- Verification Results
  credibility_score INTEGER NOT NULL CHECK (credibility_score >= 0 AND credibility_score <= 100),
  credibility_label VARCHAR(20) NOT NULL CHECK (credibility_label IN ('Likely True', 'Uncertain', 'Likely False')),
  confidence_percentage INTEGER NOT NULL CHECK (confidence_percentage >= 0 AND confidence_percentage <= 100),
  
  -- Detailed Analysis (JSONB for flexibility)
  claims JSONB,
  red_flags JSONB,
  sources JSONB,
  
  -- Metadata
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  accessed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  access_count INTEGER DEFAULT 1,
  
  -- Constraints
  CONSTRAINT valid_snippet_length CHECK (char_length(content_snippet) <= 200)
);

-- Indexes for Performance
CREATE INDEX idx_content_hash ON verification_cache(content_hash);
CREATE INDEX idx_created_at ON verification_cache(created_at);
CREATE INDEX idx_accessed_at ON verification_cache(accessed_at);
CREATE INDEX idx_language ON verification_cache(language);
CREATE INDEX idx_content_type ON verification_cache(content_type);

-- Index for cleanup queries
CREATE INDEX idx_cleanup ON verification_cache(created_at, access_count);
```

#### Table: `usage_analytics` (Optional)

**Purpose**: Track usage patterns for optimization and insights

```sql
CREATE TABLE usage_analytics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  
  -- Session Information
  session_id VARCHAR(64),
  
  -- Request Details
  content_type VARCHAR(10) CHECK (content_type IN ('text', 'audio')),
  language VARCHAR(10),
  content_length INTEGER,
  
  -- Performance Metrics
  verification_time_ms INTEGER,
  cache_hit BOOLEAN DEFAULT FALSE,
  
  -- API Usage
  gemini_api_calls INTEGER DEFAULT 0,
  factcheck_api_calls INTEGER DEFAULT 0,
  
  -- Results
  credibility_score INTEGER,
  
  -- Timestamp
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_session_id ON usage_analytics(session_id);
CREATE INDEX idx_created_at_analytics ON usage_analytics(created_at);
CREATE INDEX idx_cache_hit ON usage_analytics(cache_hit);
```

### 2.2 JSONB Structure Examples

#### `claims` JSONB Structure:
```json
[
  {
    "text": "India's GDP grew by 7.2% in 2023",
    "category": "economics",
    "importance": 8,
    "verifiable": true
  },
  {
    "text": "New health policy will be announced next week",
    "category": "politics",
    "importance": 6,
    "verifiable": false
  }
]
```

#### `red_flags` JSONB Structure:
```json
[
  {
    "type": "emotional_language",
    "description": "Contains highly emotional or sensational language",
    "severity": "medium",
    "examples": ["shocking", "terrifying", "must see"]
  },
  {
    "type": "unverified_statistics",
    "description": "Numbers presented without source attribution",
    "severity": "high",
    "examples": ["95% of people", "thousands affected"]
  }
]
```

#### `sources` JSONB Structure:
```json
[
  {
    "title": "Fact Check: GDP Growth Claim",
    "publisher": "Alt News",
    "url": "https://altnews.in/fact-check-gdp-2023",
    "publishedDate": "2026-02-01",
    "rating": "True",
    "claimReviewed": "India's GDP grew by 7.2% in 2023",
    "languageCode": "en"
  }
]
```

### 2.3 Database Functions

#### Function: Update Cache Access
```sql
CREATE OR REPLACE FUNCTION update_cache_access(hash VARCHAR(64))
RETURNS void AS $$
BEGIN
  UPDATE verification_cache
  SET accessed_at = NOW(),
      access_count = access_count + 1
  WHERE content_hash = hash;
END;
$$ LANGUAGE plpgsql;
```

#### Function: Cleanup Old Cache
```sql
CREATE OR REPLACE FUNCTION cleanup_old_cache()
RETURNS INTEGER AS $$
DECLARE
  deleted_count INTEGER;
BEGIN
  -- Delete entries older than 30 days with low access
  DELETE FROM verification_cache
  WHERE created_at < NOW() - INTERVAL '30 days'
    AND access_count < 10;
  
  GET DIAGNOSTICS deleted_count = ROW_COUNT;
  
  -- Delete all entries older than 90 days
  DELETE FROM verification_cache
  WHERE created_at < NOW() - INTERVAL '90 days';
  
  RETURN deleted_count;
END;
$$ LANGUAGE plpgsql;
```

### 2.4 Row Level Security (RLS)

```sql
-- Enable RLS
ALTER TABLE verification_cache ENABLE ROW LEVEL SECURITY;
ALTER TABLE usage_analytics ENABLE ROW LEVEL SECURITY;

-- Policy: Allow anonymous read access to cache
CREATE POLICY "Allow anonymous read access"
  ON verification_cache
  FOR SELECT
  TO anon
  USING (true);

-- Policy: Allow service role full access
CREATE POLICY "Allow service role full access"
  ON verification_cache
  FOR ALL
  TO service_role
  USING (true);

-- Similar policies for usage_analytics
CREATE POLICY "Allow service role analytics access"
  ON usage_analytics
  FOR ALL
  TO service_role
  USING (true);
```

---

## 3. Component Structure

### 3.1 Frontend Component Architecture

```
src/components/
├── ui/                          # shadcn/ui base components
│   ├── button.tsx
│   ├── card.tsx
│   ├── badge.tsx
│   ├── textarea.tsx
│   ├── progress.tsx
│   ├── tabs.tsx
│   ├── dropdown-menu.tsx
│   └── toast.tsx
│
├── layout/                      # Layout components
│   ├── Header.tsx
│   ├── Footer.tsx
│   └── Container.tsx
│
├── input/                       # Input components
│   ├── TextInput.tsx
│   ├── AudioUpload.tsx
│   ├── LanguageSelector.tsx
│   └── CharacterCounter.tsx
│
├── verification/                # Verification result components
│   ├── VerificationResults.tsx
│   ├── CredibilityBadge.tsx
│   ├── ConfidenceScore.tsx
│   ├── ClaimsList.tsx
│   ├── ClaimCard.tsx
│   ├── RedFlagsList.tsx
│   ├── RedFlagCard.tsx
│   ├── SourcesList.tsx
│   └── SourceCard.tsx
│
├── feedback/                    # User feedback components
│   ├── LoadingState.tsx
│   ├── ProgressSteps.tsx
│   ├── ErrorMessage.tsx
│   ├── SuccessMessage.tsx
│   └── EmptyState.tsx
│
└── shared/                      # Shared utility components
    ├── Icon.tsx
    ├── Tooltip.tsx
    └── ShareButton.tsx
```

### 3.2 Key Component Specifications

#### 3.2.1 TextInput Component

**File**: `src/components/input/TextInput.tsx`

**Props**:
```typescript
interface TextInputProps {
  value: string;
  onChange: (value: string) => void;
  onSubmit: () => void;
  isLoading: boolean;
  maxLength?: number;
  minLength?: number;
}
```

**Features**:
- Large textarea with auto-resize
- Character counter (current/max)
- Real-time validation
- Clear button
- Submit button with loading state
- Keyboard shortcut (Ctrl+Enter to submit)

**Validation Rules**:
- Minimum 50 characters
- Maximum 10,000 characters
- No empty submissions
- Trim whitespace



#### 3.2.2 AudioUpload Component

**File**: `src/components/input/AudioUpload.tsx`

**Props**:
```typescript
interface AudioUploadProps {
  onUpload: (file: File) => void;
  isLoading: boolean;
  maxSize?: number; // in MB
  acceptedFormats?: string[];
}
```

**Features**:
- Drag-and-drop zone
- File browser fallback
- Upload progress indicator
- Audio preview player
- File validation with error messages
- Remove file button

**Validation Rules**:
- Accepted formats: MP3, WAV, M4A, OGG, FLAC
- Maximum size: 25 MB
- MIME type verification
- Duration estimation (optional)

#### 3.2.3 VerificationResults Component

**File**: `src/components/verification/VerificationResults.tsx`

**Props**:
```typescript
interface VerificationResultsProps {
  result: {
    credibilityScore: number;
    credibilityLabel: 'Likely True' | 'Uncertain' | 'Likely False';
    confidencePercentage: number;
    language: string;
    claims: Claim[];
    redFlags: RedFlag[];
    sources: Source[];
    cacheHit: boolean;
    processingTimeMs: number;
  };
  transcription?: string; // For audio verification
}
```

**Layout Structure**:
```
┌─────────────────────────────────────────┐
│  [Credibility Badge] [Confidence %]     │
├─────────────────────────────────────────┤
│  📋 Extracted Claims                    │
│  [ClaimCard] [ClaimCard] [ClaimCard]    │
├─────────────────────────────────────────┤
│  ⚠️ Red Flags Detected                  │
│  [RedFlagCard] [RedFlagCard]            │
├─────────────────────────────────────────┤
│  🔍 Fact-Check Sources                  │
│  [SourceCard] [SourceCard]              │
├─────────────────────────────────────────┤
│  [Share Button] [Report Issue]          │
└─────────────────────────────────────────┘
```

#### 3.2.4 CredibilityBadge Component

**File**: `src/components/verification/CredibilityBadge.tsx`

**Props**:
```typescript
interface CredibilityBadgeProps {
  score: number; // 0-100
  label: 'Likely True' | 'Uncertain' | 'Likely False';
  size?: 'sm' | 'md' | 'lg';
}
```

**Visual Design**:
- **Likely True (70-100)**: Green background (#10B981), checkmark icon
- **Uncertain (40-69)**: Yellow background (#F59E0B), question mark icon
- **Likely False (0-39)**: Red background (#EF4444), warning icon

**Accessibility**:
- ARIA label describing the score
- Color + icon + text (not color alone)
- High contrast ratios

---

## 4. API Design

### 4.1 Text Verification API

#### Endpoint: `POST /api/verify/text`

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**:
```typescript
interface TextVerificationRequest {
  content: string;        // 50-10,000 characters
  language?: string;      // Optional, auto-detect if not provided
  sessionId?: string;     // Optional, for analytics
}
```

**Response (Success - 200)**:
```typescript
interface TextVerificationResponse {
  success: true;
  data: {
    credibilityScore: number;           // 0-100
    credibilityLabel: string;           // "Likely True" | "Uncertain" | "Likely False"
    confidencePercentage: number;       // 0-100
    language: string;                   // Detected language code
    claims: Array<{
      text: string;
      category: string;                 // "health" | "politics" | "science" | "other"
      importance?: number;              // 1-10
    }>;
    redFlags: Array<{
      type: string;
      description: string;
      severity: "low" | "medium" | "high";
      examples?: string[];
    }>;
    sources: Array<{
      title: string;
      publisher: string;
      url: string;
      publishedDate: string;
      rating: string;                   // "True" | "False" | "Misleading" | etc.
      claimReviewed?: string;
    }>;
    cacheHit: boolean;
    processingTimeMs: number;
  };
}
```

**Error Responses**:
```typescript
interface ErrorResponse {
  success: false;
  error: {
    code: string;
    message: string;
    field?: string;
    retryAfter?: number;
    requestId?: string;
  };
}
```

**Error Codes**:
- `INVALID_INPUT`: Input validation failed
- `CONTENT_TOO_SHORT`: Less than 50 characters
- `CONTENT_TOO_LONG`: More than 10,000 characters
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `API_ERROR`: External API failure
- `INTERNAL_ERROR`: Server error

**Implementation Flow**:
```typescript
// app/api/verify/text/route.ts
export async function POST(request: Request) {
  try {
    // 1. Parse and validate request
    const body = await request.json();
    const validation = validateTextInput(body);
    if (!validation.success) {
      return NextResponse.json(
        { success: false, error: validation.error },
        { status: 400 }
      );
    }

    // 2. Generate content hash
    const hash = generateHash(body.content);

    // 3. Check cache
    const cached = await checkCache(hash);
    if (cached && isCacheFresh(cached)) {
      await updateCacheAccess(hash);
      return NextResponse.json({
        success: true,
        data: { ...cached, cacheHit: true }
      });
    }

    // 4. Call Gemini API for analysis
    const analysis = await analyzeWithGemini(body.content, body.language);

    // 5. Call Fact Check API
    const factChecks = await searchFactChecks(analysis.claims, body.language);

    // 6. Calculate credibility score
    const score = calculateCredibilityScore(analysis, factChecks);

    // 7. Store in cache
    await storeInCache(hash, { ...analysis, ...score, sources: factChecks });

    // 8. Return response
    return NextResponse.json({
      success: true,
      data: {
        ...analysis,
        ...score,
        sources: factChecks,
        cacheHit: false,
        processingTimeMs: Date.now() - startTime
      }
    });

  } catch (error) {
    return handleError(error);
  }
}
```

### 4.2 Audio Verification API

#### Endpoint: `POST /api/verify/audio`

**Request Headers**:
```
Content-Type: multipart/form-data
```

**Request Body (FormData)**:
```typescript
interface AudioVerificationRequest {
  audio: File;            // Audio file
  language?: string;      // Optional
  sessionId?: string;     // Optional
}
```

**Response (Success - 200)**:
```typescript
interface AudioVerificationResponse {
  success: true;
  data: {
    transcription: string;              // Transcribed text
    audioDurationSeconds: number;
    language: string;
    // ... same fields as TextVerificationResponse
  };
}
```

**Additional Error Codes**:
- `FILE_TOO_LARGE`: File exceeds 25MB
- `INVALID_FORMAT`: Unsupported audio format
- `TRANSCRIPTION_FAILED`: Unable to transcribe audio
- `FILE_CORRUPTED`: Audio file is corrupted

**Implementation Flow**:
```typescript
// app/api/verify/audio/route.ts
export async function POST(request: Request) {
  try {
    // 1. Parse multipart form data
    const formData = await request.formData();
    const audioFile = formData.get('audio') as File;

    // 2. Validate file
    const validation = validateAudioFile(audioFile);
    if (!validation.success) {
      return NextResponse.json(
        { success: false, error: validation.error },
        { status: 400 }
      );
    }

    // 3. Convert to base64
    const base64Audio = await fileToBase64(audioFile);

    // 4. Transcribe with Gemini
    const transcription = await transcribeAudio(base64Audio);

    // 5. Generate hash from transcription
    const hash = generateHash(transcription.text);

    // 6. Check cache
    const cached = await checkCache(hash);
    if (cached && isCacheFresh(cached)) {
      return NextResponse.json({
        success: true,
        data: {
          transcription: transcription.text,
          ...cached,
          cacheHit: true
        }
      });
    }

    // 7. Analyze transcription (same as text verification)
    const analysis = await analyzeWithGemini(transcription.text);
    const factChecks = await searchFactChecks(analysis.claims);
    const score = calculateCredibilityScore(analysis, factChecks);

    // 8. Store and return
    await storeInCache(hash, { ...analysis, ...score, sources: factChecks });

    return NextResponse.json({
      success: true,
      data: {
        transcription: transcription.text,
        audioDurationSeconds: transcription.duration,
        ...analysis,
        ...score,
        sources: factChecks,
        cacheHit: false
      }
    });

  } catch (error) {
    return handleError(error);
  }
}
```

---

## 5. UI/UX Design

### 5.1 Design System

#### Color Palette

**Primary Colors**:
```css
--primary-50: #EFF6FF;
--primary-100: #DBEAFE;
--primary-500: #3B82F6;  /* Main brand color */
--primary-600: #2563EB;
--primary-700: #1D4ED8;
```

**Credibility Colors**:
```css
--success-500: #10B981;  /* Likely True - Green */
--warning-500: #F59E0B;  /* Uncertain - Yellow */
--danger-500: #EF4444;   /* Likely False - Red */
```

**Neutral Colors**:
```css
--gray-50: #F9FAFB;
--gray-100: #F3F4F6;
--gray-500: #6B7280;
--gray-900: #111827;
```

#### Typography

**Font Family**:
```css
--font-sans: 'Inter', system-ui, -apple-system, sans-serif;
--font-hindi: 'Noto Sans Devanagari', sans-serif;
```

**Font Sizes**:
```css
--text-xs: 0.75rem;    /* 12px */
--text-sm: 0.875rem;   /* 14px */
--text-base: 1rem;     /* 16px */
--text-lg: 1.125rem;   /* 18px */
--text-xl: 1.25rem;    /* 20px */
--text-2xl: 1.5rem;    /* 24px */
--text-3xl: 1.875rem;  /* 30px */
```

#### Spacing Scale

```css
--space-1: 0.25rem;   /* 4px */
--space-2: 0.5rem;    /* 8px */
--space-3: 0.75rem;   /* 12px */
--space-4: 1rem;      /* 16px */
--space-6: 1.5rem;    /* 24px */
--space-8: 2rem;      /* 32px */
--space-12: 3rem;     /* 48px */
```

### 5.2 Page Layouts

#### Home Page Layout (Desktop)

```
┌────────────────────────────────────────────────────────────┐
│  [Logo] MisinfoGuard          [Language ▼] [About]        │
├────────────────────────────────────────────────────────────┤
│                                                            │
│              Verify Information, Fight Misinformation      │
│         Paste text or upload audio to check credibility   │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  [Text] [Audio]                                      │ │
│  │                                                      │ │
│  │  ┌────────────────────────────────────────────────┐ │ │
│  │  │                                                │ │ │
│  │  │  Paste your content here...                   │ │ │
│  │  │                                                │ │ │
│  │  │                                                │ │ │
│  │  └────────────────────────────────────────────────┘ │ │
│  │                                    500 / 10,000      │ │
│  │                                                      │ │
│  │                    [Verify Content]                  │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  Results appear here after verification              │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
├────────────────────────────────────────────────────────────┤
│  © 2026 MisinfoGuard | Privacy | Terms                    │
└────────────────────────────────────────────────────────────┘
```

#### Home Page Layout (Mobile)

```
┌──────────────────────────┐
│ ☰  MisinfoGuard    [EN▼] │
├──────────────────────────┤
│                          │
│  Verify Information      │
│  Fight Misinformation    │
│                          │
│ ┌──────────────────────┐ │
│ │ [Text] [Audio]       │ │
│ │                      │ │
│ │ ┌──────────────────┐ │ │
│ │ │ Paste content... │ │ │
│ │ │                  │ │ │
│ │ └──────────────────┘ │ │
│ │   500 / 10,000       │ │
│ │                      │ │
│ │  [Verify Content]    │ │
│ └──────────────────────┘ │
│                          │
│ ┌──────────────────────┐ │
│ │ Results...           │ │
│ └──────────────────────┘ │
│                          │
├──────────────────────────┤
│ © 2026 MisinfoGuard      │
└──────────────────────────┘
```

### 5.3 User Interaction Flows

#### Text Verification Flow

```mermaid
graph TD
    A[User lands on homepage] --> B[Sees text input area]
    B --> C[Pastes or types content]
    C --> D{Valid input?}
    D -->|No| E[Show inline error]
    E --> C
    D -->|Yes| F[Enable submit button]
    F --> G[User clicks Verify]
    G --> H[Show loading state]
    H --> I[Display progress steps]
    I --> J[Receive results]
    J --> K[Smooth scroll to results]
    K --> L[Display credibility badge]
    L --> M[Show claims, flags, sources]
    M --> N{User satisfied?}
    N -->|Yes| O[Share or exit]
    N -->|No| P[Report issue]
```



### 5.4 Loading States Design

**Progress Steps Indicator**:
```
Step 1: ✓ Content received
Step 2: ⟳ Extracting claims...
Step 3: ⏳ Checking fact-check database
Step 4: ⏳ Analyzing patterns
```

**Visual Elements**:
- Spinner animation for active step
- Checkmark for completed steps
- Gray for pending steps
- Estimated time remaining

---

## 6. AI Processing Pipeline

### 6.1 Gemini API Integration

#### System Prompt for Content Analysis

```typescript
const ANALYSIS_SYSTEM_PROMPT = `You are an expert fact-checker and misinformation analyst specializing in Indian content.

Your task is to analyze the provided content and:
1. Extract all verifiable factual claims
2. Identify misinformation patterns and red flags
3. Detect the language (support: Hindi, English, Bengali, Telugu, Marathi, Tamil, Gujarati, Kannada, Malayalam, Punjabi)
4. Assess the credibility indicators

For each claim, provide:
- The exact claim text
- Category (health, politics, science, economics, other)
- Importance score (1-10)
- Whether it's verifiable

For red flags, identify:
- Emotional manipulation language
- Unverified statistics
- Sensational headlines
- Lack of credible sources
- Out-of-context information
- Conspiracy language
- Time pressure tactics
- False authority claims

Consider Indian context:
- Regional political nuances
- Religious sensitivities
- Local festivals and events
- Code-switching between languages
- Indian number system (lakh, crore)

Return structured JSON output.`;
```

#### Request Format

```typescript
async function analyzeWithGemini(content: string, language?: string) {
  const response = await fetch(
    'https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent',
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-goog-api-key': process.env.GEMINI_API_KEY!
      },
      body: JSON.stringify({
        contents: [{
          parts: [{
            text: `${ANALYSIS_SYSTEM_PROMPT}\n\nContent to analyze:\n${content}`
          }]
        }],
        generationConfig: {
          temperature: 0.2,
          maxOutputTokens: 2048,
          responseMimeType: 'application/json'
        },
        safetySettings: [
          {
            category: 'HARM_CATEGORY_HATE_SPEECH',
            threshold: 'BLOCK_ONLY_HIGH'
          }
        ]
      })
    }
  );

  const data = await response.json();
  return parseGeminiResponse(data);
}
```

#### Audio Transcription

```typescript
async function transcribeAudio(base64Audio: string) {
  const response = await fetch(
    'https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent',
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-goog-api-key': process.env.GEMINI_API_KEY!
      },
      body: JSON.stringify({
        contents: [{
          parts: [
            {
              text: 'Transcribe this audio accurately. Detect the language and provide the transcription.'
            },
            {
              inlineData: {
                mimeType: 'audio/mp3',
                data: base64Audio
              }
            }
          ]
        }],
        generationConfig: {
          temperature: 0.1,
          maxOutputTokens: 4096
        }
      })
    }
  );

  const data = await response.json();
  return parseTranscription(data);
}
```

### 6.2 Fact Check API Integration

```typescript
async function searchFactChecks(claims: Claim[], language: string = 'en') {
  const queries = claims.map(claim => claim.text).slice(0, 5); // Top 5 claims
  
  const results = await Promise.all(
    queries.map(query => 
      fetch(
        `https://factchecktools.googleapis.com/v1alpha1/claims:search?` +
        `query=${encodeURIComponent(query)}&` +
        `languageCode=${language}&` +
        `pageSize=10&` +
        `key=${process.env.FACT_CHECK_API_KEY}`
      ).then(res => res.json())
    )
  );

  // Combine and deduplicate results
  const allClaims = results.flatMap(r => r.claims || []);
  const uniqueSources = deduplicateSources(allClaims);
  
  // Prioritize Indian fact-checkers
  return prioritizeIndianSources(uniqueSources);
}
```

### 6.3 Credibility Scoring Algorithm

```typescript
function calculateCredibilityScore(
  analysis: Analysis,
  factChecks: FactCheck[]
): CredibilityResult {
  
  // 1. Fact Check Score (40% weight)
  const factCheckScore = calculateFactCheckScore(factChecks);
  
  // 2. Pattern Score (30% weight)
  const patternScore = calculatePatternScore(analysis.redFlags);
  
  // 3. Source Score (20% weight)
  const sourceScore = calculateSourceScore(analysis);
  
  // 4. Consistency Score (10% weight)
  const consistencyScore = calculateConsistencyScore(analysis.claims);
  
  // Weighted average
  const finalScore = Math.round(
    factCheckScore * 0.4 +
    patternScore * 0.3 +
    sourceScore * 0.2 +
    consistencyScore * 0.1
  );
  
  // Determine label
  let label: CredibilityLabel;
  if (finalScore >= 70) label = 'Likely True';
  else if (finalScore >= 40) label = 'Uncertain';
  else label = 'Likely False';
  
  // Calculate confidence
  const confidence = calculateConfidence(factChecks, analysis);
  
  return {
    credibilityScore: finalScore,
    credibilityLabel: label,
    confidencePercentage: confidence
  };
}

function calculateFactCheckScore(factChecks: FactCheck[]): number {
  if (factChecks.length === 0) return 50; // Neutral if no fact-checks
  
  const ratings = factChecks.map(fc => {
    const rating = fc.claimReview[0]?.textualRating?.toLowerCase() || '';
    if (rating.includes('true') || rating.includes('correct')) return 100;
    if (rating.includes('false') || rating.includes('incorrect')) return 0;
    if (rating.includes('misleading') || rating.includes('partly')) return 40;
    return 50;
  });
  
  return Math.round(ratings.reduce((a, b) => a + b, 0) / ratings.length);
}

function calculatePatternScore(redFlags: RedFlag[]): number {
  const baseScore = 100;
  const deduction = redFlags.reduce((total, flag) => {
    if (flag.severity === 'high') return total + 20;
    if (flag.severity === 'medium') return total + 10;
    return total + 5;
  }, 0);
  
  return Math.max(0, baseScore - deduction);
}

function calculateSourceScore(analysis: Analysis): number {
  // Check if content cites credible sources
  const hasSources = analysis.claims.some(c => c.hasSource);
  if (!hasSources) return 50;
  
  // Analyze source credibility (simplified)
  return 75; // Would be more complex in production
}

function calculateConsistencyScore(claims: Claim[]): number {
  // Check for internal contradictions
  // Simplified version
  return 80;
}

function calculateConfidence(
  factChecks: FactCheck[],
  analysis: Analysis
): number {
  let confidence = 50; // Base confidence
  
  // More fact-checks = higher confidence
  if (factChecks.length >= 3) confidence += 20;
  else if (factChecks.length >= 1) confidence += 10;
  
  // Clear patterns = higher confidence
  if (analysis.redFlags.length >= 3) confidence += 15;
  
  // IFCN certified sources = higher confidence
  const hasIFCN = factChecks.some(fc => 
    fc.claimReview[0]?.publisher?.site?.includes('altnews') ||
    fc.claimReview[0]?.publisher?.site?.includes('boomlive')
  );
  if (hasIFCN) confidence += 15;
  
  return Math.min(100, confidence);
}
```

---

## 7. Multi-Language Support Design

### 7.1 Language Detection

```typescript
async function detectLanguage(content: string): Promise<string> {
  // Use Gemini for language detection
  const response = await fetch(geminiEndpoint, {
    method: 'POST',
    body: JSON.stringify({
      contents: [{
        parts: [{
          text: `Detect the language of this text and return only the ISO 639-1 code (e.g., 'en', 'hi', 'bn'): ${content.substring(0, 500)}`
        }]
      }]
    })
  });
  
  const data = await response.json();
  return parseLanguageCode(data);
}
```

### 7.2 UI Translation Structure

**Translation Files**: `public/locales/{lang}.json`

**English (en.json)**:
```json
{
  "app": {
    "title": "MisinfoGuard",
    "tagline": "Verify Information, Fight Misinformation"
  },
  "input": {
    "textPlaceholder": "Paste text, message, or claim you want to verify...",
    "audioUpload": "Upload Audio File",
    "submitButton": "Verify Content",
    "clearButton": "Clear"
  },
  "results": {
    "likelyTrue": "Likely True",
    "uncertain": "Uncertain",
    "likelyFalse": "Likely False",
    "confidence": "Confidence",
    "claims": "Extracted Claims",
    "redFlags": "Red Flags Detected",
    "sources": "Fact-Check Sources"
  }
}
```

**Hindi (hi.json)**:
```json
{
  "app": {
    "title": "मिसइन्फोगार्ड",
    "tagline": "जानकारी सत्यापित करें, गलत सूचना से लड़ें"
  },
  "input": {
    "textPlaceholder": "वह टेक्स्ट, संदेश या दावा पेस्ट करें जिसे आप सत्यापित करना चाहते हैं...",
    "audioUpload": "ऑडियो फ़ाइल अपलोड करें",
    "submitButton": "सामग्री सत्यापित करें",
    "clearButton": "साफ़ करें"
  },
  "results": {
    "likelyTrue": "संभवतः सत्य",
    "uncertain": "अनिश्चित",
    "likelyFalse": "संभवतः झूठ",
    "confidence": "विश्वास",
    "claims": "निकाले गए दावे",
    "redFlags": "चेतावनी संकेत",
    "sources": "तथ्य-जांच स्रोत"
  }
}
```

### 7.3 Language Selector Component

```typescript
// src/components/input/LanguageSelector.tsx
const SUPPORTED_LANGUAGES = [
  { code: 'en', name: 'English', nativeName: 'English' },
  { code: 'hi', name: 'Hindi', nativeName: 'हिन्दी' },
  { code: 'bn', name: 'Bengali', nativeName: 'বাংলা' },
  { code: 'te', name: 'Telugu', nativeName: 'తెలుగు' },
  { code: 'mr', name: 'Marathi', nativeName: 'मराठी' },
  { code: 'ta', name: 'Tamil', nativeName: 'தமிழ்' },
  { code: 'gu', name: 'Gujarati', nativeName: 'ગુજરાતી' },
  { code: 'kn', name: 'Kannada', nativeName: 'ಕನ್ನಡ' },
  { code: 'ml', name: 'Malayalam', nativeName: 'മലയാളം' },
  { code: 'pa', name: 'Punjabi', nativeName: 'ਪੰਜਾਬੀ' }
];
```

---

## 8. Caching Strategy

### 8.1 Cache Flow Diagram

```mermaid
flowchart TD
    A[New Request] --> B[Generate SHA-256 Hash]
    B --> C{Check Supabase Cache}
    C -->|Found| D{Age < 7 days?}
    C -->|Not Found| E[Perform Full Verification]
    D -->|Yes| F[Update accessed_at]
    D -->|No| E
    F --> G[Increment access_count]
    G --> H[Return Cached Results]
    E --> I[Call APIs]
    I --> J[Calculate Score]
    J --> K[Store in Cache]
    K --> L[Return New Results]
```

### 8.2 Cache Implementation

```typescript
// src/lib/cache.ts

export async function checkCache(hash: string): Promise<CachedResult | null> {
  const { data, error } = await supabase
    .from('verification_cache')
    .select('*')
    .eq('content_hash', hash)
    .single();
  
  if (error || !data) return null;
  
  // Check if cache is fresh (< 7 days)
  const age = Date.now() - new Date(data.created_at).getTime();
  const maxAge = 7 * 24 * 60 * 60 * 1000; // 7 days
  
  if (age > maxAge) return null;
  
  return data;
}

export async function storeInCache(
  hash: string,
  result: VerificationResult
): Promise<void> {
  const { error } = await supabase
    .from('verification_cache')
    .insert({
      content_hash: hash,
      content_snippet: result.content.substring(0, 200),
      content_type: result.type,
      language: result.language,
      credibility_score: result.credibilityScore,
      credibility_label: result.credibilityLabel,
      confidence_percentage: result.confidencePercentage,
      claims: result.claims,
      red_flags: result.redFlags,
      sources: result.sources
    });
  
  if (error) {
    console.error('Cache storage error:', error);
  }
}

export async function updateCacheAccess(hash: string): Promise<void> {
  const { error } = await supabase.rpc('update_cache_access', { hash });
  
  if (error) {
    console.error('Cache update error:', error);
  }
}
```

### 8.3 Cache Cleanup Strategy

**Automated Cleanup Job** (runs daily via Vercel Cron):

```typescript
// app/api/cron/cleanup/route.ts
export async function GET(request: Request) {
  // Verify cron secret
  const authHeader = request.headers.get('authorization');
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return new Response('Unauthorized', { status: 401 });
  }
  
  // Run cleanup
  const { data, error } = await supabase.rpc('cleanup_old_cache');
  
  return Response.json({
    success: !error,
    deletedCount: data || 0
  });
}
```

**Vercel Cron Configuration** (`vercel.json`):
```json
{
  "crons": [{
    "path": "/api/cron/cleanup",
    "schedule": "0 2 * * *"
  }]
}
```

---

## 9. Security & Privacy Design

### 9.1 Input Validation

```typescript
// src/lib/validation.ts
import { z } from 'zod';

export const textVerificationSchema = z.object({
  content: z.string()
    .min(50, 'Content must be at least 50 characters')
    .max(10000, 'Content must not exceed 10,000 characters')
    .trim(),
  language: z.string().length(2).optional(),
  sessionId: z.string().uuid().optional()
});

export const audioFileSchema = z.object({
  file: z.instanceof(File)
    .refine(file => file.size <= 25 * 1024 * 1024, 'File must be under 25MB')
    .refine(
      file => ['audio/mpeg', 'audio/wav', 'audio/mp4', 'audio/ogg', 'audio/flac']
        .includes(file.type),
      'Invalid audio format'
    )
});
```

### 9.2 Rate Limiting

```typescript
// src/lib/rateLimit.ts
import { LRUCache } from 'lru-cache';

const rateLimitCache = new LRUCache<string, number[]>({
  max: 500,
  ttl: 60 * 1000 // 1 minute
});

export function checkRateLimit(ip: string): boolean {
  const now = Date.now();
  const requests = rateLimitCache.get(ip) || [];
  
  // Filter requests within last minute
  const recentRequests = requests.filter(time => now - time < 60000);
  
  if (recentRequests.length >= 10) {
    return false; // Rate limit exceeded
  }
  
  recentRequests.push(now);
  rateLimitCache.set(ip, recentRequests);
  
  return true;
}
```

### 9.3 Content Security Policy

```typescript
// next.config.js
const securityHeaders = [
  {
    key: 'Content-Security-Policy',
    value: `
      default-src 'self';
      script-src 'self' 'unsafe-eval' 'unsafe-inline';
      style-src 'self' 'unsafe-inline';
      img-src 'self' data: https:;
      font-src 'self' data:;
      connect-src 'self' https://generativelanguage.googleapis.com https://factchecktools.googleapis.com https://*.supabase.co;
      frame-ancestors 'none';
    `.replace(/\s{2,}/g, ' ').trim()
  },
  {
    key: 'X-Frame-Options',
    value: 'DENY'
  },
  {
    key: 'X-Content-Type-Options',
    value: 'nosniff'
  },
  {
    key: 'Referrer-Policy',
    value: 'strict-origin-when-cross-origin'
  },
  {
    key: 'Permissions-Policy',
    value: 'camera=(), microphone=(), geolocation=()'
  }
];

module.exports = {
  async headers() {
    return [
      {
        source: '/:path*',
        headers: securityHeaders
      }
    ];
  }
};
```

---

## 10. Future Features Architecture

### 10.1 Image Verification (Phase 2)

**Architecture Addition**:
```
User uploads image
    ↓
Extract text via OCR (Gemini Vision API)
    ↓
Reverse image search (Google Images API)
    ↓
Analyze metadata (EXIF data)
    ↓
Detect manipulations (AI detection)
    ↓
Combine results → Credibility score
```

**New API Endpoint**: `POST /api/verify/image`

**Additional Database Fields**:
```sql
ALTER TABLE verification_cache
ADD COLUMN image_url TEXT,
ADD COLUMN ocr_text TEXT,
ADD COLUMN exif_data JSONB,
ADD COLUMN reverse_search_results JSONB;
```

### 10.2 Browser Extension (Phase 2)

**Architecture**:
```
Browser Extension (Chrome/Firefox)
    ↓
Content Script (detects text on page)
    ↓
Background Script (communicates with API)
    ↓
MisinfoGuard API
    ↓
Display results in popup/sidebar
```

**Features**:
- Right-click context menu for selected text
- Automatic detection on social media
- Inline warnings on suspicious content
- Quick verification popup

### 10.3 WhatsApp Bot (Phase 2)

**Architecture**:
```
WhatsApp Business API
    ↓
Webhook receives message
    ↓
Parse content (text/audio/image)
    ↓
MisinfoGuard API verification
    ↓
Send results back via WhatsApp
```

**Implementation**:
- Use Twilio WhatsApp API or Meta Business API
- Handle forwarded messages
- Support group chats
- Rate limiting per phone number

---

## Appendix: Technology Stack Summary

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| **Frontend** | Next.js | 14.x | React framework |
| | React | 18.x | UI library |
| | TypeScript | 5.x | Type safety |
| | Tailwind CSS | 3.x | Styling |
| | shadcn/ui | Latest | Components |
| **Backend** | Next.js API Routes | 14.x | Serverless APIs |
| | Node.js | 18.x | Runtime |
| **Database** | Supabase PostgreSQL | Latest | Data storage |
| **AI/ML** | Google Gemini 2.0 Flash | Latest | Analysis |
| | Google Fact Check Tools | v1alpha1 | Fact-checking |
| **Deployment** | Vercel | Latest | Hosting |
| **Validation** | Zod | 3.x | Schema validation |
| **Forms** | React Hook Form | 7.x | Form handling |
| **i18n** | next-intl | 3.x | Translations |

---

**Document Status**: Complete  
**Last Updated**: February 7, 2026  
**Next Review**: March 7, 2026  
**Document Owner**: MisinfoGuard Architecture Team

---

**End of Design Document**
