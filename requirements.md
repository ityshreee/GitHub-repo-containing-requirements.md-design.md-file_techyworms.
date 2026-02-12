# MisinfoGuard - Technical Requirements Specification

**Version:** 1.0  
**Last Updated:** February 7, 2026  
**Target Audience:** Indian users seeking to verify potentially misleading information

---

## 1. Functional Requirements

### 1.1 Text Verification Feature

#### User Story 1: Text Content Submission
**As a user**, I want to paste text content into the application so that I can verify its credibility.

**Acceptance Criteria:**
- User can paste or type text content up to 10,000 characters
- Character counter displays remaining characters
- Submit button is disabled until minimum 50 characters are entered
- Clear/Reset button allows user to start over
- Input field supports Unicode characters for all Indian languages

#### User Story 2: Text Verification Results
**As a user**, I want to receive a credibility assessment of my submitted text so that I can determine if it's trustworthy.

**Acceptance Criteria:**
- Results display within 5-10 seconds of submission
- Credibility score shown as: "Likely True" (green), "Uncertain" (yellow), or "Likely False" (red)
- Confidence percentage displayed (0-100%)
- List of identified claims extracted from the text
- Red flags section highlighting suspicious patterns
- Related fact-check articles from verified sources
- Option to report incorrect analysis

### 1.2 Audio Verification Feature

#### User Story 3: Audio File Upload
**As a user**, I want to upload audio files so that I can verify spoken claims.

**Acceptance Criteria:**
- Supported formats: MP3, WAV, M4A, OGG, FLAC
- Maximum file size: 25 MB
- Drag-and-drop interface with file browser fallback
- Upload progress indicator
- Audio preview player before submission
- File validation with clear error messages

#### User Story 4: Audio Transcription and Verification
**As a user**, I want my audio to be transcribed and verified so that I can check spoken misinformation.

**Acceptance Criteria:**
- Audio transcribed to text using Google Gemini 2.0 Flash
- Transcription displayed to user for review
- Language auto-detected from audio
- Edit transcription option before verification
- Same verification process applied as text verification
- Processing time: 10-15 seconds for typical 2-minute audio

### 1.3 Multi-Language Support

#### Supported Languages
1. **Hindi** (primary)
2. **English** (primary)
3. **Bengali**
4. **Telugu**
5. **Marathi**
6. **Tamil**
7. **Gujarati**
8. **Kannada**
9. **Malayalam**
10. **Punjabi**

#### Language Detection Method
- Automatic language detection using Google Gemini API
- Manual language selection dropdown as fallback
- Mixed-language content support (code-switching)
- UI language preference saved in browser localStorage

### 1.4 Results Display Requirements

#### Credibility Scoring System

**Score Categories:**
- **Likely True (70-100%)**: Green badge, checkmark icon
- **Uncertain (40-69%)**: Yellow badge, question mark icon
- **Likely False (0-39%)**: Red badge, warning icon

**Score Calculation Factors:**
- Fact-check article matches (40% weight)
- Misinformation pattern detection (30% weight)
- Source credibility (20% weight)
- Claim consistency (10% weight)

#### Red Flags Display
- Emotional manipulation language detected
- Unverified statistics or numbers
- Lack of credible sources
- Sensational headlines
- Out-of-context information
- Deepfake or manipulation indicators (future)
- Each flag includes brief explanation

#### Sources Section
- List of fact-checking articles from Google Fact Check Tools API
- Source name, publication date, and credibility rating
- Direct links to full fact-check articles
- Prioritize Indian fact-checking organizations:
  - Alt News
  - Boom Live
  - Factly
  - India Today Fact Check
  - The Quint WebQoof
  - Vishvas News

### 1.5 Caching Mechanism

**Purpose:** Reduce API costs and improve response time for duplicate content

**Requirements:**
- Hash submitted content (SHA-256) before verification
- Check Supabase cache for existing hash
- Return cached results if found and less than 7 days old
- Store new verification results in cache
- Cache includes: hash, content snippet, score, red flags, sources, timestamp
- Automatic cache cleanup for entries older than 30 days

### 1.6 Future Features (Phase 2)

#### Image Verification
- Upload images for verification
- OCR text extraction from images
- Reverse image search integration
- Metadata analysis (EXIF data)
- Deepfake detection for manipulated images

#### Browser Extension
- Chrome and Firefox extensions
- Right-click context menu for text selection
- Inline verification on social media platforms
- Notification system for flagged content

#### WhatsApp Bot Integration
- Send text/audio/images via WhatsApp
- Receive verification results in chat
- Support for forwarded messages
- Group chat functionality

---

## 2. Technical Requirements

### 2.1 Frontend Stack

#### Next.js 14 Configuration
- **Framework:** Next.js 14.x with App Router
- **React Version:** React 18.x
- **TypeScript:** Strict mode enabled
- **Rendering:** Server-side rendering (SSR) for SEO
- **API Routes:** Next.js API routes for backend logic

#### Tailwind CSS Specifications
- **Version:** Tailwind CSS 3.x
- **Configuration:**
  - Custom color palette for credibility scores
  - Responsive breakpoints: mobile (320px), tablet (768px), desktop (1024px)
  - Dark mode support (optional Phase 2)
- **Component Library:** shadcn/ui for consistent UI components
- **Icons:** Lucide React icons

#### Additional Frontend Dependencies
- **Form Handling:** React Hook Form with Zod validation
- **State Management:** React Context API (Zustand for Phase 2)
- **HTTP Client:** Native fetch API with error handling
- **File Upload:** react-dropzone for drag-and-drop
- **Audio Player:** react-h5-audio-player
- **Internationalization:** next-intl for multi-language UI

### 2.2 Backend Architecture

#### Next.js API Routes

**Serverless Function Requirements:**
- Deployed on Vercel serverless functions
- Maximum execution time: 60 seconds
- Memory allocation: 1024 MB
- Cold start optimization with edge functions where possible
- Environment variable management for API keys

**API Route Structure:**
```
/api/verify/text       - POST endpoint for text verification
/api/verify/audio      - POST endpoint for audio verification
/api/cache/check       - GET endpoint to check cache
/api/health            - GET endpoint for health checks
```

### 2.3 API Integrations

#### Google Gemini 2.0 Flash API

**Capabilities:**
- Text analysis and claim extraction
- Audio transcription (speech-to-text)
- Language detection
- Misinformation pattern recognition
- Context-aware analysis for Indian content

**API Endpoint:**
```
https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent
```

**Rate Limits (Free Tier):**
- 15 requests per minute
- 1,500 requests per day
- 1 million tokens per minute

**Request Configuration:**
- Temperature: 0.2 (for consistent analysis)
- Max output tokens: 2048
- Safety settings: Block only high-risk content
- System instruction for misinformation detection context

**Error Handling:**
- 429 (Rate Limit): Queue request or show user-friendly message
- 400 (Bad Request): Validate input before sending
- 500 (Server Error): Retry with exponential backoff (max 3 attempts)

#### Google Fact Check Tools API

**Purpose:** Retrieve fact-check articles from verified organizations

**API Endpoint:**
```
https://factchecktools.googleapis.com/v1alpha1/claims:search
```

**Search Parameters:**
- `query`: Extracted claims from content
- `languageCode`: Detected language (e.g., "en", "hi")
- `pageSize`: 10 results maximum
- `offset`: For pagination (future)

**Response Handling:**
- Parse `claims` array from response
- Extract: claimant, text, claimDate, claimReview array
- Filter for Indian fact-checking sources
- Sort by relevance and publication date

**Rate Limits:**
- 10,000 queries per day (free tier)
- No per-minute limit specified

**Fallback Strategy:**
- If no results found, indicate "No fact-checks available"
- Don't fail verification, adjust confidence score

### 2.4 Database: Supabase PostgreSQL

#### Schema Requirements

**Table: verification_cache**
```sql
CREATE TABLE verification_cache (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  content_hash VARCHAR(64) UNIQUE NOT NULL,
  content_snippet TEXT NOT NULL,
  content_type VARCHAR(10) NOT NULL, -- 'text' or 'audio'
  language VARCHAR(10),
  credibility_score INTEGER NOT NULL,
  credibility_label VARCHAR(20) NOT NULL,
  confidence_percentage INTEGER NOT NULL,
  claims JSONB,
  red_flags JSONB,
  sources JSONB,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  accessed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  access_count INTEGER DEFAULT 1
);

CREATE INDEX idx_content_hash ON verification_cache(content_hash);
CREATE INDEX idx_created_at ON verification_cache(created_at);
```

**Table: usage_analytics (Optional)**
```sql
CREATE TABLE usage_analytics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id VARCHAR(64),
  content_type VARCHAR(10),
  language VARCHAR(10),
  verification_time_ms INTEGER,
  cache_hit BOOLEAN,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Connection Configuration
- Use Supabase JavaScript client
- Connection pooling enabled
- Row Level Security (RLS) policies for data protection
- Anonymous access for read operations only

### 2.5 File Upload Specifications

#### Audio Format Support

**Supported Formats:**
- MP3 (audio/mpeg)
- WAV (audio/wav)
- M4A (audio/mp4)
- OGG (audio/ogg)
- FLAC (audio/flac)

**Size Limits:**
- Maximum file size: 25 MB
- Recommended duration: Up to 5 minutes
- Automatic compression for files over 10 MB

**Processing:**
- Convert to base64 for Gemini API
- Temporary storage in memory (no disk writes)
- Automatic cleanup after processing

**Validation:**
- MIME type verification
- File size check before upload
- Audio duration estimation
- Malware scanning (future consideration)

### 2.6 Response Time Requirements

**Target Performance:**
- Text verification: 5-10 seconds
- Audio verification: 10-15 seconds
- Cache hit response: < 2 seconds
- Page load time: < 3 seconds

**Optimization Strategies:**
- Parallel API calls where possible
- Edge caching for static assets
- Lazy loading for non-critical components
- Request debouncing for user input

---

## 3. API Specifications

### 3.1 Text Verification API

#### Endpoint: POST /api/verify/text

**Request Schema:**
```json
{
  "content": "string (required, 50-10000 characters)",
  "language": "string (optional, auto-detect if not provided)",
  "sessionId": "string (optional, for analytics)"
}
```

**Response Schema (Success - 200):**
```json
{
  "success": true,
  "data": {
    "credibilityScore": 45,
    "credibilityLabel": "Uncertain",
    "confidencePercentage": 68,
    "language": "hi",
    "claims": [
      {
        "text": "Extracted claim text",
        "category": "health|politics|science|other"
      }
    ],
    "redFlags": [
      {
        "type": "emotional_language",
        "description": "Contains highly emotional or sensational language",
        "severity": "medium"
      }
    ],
    "sources": [
      {
        "title": "Fact-check article title",
        "publisher": "Alt News",
        "url": "https://example.com/fact-check",
        "publishedDate": "2026-02-01",
        "rating": "False"
      }
    ],
    "cacheHit": false,
    "processingTimeMs": 7500
  }
}
```

**Response Schema (Error - 400):**
```json
{
  "success": false,
  "error": {
    "code": "INVALID_INPUT",
    "message": "Content must be between 50 and 10,000 characters",
    "field": "content"
  }
}
```

**Response Schema (Error - 429):**
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again in 60 seconds.",
    "retryAfter": 60
  }
}
```

**Response Schema (Error - 500):**
```json
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An error occurred while processing your request. Please try again.",
    "requestId": "uuid-v4"
  }
}
```

### 3.2 Audio Verification API

#### Endpoint: POST /api/verify/audio

**Request Schema (multipart/form-data):**
```
audio: File (required, max 25MB)
language: string (optional)
sessionId: string (optional)
```

**Response Schema (Success - 200):**
```json
{
  "success": true,
  "data": {
    "transcription": "Transcribed text from audio",
    "language": "hi",
    "audioDurationSeconds": 120,
    "credibilityScore": 25,
    "credibilityLabel": "Likely False",
    "confidencePercentage": 82,
    "claims": [...],
    "redFlags": [...],
    "sources": [...],
    "cacheHit": false,
    "processingTimeMs": 12500
  }
}
```

**Error Responses:** Same structure as text verification API with additional codes:
- `FILE_TOO_LARGE`: File exceeds 25MB limit
- `INVALID_FORMAT`: Unsupported audio format
- `TRANSCRIPTION_FAILED`: Unable to transcribe audio

### 3.3 Cache Check API

#### Endpoint: GET /api/cache/check?hash={contentHash}

**Response Schema:**
```json
{
  "exists": true,
  "age": "2 days ago"
}
```

### 3.4 Error Handling Requirements

**Client-Side Validation:**
- Validate input before API call
- Show inline error messages
- Disable submit during validation errors

**Server-Side Error Handling:**
- Try-catch blocks around all API calls
- Structured error logging with request IDs
- Graceful degradation (show partial results if possible)
- User-friendly error messages (no technical jargon)

**Retry Logic:**
- Automatic retry for 5xx errors (max 3 attempts)
- Exponential backoff: 1s, 2s, 4s
- Show retry progress to user
- Allow manual retry button

### 3.5 Rate Limiting Considerations

**Application-Level Rate Limiting:**
- 10 requests per IP per minute
- 100 requests per IP per day
- Implement using Vercel Edge Config or Redis (future)
- Show remaining quota to users (optional)

**API Provider Rate Limits:**
- Monitor Gemini API quota usage
- Implement request queuing for high traffic
- Fallback messaging when limits reached
- Consider paid tier upgrade path

---

## 4. Non-Functional Requirements

### 4.1 Performance

**Response Time:**
- Text verification: 5-10 seconds (95th percentile)
- Audio verification: 10-15 seconds (95th percentile)
- Cache hit: < 2 seconds
- Page load (First Contentful Paint): < 2 seconds
- Time to Interactive: < 3 seconds

**Concurrent Users:**
- Support 100 concurrent users (Phase 1)
- Scale to 1,000 concurrent users (Phase 2)
- Graceful degradation under load

**Resource Optimization:**
- Image optimization with Next.js Image component
- Code splitting for faster initial load
- Lazy loading for below-the-fold content
- CDN for static assets

### 4.2 Scalability

**Free Tier Limits:**
- Vercel: 100 GB bandwidth/month
- Gemini API: 1,500 requests/day
- Fact Check API: 10,000 queries/day
- Supabase: 500 MB database, 1 GB file storage

**Growth Planning:**
- Monitor API usage daily
- Alert at 80% quota usage
- Upgrade path to paid tiers documented
- Horizontal scaling with serverless architecture

**Caching Strategy:**
- Cache verification results for 7 days
- Expected cache hit rate: 30-40%
- Reduces API costs by 30-40%

### 4.3 Security

**Input Validation:**
- Sanitize all user inputs
- Prevent XSS attacks (escape HTML)
- Prevent SQL injection (parameterized queries)
- File upload validation (MIME type, size, content)
- Rate limiting to prevent abuse

**API Key Management:**
- Store API keys in environment variables
- Never expose keys in client-side code
- Rotate keys quarterly
- Use separate keys for dev/staging/production
- Implement key usage monitoring

**Data Protection:**
- HTTPS only (enforce SSL)
- No storage of personal identifiable information (PII)
- Content snippets only (first 200 characters)
- Automatic data cleanup (30-day retention)
- GDPR-compliant data handling

**Content Security Policy (CSP):**
```
default-src 'self';
script-src 'self' 'unsafe-inline' 'unsafe-eval';
style-src 'self' 'unsafe-inline';
img-src 'self' data: https:;
font-src 'self' data:;
connect-src 'self' https://generativelanguage.googleapis.com https://factchecktools.googleapis.com;
```

### 4.4 Accessibility

**WCAG 2.1 Level AA Compliance:**
- Semantic HTML structure
- Proper heading hierarchy (h1, h2, h3)
- Alt text for all images and icons
- Keyboard navigation support
- Focus indicators on interactive elements
- ARIA labels for screen readers
- Color contrast ratio minimum 4.5:1
- Text resizable up to 200% without loss of functionality

**Screen Reader Support:**
- Announce loading states
- Announce verification results
- Descriptive button labels
- Form field labels and error messages

**Diverse User Considerations:**
- Support for low-bandwidth connections
- Offline mode with service workers (Phase 2)
- Simple language in UI (avoid jargon)
- Multi-language support for non-English speakers

### 4.5 Mobile Responsiveness

**Breakpoints:**
- Mobile: 320px - 767px
- Tablet: 768px - 1023px
- Desktop: 1024px+

**Mobile-First Design:**
- Touch-friendly buttons (minimum 44x44px)
- Optimized for thumb reach zones
- Collapsible sections for long content
- Bottom navigation for key actions

**Performance on Mobile:**
- Optimize images for mobile screens
- Reduce JavaScript bundle size
- Progressive Web App (PWA) capabilities (Phase 2)

---

## 5. Content Analysis Requirements

### 5.1 Claim Extraction Methodology

**Process:**
1. Parse input text into sentences
2. Identify factual statements vs opinions
3. Extract verifiable claims using Gemini API
4. Categorize claims by type (health, politics, science, etc.)
5. Prioritize claims by importance and verifiability

**Claim Types:**
- Statistical claims (numbers, percentages)
- Event-based claims (dates, locations, incidents)
- Attribution claims (quotes, statements by individuals)
- Scientific/medical claims
- Historical claims

**Example Prompt for Gemini:**
```
Analyze the following text and extract all verifiable factual claims.
For each claim, provide:
1. The exact claim text
2. Category (health/politics/science/other)
3. Importance score (1-10)

Text: [USER_INPUT]
```

### 5.2 Misinformation Pattern Detection

**Red Flag Categories:**

| Red Flag Type | Detection Method | Severity |
|--------------|------------------|----------|
| Emotional Manipulation | Detect words like "shocking", "terrifying", "urgent" | Medium |
| Unverified Statistics | Numbers without source attribution | High |
| Sensational Headlines | ALL CAPS, excessive punctuation | Low |
| Lack of Sources | No citations or references | High |
| Out-of-Context Info | Contradicts fact-check database | High |
| Conspiracy Language | Words like "they don't want you to know" | Medium |
| Time Pressure | "Share before deleted", "limited time" | Medium |
| False Authority | Fake expert credentials | High |

**Detection Algorithm:**
1. Use Gemini API with custom system prompt for pattern recognition
2. Keyword matching for emotional language
3. Regex patterns for suspicious formatting
4. Cross-reference with fact-check database
5. Analyze source credibility if URLs present

### 5.3 Credibility Scoring Algorithm

**Scoring Formula:**
```
Final Score = (FactCheckScore × 0.4) + (PatternScore × 0.3) + 
              (SourceScore × 0.2) + (ConsistencyScore × 0.1)
```

**Component Breakdown:**

| Component | Range | Calculation Method |
|-----------|-------|-------------------|
| FactCheckScore | 0-100 | Based on fact-check article ratings (True=100, False=0) |
| PatternScore | 0-100 | 100 - (RedFlagCount × 15), minimum 0 |
| SourceScore | 0-100 | Credibility of cited sources (verified=100, none=50) |
| ConsistencyScore | 0-100 | Internal consistency of claims |

**Label Assignment:**
- 70-100: "Likely True" (Green)
- 40-69: "Uncertain" (Yellow)
- 0-39: "Likely False" (Red)

**Confidence Percentage:**
- High confidence (80-100%): Multiple fact-checks agree
- Medium confidence (60-79%): Some fact-checks or clear patterns
- Low confidence (40-59%): Limited data, conflicting signals

### 5.4 Source Verification Criteria

**Trusted Indian Fact-Checking Organizations:**

| Organization | Domain | Credibility Rating | IFCN Certified |
|-------------|--------|-------------------|----------------|
| Alt News | altnews.in | High | Yes |
| Boom Live | boomlive.in | High | Yes |
| Factly | factly.in | High | Yes |
| India Today Fact Check | indiatoday.in | High | Yes |
| The Quint WebQoof | thequint.com | High | Yes |
| Vishvas News | vishvasnews.com | High | Yes |
| AFP Fact Check | factcheck.afp.com | High | Yes |
| Newsmobile | newsmobile.in | Medium | No |

**Source Credibility Scoring:**
- IFCN certified: +40 points
- Government verified: +30 points
- Established media: +20 points
- Unknown source: 0 points
- Known misinformation site: -50 points

### 5.5 Indian Context Awareness

**Cultural Nuances:**
- Understand regional political context
- Recognize religious sensitivities
- Identify local festivals and events
- Detect regional language code-switching
- Understand Indian number system (lakh, crore)

**Common Misinformation Topics in India:**
- Political claims and election misinformation
- Religious communal content
- Health and medical misinformation (especially Ayurveda vs modern medicine)
- Government schemes and policies
- Celebrity and Bollywood rumors
- WhatsApp forwards and viral messages
- COVID-19 and vaccine misinformation

**Local Fact-Checking Sources Priority:**
- Prioritize Indian fact-checkers over international
- Consider regional language fact-checks
- Include government PIB Fact Check when relevant

---

## 6. User Interface Requirements

### 6.1 Input Methods

**Text Input Interface:**
- Large textarea (minimum 300px height on desktop)
- Placeholder text: "Paste text, message, or claim you want to verify..."
- Character counter: "X / 10,000 characters"
- Clear button (X icon) to reset
- Submit button: "Verify Content" with loading spinner
- Example snippets users can click to test

**Audio Upload Interface:**
- Drag-and-drop zone with dashed border
- "Click to browse" fallback button
- Supported formats displayed: "MP3, WAV, M4A, OGG, FLAC"
- File size limit shown: "Max 25 MB"
- Upload progress bar (0-100%)
- Audio preview player with play/pause controls
- Remove file button before submission

### 6.2 Loading States and User Feedback

**Loading Indicators:**

| State | Visual Indicator | Message |
|-------|-----------------|---------|
| Submitting | Spinner animation | "Analyzing content..." |
| Checking cache | Pulsing icon | "Checking our database..." |
| Calling API | Progress bar | "Verifying with AI..." |
| Transcribing audio | Waveform animation | "Transcribing audio..." |
| Fetching fact-checks | Loading dots | "Finding fact-checks..." |

**Progress Steps Display:**
```
✓ Content received
⟳ Extracting claims
⟳ Checking fact-check database
⟳ Analyzing patterns
```

**Success Feedback:**
- Smooth scroll to results section
- Subtle success animation (checkmark)
- Results fade-in effect

**Error Feedback:**
- Toast notification with error message
- Red border on input field
- Inline error message below field
- Retry button for recoverable errors

### 6.3 Results Presentation Format

**Results Card Layout:**
```
┌─────────────────────────────────────────┐
│  [CREDIBILITY BADGE]  Likely False      │
│  Confidence: 82%                        │
├─────────────────────────────────────────┤
│  📋 Extracted Claims (3)                │
│  • Claim 1 text...                      │
│  • Claim 2 text...                      │
│  • Claim 3 text...                      │
├─────────────────────────────────────────┤
│  ⚠️ Red Flags Detected (4)              │
│  • Emotional manipulation language      │
│  • Unverified statistics                │
│  • Sensational headline                 │
│  • Lack of credible sources             │
├─────────────────────────────────────────┤
│  🔍 Fact-Check Sources (5)              │
│  [Source Card 1]                        │
│  [Source Card 2]                        │
│  ...                                    │
├─────────────────────────────────────────┤
│  [Share Results] [Report Issue]         │
└─────────────────────────────────────────┘
```

**Source Card Format:**
```
┌─────────────────────────────────────┐
│ Alt News                            │
│ "Claim about XYZ is False"          │
│ Published: Feb 1, 2026              │
│ Rating: ❌ False                    │
│ [Read Full Article →]               │
└─────────────────────────────────────┘
```

**Color Coding:**
- Likely True: Green (#10B981)
- Uncertain: Yellow (#F59E0B)
- Likely False: Red (#EF4444)

### 6.4 Multi-Language UI Support

**Language Selector:**
- Dropdown in header
- Flags or language codes (EN, HI, BN, etc.)
- Persists selection in localStorage
- Applies to all UI text, not content

**Translated UI Elements:**

| English | Hindi | Bengali |
|---------|-------|---------|
| Verify Content | सत्यापित करें | যাচাই করুন |
| Likely True | संभवतः सत्य | সম্ভবত সত্য |
| Likely False | संभवतः झूठ | সম্ভবত মিথ্যা |
| Uncertain | अनिश्चित | অনিশ্চিত |
| Red Flags | चेतावनी संकेत | সতর্কতা চিহ্ন |
| Sources | स्रोत | উৎস |

**RTL Support:**
- Not required for Phase 1 (Indian languages are LTR)
- Consider for Urdu support in Phase 2

### 6.5 Mobile-First Design Requirements

**Mobile Layout (320px - 767px):**
- Single column layout
- Stacked input methods (tabs for text/audio)
- Full-width buttons (minimum 48px height)
- Collapsible sections for results
- Bottom sheet for detailed information
- Sticky header with logo and language selector

**Tablet Layout (768px - 1023px):**
- Two-column layout for results
- Side-by-side input methods
- Larger text areas
- Grid layout for source cards (2 columns)

**Desktop Layout (1024px+):**
- Three-column layout option
- Sidebar for recent verifications (Phase 2)
- Hover effects on interactive elements
- Keyboard shortcuts (Ctrl+Enter to submit)

**Touch Interactions:**
- Swipe to dismiss notifications
- Pull-to-refresh (Phase 2)
- Long-press for additional options
- Haptic feedback on mobile (if supported)

---

## 7. Data Requirements

### 7.1 Data to Cache in Supabase

**Cached Data Structure:**

| Field | Type | Purpose | Example |
|-------|------|---------|---------|
| content_hash | VARCHAR(64) | Unique identifier | SHA-256 hash |
| content_snippet | TEXT | First 200 chars | "Breaking news: XYZ..." |
| content_type | VARCHAR(10) | text or audio | "text" |
| language | VARCHAR(10) | Detected language | "hi" |
| credibility_score | INTEGER | 0-100 score | 45 |
| credibility_label | VARCHAR(20) | Label | "Uncertain" |
| confidence_percentage | INTEGER | 0-100 | 68 |
| claims | JSONB | Extracted claims | [{"text": "...", "category": "..."}] |
| red_flags | JSONB | Detected patterns | [{"type": "...", "severity": "..."}] |
| sources | JSONB | Fact-check articles | [{"title": "...", "url": "..."}] |
| created_at | TIMESTAMP | First verification | 2026-02-07 10:30:00 |
| accessed_at | TIMESTAMP | Last access | 2026-02-07 15:45:00 |
| access_count | INTEGER | Cache hit count | 5 |

**Cache Strategy:**
- Store only successful verifications
- Update `accessed_at` and increment `access_count` on cache hits
- Popular content stays longer (based on access_count)

### 7.2 Data Retention Policies

**Retention Rules:**

| Data Type | Retention Period | Cleanup Method |
|-----------|-----------------|----------------|
| Verification cache | 30 days | Automatic deletion via cron job |
| High-access cache (>10 hits) | 90 days | Extended retention |
| Usage analytics | 180 days | Aggregated then deleted |
| Error logs | 7 days | Automatic deletion |
| API request logs | 30 days | Archived to cold storage |

**Cleanup Schedule:**
- Daily: Delete entries older than 30 days with access_count < 10
- Weekly: Delete entries older than 90 days regardless of access_count
- Monthly: Archive analytics data

**SQL Cleanup Query:**
```sql
DELETE FROM verification_cache 
WHERE created_at < NOW() - INTERVAL '30 days' 
AND access_count < 10;

DELETE FROM verification_cache 
WHERE created_at < NOW() - INTERVAL '90 days';
```

### 7.3 Privacy Considerations

**No Personal Data Storage:**
- No user accounts or authentication (Phase 1)
- No IP address logging
- No device fingerprinting
- No tracking cookies (only functional cookies)

**Content Privacy:**
- Store only content hash, not full content
- Content snippet limited to 200 characters
- No audio files stored permanently
- No user-identifiable information in logs

**Compliance:**
- GDPR-compliant (no personal data)
- India's Digital Personal Data Protection Act 2023 compliant
- Transparent privacy policy
- User can request data deletion (future)

**Data Minimization:**
- Collect only essential data for functionality
- No third-party analytics (Phase 1)
- No social media tracking pixels
- No advertising cookies

### 7.4 Analytics Requirements (Optional)

**Usage Metrics to Track:**

| Metric | Purpose | Storage |
|--------|---------|---------|
| Total verifications | Monitor growth | Daily aggregates |
| Text vs Audio ratio | Feature usage | Daily aggregates |
| Language distribution | Localization priority | Weekly aggregates |
| Cache hit rate | Performance optimization | Daily aggregates |
| Average response time | Performance monitoring | Hourly aggregates |
| Error rate | System health | Real-time alerts |
| Popular content types | Content insights | Monthly reports |

**Privacy-Preserving Analytics:**
- No user-level tracking
- Aggregate data only
- Anonymous session IDs (not linked to users)
- No cross-session tracking

**Analytics Dashboard (Admin Only):**
- Daily active verifications
- API quota usage
- Cache performance
- Error rates and types
- Language usage distribution

---

## 8. Project Structure

### 8.1 Directory Structure

```
misinfoguard/
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions CI/CD
├── .kiro/
│   └── settings/
│       └── mcp.json                  # MCP configuration
├── public/
│   ├── favicon.ico
│   ├── logo.svg
│   ├── og-image.png                  # Open Graph image
│   └── locales/                      # Translation files
│       ├── en.json
│       ├── hi.json
│       ├── bn.json
│       └── ...
├── src/
│   ├── app/
│   │   ├── layout.tsx                # Root layout
│   │   ├── page.tsx                  # Home page
│   │   ├── globals.css               # Global styles
│   │   ├── api/
│   │   │   ├── verify/
│   │   │   │   ├── text/
│   │   │   │   │   └── route.ts      # Text verification endpoint
│   │   │   │   └── audio/
│   │   │   │       └── route.ts      # Audio verification endpoint
│   │   │   ├── cache/
│   │   │   │   └── check/
│   │   │   │       └── route.ts      # Cache check endpoint
│   │   │   └── health/
│   │   │       └── route.ts          # Health check endpoint
│   │   └── about/
│   │       └── page.tsx              # About page
│   ├── components/
│   │   ├── ui/                       # shadcn/ui components
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── textarea.tsx
│   │   │   └── ...
│   │   ├── TextInput.tsx             # Text input component
│   │   ├── AudioUpload.tsx           # Audio upload component
│   │   ├── VerificationResults.tsx   # Results display
│   │   ├── CredibilityBadge.tsx      # Score badge
│   │   ├── ClaimsList.tsx            # Claims display
│   │   ├── RedFlagsList.tsx          # Red flags display
│   │   ├── SourceCard.tsx            # Fact-check source card
│   │   ├── LoadingState.tsx          # Loading indicators
│   │   ├── LanguageSelector.tsx      # Language dropdown
│   │   └── Header.tsx                # App header
│   ├── lib/
│   │   ├── gemini.ts                 # Gemini API client
│   │   ├── factcheck.ts              # Fact Check API client
│   │   ├── supabase.ts               # Supabase client
│   │   ├── cache.ts                  # Cache utilities
│   │   ├── hash.ts                   # Content hashing
│   │   ├── scoring.ts                # Credibility scoring logic
│   │   ├── validation.ts             # Input validation
│   │   └── utils.ts                  # General utilities
│   ├── types/
│   │   ├── verification.ts           # Verification types
│   │   ├── api.ts                    # API types
│   │   └── database.ts               # Database types
│   └── hooks/
│       ├── useVerification.ts        # Verification hook
│       ├── useLanguage.ts            # Language hook
│       └── useCache.ts               # Cache hook
├── supabase/
│   ├── migrations/
│   │   └── 001_initial_schema.sql    # Database schema
│   └── seed.sql                      # Seed data (optional)
├── tests/
│   ├── unit/
│   │   ├── scoring.test.ts
│   │   ├── validation.test.ts
│   │   └── hash.test.ts
│   ├── integration/
│   │   ├── api-text.test.ts
│   │   └── api-audio.test.ts
│   └── e2e/
│       └── verification-flow.test.ts
├── .env.local.example                # Environment variables template
├── .env.local                        # Local environment (gitignored)
├── .gitignore
├── next.config.js                    # Next.js configuration
├── tailwind.config.ts                # Tailwind configuration
├── tsconfig.json                     # TypeScript configuration
├── package.json
├── README.md
└── requirements.md                   # This file
```

### 8.2 Component Hierarchy

```
App
├── Header
│   ├── Logo
│   └── LanguageSelector
├── HomePage
│   ├── Hero Section
│   ├── InputSection
│   │   ├── TabSwitcher (Text/Audio)
│   │   ├── TextInput
│   │   │   ├── Textarea
│   │   │   ├── CharacterCounter
│   │   │   └── SubmitButton
│   │   └── AudioUpload
│   │       ├── DropZone
│   │       ├── FileInput
│   │       ├── AudioPreview
│   │       └── UploadButton
│   ├── LoadingState
│   │   ├── ProgressSteps
│   │   └── LoadingAnimation
│   └── VerificationResults
│       ├── CredibilityBadge
│       ├── ConfidenceScore
│       ├── ClaimsList
│       │   └── ClaimCard[]
│       ├── RedFlagsList
│       │   └── RedFlagCard[]
│       ├── SourcesList
│       │   └── SourceCard[]
│       └── ActionButtons
│           ├── ShareButton
│           └── ReportButton
└── Footer
    ├── Links
    └── Copyright
```

---

## 9. Flowcharts

### 9.1 Text Verification Flow

```mermaid
flowchart TD
    A[User Pastes Text] --> B{Validate Input}
    B -->|Invalid| C[Show Error Message]
    C --> A
    B -->|Valid| D[Generate Content Hash]
    D --> E{Check Cache}
    E -->|Cache Hit| F[Return Cached Results]
    E -->|Cache Miss| G[Call Gemini API]
    G --> H[Extract Claims]
    H --> I[Detect Red Flags]
    I --> J[Call Fact Check API]
    J --> K[Calculate Credibility Score]
    K --> L[Store in Cache]
    L --> M[Return Results to User]
    F --> M
    M --> N[Display Results]
```

### 9.2 Audio Verification Flow

```mermaid
flowchart TD
    A[User Uploads Audio] --> B{Validate File}
    B -->|Invalid Format| C[Show Error: Invalid Format]
    B -->|Too Large| D[Show Error: File Too Large]
    B -->|Valid| E[Convert to Base64]
    C --> A
    D --> A
    E --> F[Call Gemini API for Transcription]
    F --> G{Transcription Success?}
    G -->|No| H[Show Error: Transcription Failed]
    G -->|Yes| I[Display Transcription]
    I --> J[Generate Content Hash]
    J --> K{Check Cache}
    K -->|Cache Hit| L[Return Cached Results]
    K -->|Cache Miss| M[Extract Claims]
    M --> N[Detect Red Flags]
    N --> O[Call Fact Check API]
    O --> P[Calculate Credibility Score]
    P --> Q[Store in Cache]
    Q --> R[Return Results]
    L --> R
    R --> S[Display Results]
```

### 9.3 Credibility Scoring Flow

```mermaid
flowchart TD
    A[Start Scoring] --> B[Get Fact-Check Results]
    B --> C{Fact-Checks Found?}
    C -->|Yes| D[Calculate FactCheckScore]
    C -->|No| E[FactCheckScore = 50]
    D --> F[Analyze Red Flags]
    E --> F
    F --> G[Calculate PatternScore]
    G --> H[Analyze Sources]
    H --> I[Calculate SourceScore]
    I --> J[Check Claim Consistency]
    J --> K[Calculate ConsistencyScore]
    K --> L[Apply Weighted Formula]
    L --> M[Final Score = FactCheck×0.4 + Pattern×0.3 + Source×0.2 + Consistency×0.1]
    M --> N{Score Range?}
    N -->|70-100| O[Label: Likely True]
    N -->|40-69| P[Label: Uncertain]
    N -->|0-39| Q[Label: Likely False]
    O --> R[Return Score & Label]
    P --> R
    Q --> R
```

### 9.4 Cache Management Flow

```mermaid
flowchart TD
    A[New Verification Request] --> B[Generate SHA-256 Hash]
    B --> C[Query Supabase Cache]
    C --> D{Hash Exists?}
    D -->|No| E[Perform Full Verification]
    D -->|Yes| F{Age < 7 Days?}
    F -->|No| E
    F -->|Yes| G[Update accessed_at]
    G --> H[Increment access_count]
    H --> I[Return Cached Results]
    E --> J[Complete Verification]
    J --> K[Store Results in Cache]
    K --> L[Return New Results]
    
    M[Daily Cleanup Job] --> N[Find Old Entries]
    N --> O{Age > 30 Days AND access_count < 10?}
    O -->|Yes| P[Delete Entry]
    O -->|No| Q{Age > 90 Days?}
    Q -->|Yes| P
    Q -->|No| R[Keep Entry]
```

### 9.5 API Integration Flow

```mermaid
flowchart TD
    A[API Request Received] --> B[Validate Input]
    B --> C{Valid?}
    C -->|No| D[Return 400 Error]
    C -->|Yes| E[Check Rate Limit]
    E --> F{Within Limit?}
    F -->|No| G[Return 429 Error]
    F -->|Yes| H[Process Request]
    H --> I[Call Gemini API]
    I --> J{Success?}
    J -->|No| K{Retry Count < 3?}
    K -->|Yes| L[Wait with Exponential Backoff]
    L --> I
    K -->|No| M[Return 500 Error]
    J -->|Yes| N[Call Fact Check API]
    N --> O{Success?}
    O -->|No| P[Continue Without Fact-Checks]
    O -->|Yes| Q[Combine Results]
    P --> Q
    Q --> R[Calculate Score]
    R --> S[Format Response]
    S --> T[Return 200 Success]
```

---

## 10. Database Schema Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    verification_cache                        │
├─────────────────────────────────────────────────────────────┤
│ id                    UUID PRIMARY KEY                       │
│ content_hash          VARCHAR(64) UNIQUE NOT NULL            │
│ content_snippet       TEXT NOT NULL                          │
│ content_type          VARCHAR(10) NOT NULL                   │
│ language              VARCHAR(10)                            │
│ credibility_score     INTEGER NOT NULL                       │
│ credibility_label     VARCHAR(20) NOT NULL                   │
│ confidence_percentage INTEGER NOT NULL                       │
│ claims                JSONB                                  │
│ red_flags             JSONB                                  │
│ sources               JSONB                                  │
│ created_at            TIMESTAMP WITH TIME ZONE DEFAULT NOW() │
│ accessed_at           TIMESTAMP WITH TIME ZONE DEFAULT NOW() │
│ access_count          INTEGER DEFAULT 1                      │
├─────────────────────────────────────────────────────────────┤
│ Indexes:                                                     │
│ • idx_content_hash ON content_hash                           │
│ • idx_created_at ON created_at                               │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    usage_analytics (Optional)                │
├─────────────────────────────────────────────────────────────┤
│ id                    UUID PRIMARY KEY                       │
│ session_id            VARCHAR(64)                            │
│ content_type          VARCHAR(10)                            │
│ language              VARCHAR(10)                            │
│ verification_time_ms  INTEGER                                │
│ cache_hit             BOOLEAN                                │
│ created_at            TIMESTAMP WITH TIME ZONE DEFAULT NOW() │
└─────────────────────────────────────────────────────────────┘
```

---

## 11. API Request/Response Flow Tables

### 11.1 Text Verification API Flow

| Step | Action | Input | Output | Time |
|------|--------|-------|--------|------|
| 1 | Receive Request | POST /api/verify/text | Request validated | <100ms |
| 2 | Generate Hash | content string | SHA-256 hash | <50ms |
| 3 | Check Cache | hash | Cache hit/miss | 100-300ms |
| 4 | Call Gemini API | content + prompt | Claims + analysis | 3-5s |
| 5 | Call Fact Check API | claims array | Fact-check articles | 1-2s |
| 6 | Calculate Score | All data | Credibility score | <100ms |
| 7 | Store Cache | Results object | Cache entry created | 100-200ms |
| 8 | Return Response | JSON response | 200 OK | <100ms |
| **Total** | | | | **5-10s** |

### 11.2 Audio Verification API Flow

| Step | Action | Input | Output | Time |
|------|--------|-------|--------|------|
| 1 | Receive Request | POST /api/verify/audio | File validated | <100ms |
| 2 | Convert Audio | Audio file | Base64 string | 200-500ms |
| 3 | Transcribe | Base64 audio | Text transcription | 5-8s |
| 4 | Generate Hash | transcription | SHA-256 hash | <50ms |
| 5 | Check Cache | hash | Cache hit/miss | 100-300ms |
| 6 | Extract Claims | transcription | Claims array | 2-3s |
| 7 | Call Fact Check API | claims | Articles | 1-2s |
| 8 | Calculate Score | All data | Score + label | <100ms |
| 9 | Store Cache | Results | Cache entry | 100-200ms |
| 10 | Return Response | JSON | 200 OK | <100ms |
| **Total** | | | | **10-15s** |

---

## 12. Feature Comparison Table

### 12.1 Phase 1 vs Phase 2 Features

| Feature | Phase 1 (MVP) | Phase 2 (Enhanced) | Priority |
|---------|---------------|-------------------|----------|
| Text Verification | ✅ Full | ✅ Enhanced with history | High |
| Audio Verification | ✅ Full | ✅ Real-time streaming | High |
| Image Verification | ❌ Not included | ✅ Full support | Medium |
| Multi-language Support | ✅ 10 languages | ✅ 15+ languages | High |
| Caching | ✅ Basic (7 days) | ✅ Smart caching (ML-based) | Medium |
| User Accounts | ❌ Not included | ✅ Optional accounts | Low |
| Browser Extension | ❌ Not included | ✅ Chrome + Firefox | High |
| WhatsApp Bot | ❌ Not included | ✅ Full integration | High |
| API Access | ❌ Not included | ✅ Public API | Medium |
| Analytics Dashboard | ❌ Not included | ✅ Admin dashboard | Low |
| Offline Mode | ❌ Not included | ✅ PWA with offline | Medium |
| Dark Mode | ❌ Not included | ✅ Full support | Low |

---

## 13. Technology Stack Summary

### 13.1 Complete Tech Stack Table

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| **Frontend Framework** | Next.js | 14.x | React framework with SSR |
| **UI Library** | React | 18.x | Component-based UI |
| **Language** | TypeScript | 5.x | Type-safe development |
| **Styling** | Tailwind CSS | 3.x | Utility-first CSS |
| **Component Library** | shadcn/ui | Latest | Pre-built components |
| **Icons** | Lucide React | Latest | Icon library |
| **Form Handling** | React Hook Form | 7.x | Form management |
| **Validation** | Zod | 3.x | Schema validation |
| **File Upload** | react-dropzone | 14.x | Drag-and-drop uploads |
| **Audio Player** | react-h5-audio-player | 3.x | Audio playback |
| **Internationalization** | next-intl | 3.x | Multi-language support |
| **Backend** | Next.js API Routes | 14.x | Serverless functions |
| **Database** | Supabase PostgreSQL | Latest | Data storage |
| **AI API** | Google Gemini 2.0 Flash | Latest | Content analysis |
| **Fact-Check API** | Google Fact Check Tools | v1alpha1 | Fact verification |
| **Hosting** | Vercel | Latest | Deployment platform |
| **Version Control** | Git + GitHub | Latest | Code management |
| **CI/CD** | GitHub Actions | Latest | Automated deployment |
| **Testing** | Jest + React Testing Library | Latest | Unit/integration tests |
| **E2E Testing** | Playwright | Latest | End-to-end tests |

---

## 14. Error Handling Matrix

### 14.1 Error Codes and Responses

| Error Code | Scenario | User Message | Technical Action | Retry? |
|------------|----------|--------------|------------------|--------|
| 400 | Invalid input length | "Content must be 50-10,000 characters" | Validate before submit | No |
| 400 | Invalid file format | "Please upload MP3, WAV, M4A, OGG, or FLAC" | Check MIME type | No |
| 400 | File too large | "File must be under 25 MB" | Check file size | No |
| 401 | Invalid API key | "Service temporarily unavailable" | Check env variables | No |
| 429 | Rate limit exceeded | "Too many requests. Try again in 60s" | Implement queue | Yes |
| 500 | Gemini API error | "Analysis failed. Please try again" | Retry with backoff | Yes |
| 500 | Database error | "Unable to save results. Please try again" | Log error, retry | Yes |
| 503 | Service unavailable | "Service temporarily down. Try again later" | Check API status | Yes |
| NETWORK_ERROR | No internet | "Check your internet connection" | Detect offline | Yes |
| TIMEOUT | Request timeout | "Request took too long. Please try again" | Increase timeout | Yes |

---

## 15. Performance Benchmarks

### 15.1 Target Performance Metrics

| Metric | Target | Measurement Method | Acceptable Range |
|--------|--------|-------------------|------------------|
| First Contentful Paint | < 1.5s | Lighthouse | 1.0s - 2.0s |
| Largest Contentful Paint | < 2.5s | Lighthouse | 2.0s - 3.0s |
| Time to Interactive | < 3.0s | Lighthouse | 2.5s - 3.5s |
| Cumulative Layout Shift | < 0.1 | Lighthouse | 0 - 0.15 |
| First Input Delay | < 100ms | Lighthouse | 50ms - 150ms |
| Text Verification | 5-10s | Server logs | 4s - 12s |
| Audio Verification | 10-15s | Server logs | 8s - 18s |
| Cache Hit Response | < 2s | Server logs | 1s - 3s |
| API Response Time | < 500ms | Server logs | 200ms - 800ms |
| Database Query Time | < 200ms | Supabase logs | 100ms - 300ms |

---

## 16. Security Checklist

### 16.1 Security Requirements Table

| Security Aspect | Requirement | Implementation | Status |
|----------------|-------------|----------------|--------|
| HTTPS | Enforce SSL/TLS | Vercel automatic | ✅ Required |
| API Keys | Environment variables | .env.local | ✅ Required |
| Input Sanitization | Escape HTML/SQL | Zod + parameterized queries | ✅ Required |
| Rate Limiting | 10 req/min per IP | Vercel Edge Config | ✅ Required |
| File Validation | MIME type + size | Server-side checks | ✅ Required |
| CSP Headers | Restrict resources | next.config.js | ✅ Required |
| CORS | Restrict origins | API route config | ✅ Required |
| XSS Protection | Sanitize outputs | React auto-escape | ✅ Required |
| SQL Injection | Parameterized queries | Supabase client | ✅ Required |
| Data Encryption | At rest + in transit | Supabase + HTTPS | ✅ Required |
| Error Handling | No sensitive data in errors | Custom error messages | ✅ Required |
| Dependency Scanning | Regular updates | Dependabot | ⚠️ Recommended |
| Penetration Testing | Security audit | Third-party service | ⏳ Phase 2 |

---

## 17. Deployment Checklist

### 17.1 Pre-Deployment Requirements

| Task | Description | Responsible | Status |
|------|-------------|-------------|--------|
| Environment Variables | Set all API keys in Vercel | DevOps | ⏳ Pending |
| Database Migration | Run Supabase migrations | Backend Dev | ⏳ Pending |
| API Key Rotation | Generate production keys | Admin | ⏳ Pending |
| Domain Configuration | Set up custom domain | DevOps | ⏳ Pending |
| SSL Certificate | Verify HTTPS | DevOps | ⏳ Pending |
| Performance Testing | Run Lighthouse audits | QA | ⏳ Pending |
| Security Scan | Run OWASP ZAP | Security | ⏳ Pending |
| Accessibility Audit | WCAG 2.1 AA compliance | QA | ⏳ Pending |
| Browser Testing | Test on Chrome, Firefox, Safari | QA | ⏳ Pending |
| Mobile Testing | Test on iOS and Android | QA | ⏳ Pending |
| Load Testing | Simulate 100 concurrent users | QA | ⏳ Pending |
| Backup Strategy | Set up database backups | DevOps | ⏳ Pending |
| Monitoring Setup | Configure error tracking | DevOps | ⏳ Pending |
| Documentation | Complete README and docs | Tech Writer | ⏳ Pending |
| Legal Review | Privacy policy and terms | Legal | ⏳ Pending |

---

## 18. Success Metrics (KPIs)

### 18.1 Key Performance Indicators

| KPI | Target (Month 1) | Target (Month 3) | Target (Month 6) | Measurement |
|-----|------------------|------------------|------------------|-------------|
| Daily Active Users | 100 | 500 | 2,000 | Analytics |
| Total Verifications | 500 | 3,000 | 15,000 | Database count |
| Cache Hit Rate | 20% | 35% | 45% | Cache analytics |
| Average Response Time | < 8s | < 7s | < 6s | Server logs |
| User Satisfaction | N/A | 4.0/5.0 | 4.5/5.0 | Feedback form |
| Mobile Traffic | 60% | 70% | 75% | Analytics |
| Return Users | 15% | 25% | 35% | Analytics |
| API Cost per Verification | $0.02 | $0.015 | $0.01 | Cost tracking |
| Error Rate | < 5% | < 3% | < 2% | Error logs |
| Uptime | 99% | 99.5% | 99.9% | Monitoring |

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **Claim** | A factual statement that can be verified as true or false |
| **Credibility Score** | A 0-100 numerical rating of content trustworthiness |
| **Fact-Check** | Verification of claims by professional fact-checking organizations |
| **IFCN** | International Fact-Checking Network - certifies fact-checkers |
| **Misinformation** | False or inaccurate information, regardless of intent |
| **Red Flag** | A suspicious pattern indicating potential misinformation |
| **Transcription** | Converting audio speech to written text |
| **Cache Hit** | When requested content is found in the database cache |
| **SSR** | Server-Side Rendering - rendering pages on the server |
| **API Route** | Serverless backend endpoint in Next.js |
| **Edge Function** | Serverless function running at CDN edge locations |

---

## Appendix B: References

1. **Google Gemini API Documentation**: https://ai.google.dev/docs
2. **Google Fact Check Tools API**: https://developers.google.com/fact-check/tools/api
3. **Next.js 14 Documentation**: https://nextjs.org/docs
4. **Supabase Documentation**: https://supabase.com/docs
5. **WCAG 2.1 Guidelines**: https://www.w3.org/WAI/WCAG21/quickref/
6. **IFCN Code of Principles**: https://ifcncodeofprinciples.poynter.org/
7. **India's Digital Personal Data Protection Act 2023**: https://www.meity.gov.in/

---

**Document Version**: 1.0  
**Last Updated**: February 7, 2026  
**Next Review Date**: March 7, 2026  
**Document Owner**: MisinfoGuard Development Team


---

## Appendix C: Vercel Edge Network Explained

### What is Vercel Edge Network?

**Vercel Edge Network** is a global Content Delivery Network (CDN) that runs your application code closer to your users for faster performance.

### Key Concepts:

#### 1. **Edge Functions**
- Serverless functions that run at CDN edge locations (not just in one central server)
- Execute code in data centers closest to the user
- Reduce latency by 50-90% compared to traditional serverless functions
- Ideal for: Authentication, redirects, A/B testing, rate limiting

#### 2. **Edge Config**
- Global, low-latency data store at the edge
- Perfect for: Feature flags, rate limiting rules, configuration data
- Read-only at runtime, updated via API or dashboard
- Sub-10ms read latency worldwide

#### 3. **Edge Middleware**
- Runs before a request is processed
- Can modify requests/responses, redirect, rewrite URLs
- Useful for: Authentication checks, bot detection, geolocation-based routing

### How MisinfoGuard Uses Edge Network:

| Feature | Edge Usage | Benefit |
|---------|-----------|---------|
| **Static Assets** | Cached at edge locations | Faster page loads globally |
| **Rate Limiting** | Edge Config stores limits | Quick rate limit checks |
| **API Routes** | Can use Edge Runtime | Faster API responses |
| **Middleware** | Edge Middleware for validation | Pre-process requests faster |

### Edge Runtime vs Node.js Runtime:

| Aspect | Edge Runtime | Node.js Runtime |
|--------|-------------|-----------------|
| **Cold Start** | ~0ms | 50-200ms |
| **Execution Location** | Global (275+ cities) | Regional data centers |
| **Memory Limit** | 128 MB | 1024 MB |
| **Execution Time** | 30 seconds | 60 seconds |
| **APIs Available** | Limited (Web APIs only) | Full Node.js APIs |
| **Best For** | Fast, simple operations | Complex processing, file handling |

### When to Use Edge Functions in MisinfoGuard:

✅ **Good Use Cases:**
- Rate limiting checks (fast, simple)
- Cache lookups (quick database queries)
- Input validation (before heavy processing)
- Redirects and rewrites
- Geolocation-based language detection

❌ **Not Suitable For:**
- Audio file processing (needs more memory)
- Complex AI API calls (needs longer execution time)
- Large file uploads (memory constraints)
- Heavy computational tasks

### Implementation Example:

**Edge Middleware for Rate Limiting:**
```typescript
// middleware.ts (runs at edge)
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
  const ip = request.ip || 'anonymous';
  
  // Check rate limit using Edge Config
  const isRateLimited = await checkRateLimit(ip);
  
  if (isRateLimited) {
    return NextResponse.json(
      { error: 'Too many requests' },
      { status: 429 }
    );
  }
  
  return NextResponse.next();
}

export const config = {
  matcher: '/api/:path*',
};
```

**Regular API Route (Node.js Runtime):**
```typescript
// app/api/verify/text/route.ts (runs in Node.js)
export const runtime = 'nodejs'; // Default

export async function POST(request: Request) {
  // Heavy processing with Gemini API
  // File handling, complex logic
  // Full Node.js APIs available
}
```

**Edge API Route (Edge Runtime):**
```typescript
// app/api/cache/check/route.ts (runs at edge)
export const runtime = 'edge'; // Opt-in to edge

export async function GET(request: Request) {
  // Fast cache lookup
  // Simple operations only
  // Limited to Web APIs
}
```

### Vercel Edge Network Global Coverage:

Vercel has edge locations in **275+ cities** across:
- 🌏 Asia-Pacific: India (Mumbai, Delhi, Bangalore, Chennai), Singapore, Tokyo, Sydney
- 🌍 Europe: London, Paris, Frankfurt, Amsterdam, Stockholm
- 🌎 Americas: New York, San Francisco, São Paulo, Toronto
- 🌍 Middle East & Africa: Dubai, Johannesburg, Tel Aviv

**For Indian Users:**
- Edge locations in Mumbai, Delhi, Bangalore, Chennai
- Latency: 10-50ms for most Indian users
- Compared to US-only hosting: 200-400ms latency

### Cost Implications:

| Resource | Free Tier | Cost After Free Tier |
|----------|-----------|---------------------|
| Edge Function Executions | 1 million/month | $0.65 per million |
| Edge Middleware Invocations | Unlimited | Free |
| Edge Config Reads | 1 million/month | $0.50 per million |
| Bandwidth | 100 GB/month | $0.15 per GB |

### Recommendation for MisinfoGuard:

**Phase 1 (MVP):**
- Use **Node.js runtime** for main API routes (text/audio verification)
- Use **Edge Middleware** for rate limiting
- Use **Edge CDN** for static assets (automatic)
- Use **Edge Config** for rate limit rules (optional)

**Phase 2 (Optimization):**
- Move cache check API to **Edge Runtime**
- Implement **Edge Middleware** for bot detection
- Use **Edge Functions** for simple validations
- Add **geolocation-based** language detection at edge

### Is the Document Complete?

**Yes, the requirements.md document is now complete** with:
- ✅ All functional requirements
- ✅ Technical specifications
- ✅ API documentation
- ✅ Database schemas
- ✅ Flowcharts and diagrams
- ✅ Tables and matrices
- ✅ Project structure
- ✅ Security and performance requirements
- ✅ Deployment checklist
- ✅ This Edge Network explanation

### Additional Resources:

1. **Vercel Edge Functions**: https://vercel.com/docs/functions/edge-functions
2. **Edge Runtime**: https://edge-runtime.vercel.app/
3. **Edge Config**: https://vercel.com/docs/storage/edge-config
4. **Edge Middleware**: https://nextjs.org/docs/app/building-your-application/routing/middleware

---

**End of Requirements Document**
