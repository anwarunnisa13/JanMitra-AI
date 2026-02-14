# Design Document: JanMitra AI

## Overview

JanMitra AI is a conversational assistant that helps underserved populations discover and apply for government schemes, scholarships, jobs, and skill programs. The system addresses the information gap by providing natural language interaction in local languages, with voice support for users with limited literacy, and optimization for low-bandwidth mobile environments.

The architecture follows a modular design with clear separation between:
- **Conversation Layer**: Handles user interaction, voice I/O, and language processing
- **Intelligence Layer**: Processes queries, matches opportunities, and generates explanations
- **Data Layer**: Manages opportunity database, user profiles, and caching
- **Integration Layer**: Connects to external services for speech, translation, and opportunity data

Key design principles:
- **Accessibility First**: Every feature considers users with limited literacy, poor connectivity, and basic devices
- **Explainability**: All recommendations include clear reasoning and source citations
- **Offline Capability**: Critical features work with cached data when connectivity is poor
- **Progressive Enhancement**: Core text features work everywhere; voice and advanced features enhance the experience

## Architecture

### System Components

```mermaid
graph TB
    User[User Device]
    
    subgraph "Frontend Layer"
        UI[Mobile Web UI]
        Voice[Voice Handler]
        Cache[Local Cache]
    end
    
    subgraph "API Gateway"
        Gateway[API Gateway]
        Auth[Authentication]
        RateLimit[Rate Limiter]
    end
    
    subgraph "Application Layer"
        ConvMgr[Conversation Manager]
        QueryProc[Query Processor]
        Matcher[Opportunity Matcher]
        Explainer[Eligibility Explainer]
        Guidance[Application Guide Generator]
    end
    
    subgraph "AI Services"
        NLU[Natural Language Understanding]
        LLM[Language Model]
        Translator[Translation Service]
        STT[Speech-to-Text]
        TTS[Text-to-Speech]
    end
    
    subgraph "Data Layer"
        ProfileDB[(User Profiles)]
        OpportunityDB[(Opportunities)]
        ConvDB[(Conversations)]
        CacheDB[(Cache)]
    end
    
    User --> UI
    User --> Voice
    UI --> Gateway
    Voice --> Gateway
    
    Gateway --> Auth
    Gateway --> RateLimit
    Gateway --> ConvMgr
    
    ConvMgr --> QueryProc
    ConvMgr --> ConvDB
    
    QueryProc --> NLU
    QueryProc --> LLM
    QueryProc --> Matcher
    
    Matcher --> OpportunityDB
    Matcher --> Explainer
    
    Explainer --> LLM
    Explainer --> Guidance
    
    Voice --> STT
    Voice --> TTS
    
    NLU --> Translator
    LLM --> Translator
    
    ConvMgr --> ProfileDB
    UI --> Cache
    Cache --> CacheDB
```

### Component Responsibilities

**Frontend Layer**:
- **Mobile Web UI**: Responsive interface optimized for mobile devices, handles text input/output, displays opportunities
- **Voice Handler**: Captures audio, manages speech recognition/synthesis, handles voice interaction flow
- **Local Cache**: Stores frequently accessed data, enables offline operation, reduces bandwidth usage

**API Gateway**:
- **Gateway**: Routes requests, handles CORS, manages API versioning
- **Authentication**: Validates user sessions, manages anonymous users
- **Rate Limiter**: Prevents abuse, ensures fair resource allocation

**Application Layer**:
- **Conversation Manager**: Maintains conversation context, manages session state, coordinates component interactions
- **Query Processor**: Extracts intent and entities from queries, builds structured queries for matching
- **Opportunity Matcher**: Searches opportunities, evaluates eligibility, ranks results by relevance
- **Eligibility Explainer**: Generates simple language explanations of eligibility criteria and decisions
- **Application Guide Generator**: Creates step-by-step application instructions

**AI Services**:
- **Natural Language Understanding**: Intent classification, entity extraction, language detection
- **Language Model**: Generates explanations, simplifies complex text, answers questions
- **Translation Service**: Translates between English and local languages
- **Speech-to-Text**: Converts voice input to text in local languages
- **Text-to-Speech**: Generates natural speech output in local languages

**Data Layer**:
- **User Profiles**: Stores user information (education, location, income, etc.)
- **Opportunities**: Database of schemes, scholarships, jobs with eligibility criteria
- **Conversations**: Conversation history for context management
- **Cache**: Frequently accessed data for performance and offline support

## Components and Interfaces

### Conversation Manager

The Conversation Manager orchestrates all user interactions and maintains conversation state.

**Interface**:
```
ConversationManager:
  - startConversation(userId: string, language: string) -> conversationId: string
  - processMessage(conversationId: string, message: Message) -> response: Response
  - getConversationHistory(conversationId: string) -> messages: Message[]
  - updateContext(conversationId: string, context: Context) -> void
  - endConversation(conversationId: string) -> void

Message:
  - id: string
  - conversationId: string
  - content: string
  - type: "text" | "voice"
  - timestamp: datetime
  - language: string

Response:
  - content: string
  - opportunities: Opportunity[]
  - clarificationNeeded: boolean
  - suggestedActions: Action[]
  - sources: Source[]

Context:
  - userProfile: UserProfile
  - currentTopic: string
  - referencedOpportunities: string[]
  - conversationHistory: Message[]
```

**Behavior**:
- Maintains conversation state including user profile, referenced opportunities, and conversation history
- Routes messages to appropriate processors based on intent
- Manages context window to prevent excessive memory usage (keeps last 10 messages)
- Handles language switching mid-conversation
- Persists conversation history for future reference

### Query Processor

Extracts structured information from natural language queries.

**Interface**:
```
QueryProcessor:
  - processQuery(query: string, language: string, context: Context) -> structuredQuery: StructuredQuery
  - extractProfile(query: string, language: string) -> profileInfo: ProfileInfo
  - detectIntent(query: string, language: string) -> intent: Intent

StructuredQuery:
  - intent: Intent
  - entities: Entity[]
  - profileUpdates: ProfileInfo
  - filters: Filter[]

Intent:
  - type: "search" | "explain" | "guide" | "update_profile" | "clarify"
  - confidence: float

Entity:
  - type: "education" | "location" | "income" | "age" | "gender" | "employment"
  - value: string
  - confidence: float

ProfileInfo:
  - education: string?
  - location: string?
  - income: number?
  - age: number?
  - gender: string?
  - employmentStatus: string?
```

**Behavior**:
- Uses NLU service to extract intent and entities
- Handles queries in multiple local languages
- Extracts profile information mentioned in queries
- Builds structured queries for opportunity matching
- Handles ambiguous queries by identifying missing information

### Opportunity Matcher

Finds and ranks opportunities based on user profile and query.

**Interface**:
```
OpportunityMatcher:
  - findMatches(query: StructuredQuery, profile: UserProfile) -> matches: Match[]
  - evaluateEligibility(opportunity: Opportunity, profile: UserProfile) -> eligibility: Eligibility
  - rankOpportunities(matches: Match[], profile: UserProfile) -> rankedMatches: Match[]

Match:
  - opportunity: Opportunity
  - eligibility: Eligibility
  - relevanceScore: float
  - matchedCriteria: Criterion[]

Eligibility:
  - isEligible: boolean
  - metCriteria: Criterion[]
  - unmetCriteria: Criterion[]
  - missingInformation: string[]

Opportunity:
  - id: string
  - title: string
  - description: string
  - type: "scheme" | "scholarship" | "job" | "skill_program"
  - eligibilityCriteria: Criterion[]
  - applicationProcess: Step[]
  - deadline: datetime?
  - source: Source
  - lastUpdated: datetime
```

**Behavior**:
- Searches opportunity database using query filters
- Evaluates each eligibility criterion against user profile
- Ranks opportunities by relevance (eligibility + query match + deadline proximity)
- Identifies missing profile information needed for accurate matching
- Returns top 5 most relevant opportunities

### Eligibility Explainer

Generates simple language explanations of eligibility and application processes.

**Interface**:
```
EligibilityExplainer:
  - explainEligibility(eligibility: Eligibility, language: string) -> explanation: string
  - simplifyText(text: string, language: string) -> simplifiedText: string
  - explainCriterion(criterion: Criterion, met: boolean, language: string) -> explanation: string

Criterion:
  - id: string
  - type: "education" | "income" | "age" | "location" | "gender" | "employment" | "document"
  - condition: string
  - value: any
  - operator: "equals" | "greater_than" | "less_than" | "in_range" | "contains"
```

**Behavior**:
- Uses language model to generate explanations in simple language
- Translates technical terms to local language equivalents
- Explains why user meets or doesn't meet each criterion
- Avoids legal jargon and complex terminology
- Provides examples when criteria are unclear

### Application Guide Generator

Creates step-by-step application instructions.

**Interface**:
```
ApplicationGuideGenerator:
  - generateGuide(opportunity: Opportunity, profile: UserProfile, language: string) -> guide: ApplicationGuide

ApplicationGuide:
  - steps: Step[]
  - requiredDocuments: Document[]
  - deadline: datetime?
  - estimatedTime: string
  - helplineInfo: Contact?

Step:
  - number: int
  - instruction: string
  - type: "online" | "offline" | "document" | "payment"
  - url: string?
  - location: string?
  - details: string

Document:
  - name: string
  - description: string
  - required: boolean
  - howToObtain: string?
```

**Behavior**:
- Generates numbered steps in simple, actionable language
- Personalizes instructions based on user profile
- Includes URLs for online applications
- Provides physical locations for offline submissions
- Lists required documents with descriptions
- Highlights deadlines prominently

### Voice Handler

Manages voice input and output for users with limited literacy.

**Interface**:
```
VoiceHandler:
  - captureAudio() -> audioData: AudioData
  - speechToText(audioData: AudioData, language: string) -> text: string
  - textToSpeech(text: string, language: string) -> audioData: AudioData
  - filterNoise(audioData: AudioData) -> cleanAudio: AudioData

AudioData:
  - format: string
  - sampleRate: int
  - data: bytes
  - duration: float
```

**Behavior**:
- Captures audio from device microphone
- Applies noise filtering for better recognition
- Converts speech to text using STT service
- Generates natural-sounding speech from text
- Supports all local languages (Hindi, Telugu, Tamil, Bengali, Marathi)
- Handles recognition failures gracefully with retry prompts

### Profile Manager

Manages user profile data persistently.

**Interface**:
```
ProfileManager:
  - createProfile(userId: string) -> profile: UserProfile
  - getProfile(userId: string) -> profile: UserProfile
  - updateProfile(userId: string, updates: ProfileInfo) -> profile: UserProfile
  - deleteProfile(userId: string) -> void

UserProfile:
  - userId: string
  - education: string?
  - location: string?
  - income: number?
  - age: number?
  - gender: string?
  - employmentStatus: string?
  - preferredLanguage: string
  - createdAt: datetime
  - updatedAt: datetime
```

**Behavior**:
- Creates profiles for new users (anonymous or authenticated)
- Stores profile data persistently in database
- Updates profile incrementally as information is gathered
- Validates profile data before storage
- Handles missing profile fields gracefully

### Cache Manager

Manages local caching for offline support and bandwidth optimization.

**Interface**:
```
CacheManager:
  - cacheOpportunities(opportunities: Opportunity[]) -> void
  - getCachedOpportunities(filters: Filter[]) -> opportunities: Opportunity[]
  - cacheProfile(profile: UserProfile) -> void
  - getCachedProfile(userId: string) -> profile: UserProfile?
  - clearCache() -> void
  - getCacheSize() -> bytes: int

CacheEntry:
  - key: string
  - data: any
  - timestamp: datetime
  - expiresAt: datetime
```

**Behavior**:
- Caches frequently accessed opportunities locally
- Stores user profile for offline access
- Implements LRU eviction when cache is full
- Sets expiration times for cached data (opportunities: 24 hours, profile: 7 days)
- Compresses cached data to minimize storage
- Provides cache statistics for monitoring

## Data Models

### User Profile

```
UserProfile:
  - userId: string (primary key)
  - education: string? (e.g., "10th pass", "diploma", "degree")
  - location: string? (district or state)
  - income: number? (annual income in rupees)
  - age: number?
  - gender: string? ("male", "female", "other")
  - employmentStatus: string? ("employed", "unemployed", "student", "self-employed")
  - preferredLanguage: string (default: "hindi")
  - createdAt: datetime
  - updatedAt: datetime
```

### Opportunity

```
Opportunity:
  - id: string (primary key)
  - title: string
  - description: string
  - type: string ("scheme", "scholarship", "job", "skill_program")
  - eligibilityCriteria: Criterion[]
  - applicationProcess: Step[]
  - deadline: datetime?
  - source: Source
  - lastUpdated: datetime
  - tags: string[] (for search)
  - targetAudience: string[] (e.g., ["students", "women", "rural"])
```

### Conversation

```
Conversation:
  - conversationId: string (primary key)
  - userId: string (foreign key)
  - messages: Message[]
  - context: Context
  - language: string
  - startedAt: datetime
  - lastActivityAt: datetime
  - status: string ("active", "ended")
```

### Eligibility Criterion

```
Criterion:
  - id: string
  - type: string ("education", "income", "age", "location", "gender", "employment", "document")
  - condition: string (human-readable description)
  - operator: string ("equals", "greater_than", "less_than", "in_range", "contains")
  - value: any (the value to compare against)
  - required: boolean (whether this criterion is mandatory)
```

### Application Step

```
Step:
  - number: int
  - instruction: string (simple language description)
  - type: string ("online", "offline", "document", "payment")
  - url: string? (for online steps)
  - location: string? (for offline steps)
  - details: string (additional information)
```

### Source

```
Source:
  - name: string (e.g., "Ministry of Education")
  - url: string (official website)
  - lastVerified: datetime
  - contactInfo: Contact?
```

## Error Handling

### Error Categories

1. **User Input Errors**
   - Unrecognizable speech
   - Ambiguous queries
   - Invalid profile data

2. **System Errors**
   - Database connection failures
   - AI service timeouts
   - Cache corruption

3. **Network Errors**
   - Low bandwidth
   - Connection timeouts
   - Service unavailability

4. **Data Errors**
   - Missing opportunity data
   - Outdated information
   - Incomplete eligibility criteria

### Error Handling Strategies

**User Input Errors**:
- Unrecognizable speech: Ask user to repeat, offer text input alternative
- Ambiguous queries: Ask clarifying questions with specific options
- Invalid profile data: Explain validation requirements in simple language

**System Errors**:
- Database failures: Retry with exponential backoff, fall back to cached data
- AI service timeouts: Use simpler fallback responses, queue for retry
- Cache corruption: Clear cache and rebuild from source

**Network Errors**:
- Low bandwidth: Switch to low-bandwidth mode, disable voice features
- Connection timeouts: Retry with longer timeout, use cached data
- Service unavailability: Show user-friendly error message, suggest retry time

**Data Errors**:
- Missing data: Acknowledge limitation, provide partial results
- Outdated information: Show last update date, warn user to verify
- Incomplete criteria: Explain uncertainty, suggest contacting source

### Error Response Format

```
ErrorResponse:
  - code: string (error code for logging)
  - message: string (user-friendly message in local language)
  - suggestion: string (what user can do)
  - retryable: boolean
  - fallbackData: any? (cached or partial data if available)
```

### Graceful Degradation

- Voice features disabled → Text-only mode
- AI services unavailable → Rule-based matching
- Database unavailable → Cached data only
- Translation unavailable → English with apology message


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, several properties can be combined to eliminate redundancy:
- Entity extraction properties (1.3, 1.4, 1.5) can be combined into a single property about profile entity extraction
- Eligibility explanation properties (3.2, 3.3) can be combined into a single property about criterion listing
- Application guide properties (4.2, 4.3, 4.4) can be combined into a single property about required information inclusion
- Profile management properties (7.1, 7.2, 7.3) represent a round-trip property
- Source citation properties (10.1, 10.4) can be combined into a single property about source information
- Context management properties (11.1, 11.2, 11.5) can be combined into a single property about context preservation

### Core Properties

**Property 1: Query Intent Extraction**
*For any* text query in a supported language, the Query Processor should extract at least one valid intent with a confidence score between 0 and 1.
**Validates: Requirements 1.1**

**Property 2: Profile Entity Extraction and Storage**
*For any* query containing profile information (education, location, or employment status), the system should extract the entity and store it in the user profile, and subsequent profile retrieval should return the stored value.
**Validates: Requirements 1.3, 1.4, 1.5, 7.1, 7.2**

**Property 3: Ambiguity Detection**
*For any* query that lacks sufficient information for opportunity matching, the system should request clarifying information rather than returning empty or incorrect results.
**Validates: Requirements 1.6, 2.4**

**Property 4: Eligibility Evaluation Completeness**
*For any* opportunity with multiple eligibility criteria and any user profile, the Opportunity Matcher should evaluate every criterion and classify each as met, unmet, or indeterminate (due to missing profile data).
**Validates: Requirements 2.3**

**Property 5: Opportunity Ranking Consistency**
*For any* set of matching opportunities, if opportunity A has higher relevance score than opportunity B, then A should appear before B in the ranked results.
**Validates: Requirements 2.2**

**Property 6: Eligibility Explanation Completeness**
*For any* eligibility evaluation result, the explanation should list all met criteria when the user is eligible, and all unmet criteria when the user is ineligible.
**Validates: Requirements 3.2, 3.3**

**Property 7: Document Requirements Listing**
*For any* opportunity with document-based eligibility criteria, the explanation should include a list of all required documents.
**Validates: Requirements 3.5**

**Property 8: Application Guide Structure**
*For any* opportunity, the generated application guide should contain numbered steps, and if the opportunity has a deadline, the guide should include that deadline.
**Validates: Requirements 4.1, 4.4**

**Property 9: Application Method Information**
*For any* opportunity, the application guide should include either a URL (for online applications) or a physical location and document list (for offline applications).
**Validates: Requirements 4.2, 4.3**

**Property 10: Response Language Matching**
*For any* user query in a specific language, all generated responses (explanations, guides, recommendations) should be in that same language.
**Validates: Requirements 5.2**

**Property 11: Profile Update Persistence**
*For any* user profile and any valid profile update, applying the update and then retrieving the profile should reflect the updated values.
**Validates: Requirements 7.3**

**Property 12: Low-Bandwidth Response Compression**
*For any* response generated in low-bandwidth mode, the data size should be smaller than the same response in normal mode.
**Validates: Requirements 8.2**

**Property 13: Exponential Backoff Retry Timing**
*For any* sequence of failed network requests, the time between retry N and retry N+1 should be greater than the time between retry N-1 and retry N.
**Validates: Requirements 8.4**

**Property 14: Cache Hit for Frequent Access**
*For any* opportunity that has been accessed multiple times within the cache expiration window, subsequent accesses should be served from cache without database queries.
**Validates: Requirements 8.5**

**Property 15: Source Citation Presence**
*For any* opportunity presented to a user, the response should include the source name and official URL for verification.
**Validates: Requirements 10.1, 10.4**

**Property 16: Update Date Display**
*For any* opportunity information presented, the response should include the last update date of that information.
**Validates: Requirements 10.2**

**Property 17: Uncertainty Acknowledgment**
*For any* response with confidence score below a threshold (e.g., 0.7), the response should include an explicit acknowledgment of uncertainty.
**Validates: Requirements 10.3**

**Property 18: Eligibility Reasoning Inclusion**
*For any* eligibility determination, the explanation should include the reasoning (which profile values were compared against which criteria).
**Validates: Requirements 10.5**

**Property 19: Conversation Context Preservation**
*For any* conversation with multiple messages, follow-up queries should be able to reference entities and opportunities mentioned in previous messages within the same session.
**Validates: Requirements 11.1, 11.2, 11.5**

**Property 20: Topic Shift Detection**
*For any* conversation where a user's query introduces a new intent type different from the previous N messages, the system should recognize this as a topic shift and reset relevant context.
**Validates: Requirements 11.4**

**Property 21: Proactive Recommendations on Profile Completion**
*For any* user profile that transitions from incomplete to complete (all required fields filled), the system should generate opportunity recommendations without an explicit query.
**Validates: Requirements 12.1**

**Property 22: New Opportunity Notifications**
*For any* new opportunity added to the database that matches an existing user's profile, the system should create a notification for that user.
**Validates: Requirements 12.2**

**Property 23: Similar Opportunity Suggestions**
*For any* opportunity viewed by a user, the system should suggest at least one other opportunity of the same type or with overlapping eligibility criteria.
**Validates: Requirements 12.3**

**Property 24: Deadline-Based Prioritization**
*For any* two opportunities A and B where both match a user's profile and A's deadline is sooner than B's deadline, A should rank higher than B in recommendations.
**Validates: Requirements 12.4**

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit tests and property-based tests as complementary approaches:

**Unit Tests** focus on:
- Specific examples that demonstrate correct behavior
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions and failure modes
- Integration points between components
- UI rendering and interaction flows

**Property-Based Tests** focus on:
- Universal properties that hold across all inputs
- Comprehensive input coverage through randomization
- Invariants that must be maintained
- Round-trip properties (serialization, parsing)
- Metamorphic properties (relationships between operations)

Together, these approaches provide comprehensive coverage: unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Framework Selection**:
- **Python**: Use Hypothesis library
- **TypeScript/JavaScript**: Use fast-check library
- **Java**: Use jqwik library

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must include a comment tag referencing the design property
- Tag format: `# Feature: janmitra-ai, Property N: [property description]`
- Each correctness property must be implemented by exactly one property-based test

**Example Property Test Structure** (Python with Hypothesis):
```python
from hypothesis import given, strategies as st

# Feature: janmitra-ai, Property 2: Profile Entity Extraction and Storage
@given(
    query=st.text(min_size=10),
    education=st.sampled_from(["10th pass", "diploma", "degree", "postgraduate"]),
    user_id=st.uuids()
)
def test_profile_entity_extraction_and_storage(query, education, user_id):
    # Inject education into query
    query_with_education = f"{query} I have {education}"
    
    # Process query
    processor.process_query(query_with_education, user_id)
    
    # Retrieve profile
    profile = profile_manager.get_profile(user_id)
    
    # Verify education was extracted and stored
    assert profile.education == education
```

### Unit Testing Strategy

**Component-Level Tests**:
- Query Processor: Test intent classification, entity extraction for specific examples
- Opportunity Matcher: Test eligibility evaluation for known profiles and opportunities
- Eligibility Explainer: Test explanation generation for specific scenarios
- Application Guide Generator: Test guide structure for different opportunity types
- Voice Handler: Test audio capture, STT/TTS integration with mocked services
- Profile Manager: Test CRUD operations, validation
- Cache Manager: Test cache hit/miss, eviction, expiration

**Integration Tests**:
- End-to-end conversation flows (text and voice)
- Multi-turn conversations with context
- Profile building across multiple queries
- Opportunity search with various filters
- Error handling and recovery scenarios

**UI Tests**:
- Responsive layout at different screen sizes (320px, 375px, 768px)
- Touch target sizes for buttons and inputs
- Voice input activation and feedback
- Opportunity card rendering
- Loading states and error messages

**Edge Cases to Test**:
- Empty or whitespace-only queries
- Queries in unsupported languages
- Profiles with all fields missing
- Opportunities with no matching users
- Network failures during critical operations
- Cache corruption or expiration
- Very long conversations (>100 messages)
- Concurrent profile updates
- Malformed opportunity data

### Test Data Requirements

**Synthetic Opportunity Database**:
- At least 100 diverse opportunities covering all types (schemes, scholarships, jobs, skill programs)
- Variety of eligibility criteria combinations
- Mix of online and offline application processes
- Different deadline scenarios (past, near, far future, no deadline)
- Multiple languages for opportunity descriptions

**User Profile Generators**:
- Random profile generation with configurable completeness
- Edge case profiles (minimum age, maximum income, etc.)
- Profiles matching specific opportunities
- Profiles matching no opportunities

**Query Generators**:
- Natural language queries in all supported languages
- Queries with varying levels of detail
- Ambiguous queries requiring clarification
- Follow-up queries referencing previous context
- Voice-like queries (more conversational, less formal)

### Performance Testing

While not part of unit/property tests, the following performance characteristics should be validated:

- Query processing: < 500ms for text, < 2s for voice
- Opportunity matching: < 1s for database of 10,000 opportunities
- Response generation: < 1s for explanations and guides
- Cache retrieval: < 50ms
- Profile operations: < 100ms
- Low-bandwidth mode: Response size < 50KB

### Continuous Testing

- Run unit tests on every commit
- Run property tests nightly (due to longer execution time)
- Run integration tests before deployment
- Monitor test coverage (target: >80% for core components)
- Track property test failure rates to identify flaky tests
