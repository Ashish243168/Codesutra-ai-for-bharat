# Design Document: Saral Yojana AI

## Overview

Saral Yojana AI is a conversational AI assistant that democratizes access to government welfare scheme information for Indian citizens. The system uses natural language processing to understand queries in Hindi and English, retrieves relevant scheme information from a structured database, and presents responses in simple, accessible language optimized for users with varying literacy levels.

The architecture follows a modular design with clear separation between language processing, business logic, data access, and presentation layers. This enables independent updates to scheme data, language models, and user interfaces while maintaining system stability.

## Architecture

The system consists of five primary layers:

1. **Interface Layer**: Handles user input/output across multiple channels (web, mobile, voice)
2. **Language Processing Layer**: Detects language, processes queries, and generates responses
3. **Business Logic Layer**: Manages conversation flow, eligibility assessment, and scheme matching
4. **Data Access Layer**: Retrieves and manages scheme information from the database
5. **Analytics Layer**: Tracks usage metrics and impact measurements

```mermaid
graph TD
    A[User Interface] --> B[Language Processor]
    B --> C[Query Router]
    C --> D[Scheme Matcher]
    C --> E[Eligibility Assessor]
    C --> F[Conversation Manager]
    D --> G[Scheme Database]
    E --> G
    F --> H[Context Store]
    B --> I[Response Generator]
    I --> A
    A --> J[Analytics Tracker]
    J --> K[Metrics Database]
```

## Components and Interfaces

### 1. Language Processor

**Responsibility**: Detect language, parse user queries, and generate natural language responses.

**Interface**:
```typescript
interface LanguageProcessor {
  detectLanguage(text: string): Language;
  parseQuery(text: string, language: Language): ParsedQuery;
  generateResponse(data: ResponseData, language: Language, simplicity: SimplificationLevel): string;
}

enum Language {
  HINDI = "hi",
  ENGLISH = "en"
}

enum SimplificationLevel {
  BASIC = "basic",      // For users with basic literacy
  STANDARD = "standard" // For users with standard literacy
}

interface ParsedQuery {
  intent: QueryIntent;
  entities: Entity[];
  language: Language;
}

enum QueryIntent {
  SEARCH_SCHEME,
  CHECK_ELIGIBILITY,
  GET_BENEFITS,
  GET_APPLICATION_PROCESS,
  CLARIFICATION,
  OUT_OF_SCOPE
}

interface Entity {
  type: EntityType;
  value: string;
  confidence: number;
}

enum EntityType {
  SCHEME_NAME,
  CATEGORY,
  AGE,
  INCOME,
  LOCATION,
  OCCUPATION
}
```

### 2. Query Router

**Responsibility**: Route parsed queries to appropriate handlers based on intent.

**Interface**:
```typescript
interface QueryRouter {
  route(query: ParsedQuery, context: ConversationContext): QueryHandler;
}

interface QueryHandler {
  handle(query: ParsedQuery, context: ConversationContext): ResponseData;
}
```

### 3. Scheme Matcher

**Responsibility**: Search and retrieve schemes based on user queries.

**Interface**:
```typescript
interface SchemeMatcher {
  findByName(name: string, language: Language): Scheme | null;
  findByCategory(category: string, language: Language): Scheme[];
  findSimilar(query: string, language: Language): Scheme[];
  suggestAlternatives(scheme: Scheme): Scheme[];
}

interface Scheme {
  id: string;
  name: LocalizedText;
  category: string;
  description: LocalizedText;
  eligibilityCriteria: EligibilityCriterion[];
  benefits: Benefit[];
  applicationProcess: ApplicationStep[];
  documents: Document[];
  deadlines: Deadline[];
  status: SchemeStatus;
}

interface LocalizedText {
  en: string;
  hi: string;
}

enum SchemeStatus {
  ACTIVE,
  DISCONTINUED,
  UPCOMING
}
```

### 4. Eligibility Assessor

**Responsibility**: Evaluate user eligibility for schemes based on provided information.

**Interface**:
```typescript
interface EligibilityAssessor {
  assess(scheme: Scheme, userInfo: UserInfo): EligibilityResult;
  explainCriteria(scheme: Scheme, language: Language): string;
  suggestEligibleSchemes(userInfo: UserInfo): Scheme[];
}

interface UserInfo {
  age?: number;
  income?: number;
  location?: string;
  occupation?: string;
  gender?: string;
  category?: string; // SC/ST/OBC/General
}

interface EligibilityResult {
  eligible: boolean;
  matchedCriteria: EligibilityCriterion[];
  unmatchedCriteria: EligibilityCriterion[];
  explanation: string;
}

interface EligibilityCriterion {
  type: CriterionType;
  condition: string;
  value: any;
  description: LocalizedText;
}

enum CriterionType {
  AGE_RANGE,
  INCOME_LIMIT,
  LOCATION,
  OCCUPATION,
  GENDER,
  CATEGORY
}
```

### 5. Conversation Manager

**Responsibility**: Maintain conversation context and manage multi-turn interactions.

**Interface**:
```typescript
interface ConversationManager {
  createSession(userId: string): ConversationContext;
  updateContext(context: ConversationContext, query: ParsedQuery, response: ResponseData): ConversationContext;
  getContext(sessionId: string): ConversationContext;
  resolveReference(reference: string, context: ConversationContext): Entity | null;
}

interface ConversationContext {
  sessionId: string;
  userId: string;
  language: Language;
  history: Turn[];
  userInfo: UserInfo;
  currentScheme?: Scheme;
  timestamp: Date;
}

interface Turn {
  query: ParsedQuery;
  response: ResponseData;
  timestamp: Date;
}
```

### 6. Response Generator

**Responsibility**: Format response data into natural language appropriate for the user's literacy level.

**Interface**:
```typescript
interface ResponseGenerator {
  generateSchemeInfo(scheme: Scheme, language: Language, level: SimplificationLevel): string;
  generateEligibilityResponse(result: EligibilityResult, language: Language, level: SimplificationLevel): string;
  generateBenefitsResponse(benefits: Benefit[], language: Language, level: SimplificationLevel): string;
  generateApplicationGuide(steps: ApplicationStep[], documents: Document[], language: Language, level: SimplificationLevel): string;
  generateClarificationQuestion(query: ParsedQuery, language: Language): string;
}
```

### 7. Analytics Tracker

**Responsibility**: Log interactions and generate impact metrics.

**Interface**:
```typescript
interface AnalyticsTracker {
  logInteraction(context: ConversationContext, query: ParsedQuery, response: ResponseData): void;
  generateReport(startDate: Date, endDate: Date): ImpactReport;
}

interface ImpactReport {
  totalUsers: number;
  totalQueries: number;
  languageDistribution: Map<Language, number>;
  topSchemes: SchemePopularity[];
  ruralVsUrban: UsageBreakdown;
  categoryPopularity: Map<string, number>;
}

interface SchemePopularity {
  scheme: Scheme;
  queryCount: number;
  eligibilityCheckCount: number;
}

interface UsageBreakdown {
  rural: number;
  urban: number;
}
```

## Data Models

### Scheme Data Model

```typescript
interface Scheme {
  id: string;
  name: LocalizedText;
  category: string;
  description: LocalizedText;
  eligibilityCriteria: EligibilityCriterion[];
  benefits: Benefit[];
  applicationProcess: ApplicationStep[];
  documents: Document[];
  deadlines: Deadline[];
  status: SchemeStatus;
  targetPopulation: string[];
  officialUrl: string;
  lastUpdated: Date;
}

interface Benefit {
  type: BenefitType;
  description: LocalizedText;
  amount?: number;
  frequency?: string;
  conditions?: string[];
}

enum BenefitType {
  MONETARY,
  SUBSIDY,
  SERVICE,
  TRAINING,
  EQUIPMENT
}

interface ApplicationStep {
  stepNumber: number;
  description: LocalizedText;
  channel: ApplicationChannel;
  estimatedTime?: string;
}

enum ApplicationChannel {
  ONLINE,
  OFFLINE,
  COMMON_SERVICE_CENTER,
  BANK,
  POST_OFFICE
}

interface Document {
  name: LocalizedText;
  required: boolean;
  description: LocalizedText;
}

interface Deadline {
  type: DeadlineType;
  date?: Date;
  description: LocalizedText;
}

enum DeadlineType {
  APPLICATION_DEADLINE,
  RENEWAL_DEADLINE,
  ONGOING
}
```

### Database Schema

The system uses a document-based database (e.g., MongoDB) for flexible scheme storage:

```typescript
// Schemes Collection
{
  _id: ObjectId,
  schemeId: string,
  name: { en: string, hi: string },
  category: string,
  description: { en: string, hi: string },
  eligibilityCriteria: [
    {
      type: string,
      condition: string,
      value: any,
      description: { en: string, hi: string }
    }
  ],
  benefits: [...],
  applicationProcess: [...],
  documents: [...],
  deadlines: [...],
  status: string,
  targetPopulation: [string],
  officialUrl: string,
  lastUpdated: ISODate,
  searchKeywords: { en: [string], hi: [string] }
}

// Conversations Collection
{
  _id: ObjectId,
  sessionId: string,
  userId: string,
  language: string,
  history: [
    {
      query: {...},
      response: {...},
      timestamp: ISODate
    }
  ],
  userInfo: {...},
  currentScheme: string,
  createdAt: ISODate,
  lastActivity: ISODate
}

// Analytics Collection
{
  _id: ObjectId,
  sessionId: string,
  userId: string,
  timestamp: ISODate,
  language: string,
  intent: string,
  schemeId: string,
  location: string,
  userType: string, // rural/urban
  responseTime: number
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Language Response Consistency

*For any* user query in a specific language (Hindi or English), the system's response should be in the same language as the query.

**Validates: Requirements 1.1, 1.2**

### Property 2: Language Switch Detection

*For any* conversation where the user switches from one language to another, the system should detect the change and respond in the new language for all subsequent messages.

**Validates: Requirements 1.3**

### Property 3: Dominant Language Detection

*For any* query containing mixed Hindi and English text, the system should identify and respond in the dominant language (the language with more words/characters).

**Validates: Requirements 1.4**

### Property 4: Exact Scheme Name Retrieval

*For any* scheme in the database, querying by its exact name should return that specific scheme and no others.

**Validates: Requirements 2.1**

### Property 5: Category Filtering Completeness

*For any* category query, all returned schemes should belong to the queried category, and all schemes in the database belonging to that category should be returned.

**Validates: Requirements 2.2**

### Property 6: Clarification for Ambiguity

*For any* query that is ambiguous or lacks sufficient information to provide a definitive answer, the system should respond with a clarifying question rather than making assumptions.

**Validates: Requirements 2.3, 7.4, 9.1**

### Property 7: Suggestions for No Results

*For any* query that returns no matching schemes, the system should provide at least one suggestion (related scheme or category) rather than an empty response.

**Validates: Requirements 2.4**

### Property 8: Eligibility Criteria Completeness

*For any* scheme with eligibility criteria, when a user asks about eligibility, the response should include all criteria defined for that scheme.

**Validates: Requirements 3.1**

### Property 9: Eligibility Assessment Correctness

*For any* scheme and user information, the eligibility assessment result (eligible/ineligible) should match the logical evaluation of all eligibility criteria against the user's information.

**Validates: Requirements 3.2**

### Property 10: Alternative Scheme Suggestions

*For any* eligibility assessment that results in "ineligible", the response should include at least one alternative scheme suggestion.

**Validates: Requirements 3.3**

### Property 11: Numeric Threshold Precision

*For any* eligibility criterion with numeric thresholds (age, income), the response should include the exact numeric value, not vague terms like "low income" or "young".

**Validates: Requirements 3.4**

### Property 12: Benefits Information Completeness

*For any* scheme with defined benefits, when a user asks about benefits, the response should include all benefits listed for that scheme.

**Validates: Requirements 4.1**

### Property 13: Monetary Amount Formatting

*For any* benefit with a monetary amount, the response should include the amount formatted in Indian Rupees (₹) with clear context about what the amount represents.

**Validates: Requirements 4.2**

### Property 14: Conditional Benefits Explanation

*For any* benefit that has conditions or time limits, the response should include both the benefit description and its associated conditions/timeframes.

**Validates: Requirements 4.3**

### Property 15: Tiered Benefits Explanation

*For any* scheme with multiple benefit tiers, the response should explain all tiers and the criteria that determine which tier applies to a user.

**Validates: Requirements 4.4**

### Property 16: Application Steps Completeness

*For any* scheme with application steps, when a user asks how to apply, the response should include all steps in the correct sequential order.

**Validates: Requirements 5.1**

### Property 17: Required Documents Completeness

*For any* scheme with required documents, the response should list all documents marked as required.

**Validates: Requirements 5.2**

### Property 18: Application Channels Completeness

*For any* scheme with multiple application channels, the response should present all available channels.

**Validates: Requirements 5.3**

### Property 19: Deadline Information Inclusion

*For any* scheme with application deadlines, the response should clearly state the deadline date or timeframe.

**Validates: Requirements 5.4**

### Property 20: Jargon Avoidance

*For any* response generated by the system, the text should not contain words from a predefined jargon/bureaucratic terminology list, unless accompanied by a simple definition.

**Validates: Requirements 6.1, 6.2**

### Property 21: Readability Standards

*For any* response generated by the system, the average sentence length should not exceed 15 words, and vocabulary should be from a common word list appropriate for basic literacy.

**Validates: Requirements 6.3**

### Property 22: Process Step Formatting

*For any* response explaining a multi-step process (3 or more steps), the steps should be presented as a numbered list.

**Validates: Requirements 6.4**

### Property 23: Conversation Context Persistence

*For any* information provided by a user in a conversation (age, location, occupation), that information should be retained and accessible for all subsequent queries in the same session without requiring the user to repeat it.

**Validates: Requirements 7.1, 7.2**

### Property 24: Reference Resolution

*For any* user query containing references like "this scheme", "that program", or "it", the system should correctly resolve the reference to an entity mentioned in the conversation history.

**Validates: Requirements 7.3**

### Property 25: Session Logging Completeness

*For any* completed user session, the analytics log should contain an entry with all required fields: session ID, language used, schemes queried, and timestamp.

**Validates: Requirements 8.1**

### Property 26: Metrics Calculation Accuracy

*For any* set of logged sessions, the calculated metrics (unique users, queries per user, top schemes) should accurately reflect the aggregated data from the logs.

**Validates: Requirements 8.2, 8.3**

### Property 27: Impact Report Completeness

*For any* generated impact report, it should include all required metric categories: rural vs urban usage, language preferences, and scheme category popularity.

**Validates: Requirements 8.4**

### Property 28: Unknown Scheme Acknowledgment

*For any* query about a scheme that doesn't exist in the database, the response should explicitly acknowledge that the scheme is not found and suggest contacting official sources or provide alternative schemes.

**Validates: Requirements 9.2**

### Property 29: Error Message Language Consistency

*For any* error condition, the error message should be in the same language as the user's most recent query.

**Validates: Requirements 9.3**

### Property 30: Out-of-Scope Redirection

*For any* query that is clearly outside the system's scope (not related to government schemes), the response should politely redirect the user to scheme-related topics.

**Validates: Requirements 9.4**

### Property 31: Database Update Immediacy

*For any* scheme that is added or updated in the database, a query for that scheme immediately after the update should return the new or updated information.

**Validates: Requirements 10.2, 10.3**

### Property 32: Discontinued Scheme Handling

*For any* query about a discontinued scheme, the response should inform the user that the scheme is no longer active and suggest at least one active alternative scheme.

**Validates: Requirements 10.4**

## Error Handling

The system implements comprehensive error handling at multiple layers:

### 1. Input Validation Errors

- **Invalid Language Detection**: If language cannot be confidently detected, default to English and ask user to specify preference
- **Malformed Input**: Handle special characters, emojis, and non-text input gracefully
- **Empty Queries**: Prompt user with example questions

### 2. Data Access Errors

- **Database Connection Failures**: Return cached data if available, otherwise inform user of temporary unavailability
- **Missing Scheme Data**: Acknowledge limitation and suggest alternatives
- **Incomplete Scheme Information**: Present available information and note what's missing

### 3. Processing Errors

- **Intent Classification Failures**: Fall back to keyword-based search
- **Entity Extraction Failures**: Ask clarifying questions to gather needed information
- **Context Resolution Failures**: Ask user to be more specific

### 4. Response Generation Errors

- **Translation Failures**: Fall back to English with apology
- **Simplification Failures**: Present standard language version
- **Formatting Errors**: Return plain text without formatting

### Error Response Format

All errors should follow this structure:

```typescript
interface ErrorResponse {
  success: false;
  error: {
    code: string;
    message: LocalizedText;
    suggestion: string;
    fallbackData?: any;
  };
}
```

## Testing Strategy

The testing strategy employs a dual approach combining unit tests for specific scenarios and property-based tests for universal correctness guarantees.

### Unit Testing

Unit tests focus on:

1. **Specific Examples**: Test known scheme queries with expected responses
2. **Edge Cases**: Empty inputs, extremely long queries, special characters
3. **Integration Points**: Database connections, API endpoints, external services
4. **Error Conditions**: Network failures, invalid data, timeout scenarios

Example unit tests:
- Test that querying "PM-KISAN" returns the PM-KISAN scheme
- Test that an empty query prompts for input
- Test that a 10,000 character query is handled gracefully
- Test that database connection failure returns appropriate error

### Property-Based Testing

Property-based tests verify universal properties across randomized inputs. Each test should:

- Run minimum 100 iterations with randomized data
- Reference the specific design property being tested
- Use appropriate generators for test data

**Property Test Configuration**:

We will use **fast-check** (for TypeScript/JavaScript) as the property-based testing library.

Each property test must be tagged with a comment in this format:
```typescript
// Feature: saral-yojana-ai, Property 1: Language Response Consistency
```

**Test Data Generators**:

The following generators should be created for property tests:

1. **Scheme Generator**: Creates random valid schemes with all required fields
2. **Query Generator**: Creates random queries in Hindi, English, or mixed
3. **User Info Generator**: Creates random user information (age, income, location, etc.)
4. **Conversation Generator**: Creates random conversation histories
5. **Language Text Generator**: Creates random text in Hindi or English

**Example Property Test Structure**:

```typescript
// Feature: saral-yojana-ai, Property 1: Language Response Consistency
test('responses match query language', () => {
  fc.assert(
    fc.property(
      fc.record({
        query: fc.string(),
        language: fc.constantFrom('hi', 'en')
      }),
      async ({ query, language }) => {
        const response = await processQuery(query, language);
        const detectedLanguage = detectLanguage(response);
        expect(detectedLanguage).toBe(language);
      }
    ),
    { numRuns: 100 }
  );
});
```

### Test Coverage Goals

- **Unit Test Coverage**: Minimum 80% code coverage
- **Property Test Coverage**: All 32 correctness properties must have corresponding property tests
- **Integration Test Coverage**: All API endpoints and database operations
- **End-to-End Test Coverage**: Complete user journeys for major use cases

### Testing Priorities

1. **Critical Path**: Language processing, scheme retrieval, eligibility assessment
2. **User Experience**: Response quality, simplification, error messages
3. **Data Integrity**: Database operations, context management, analytics
4. **Performance**: Response time, concurrent users, database query optimization

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every pull request
- Run integration tests nightly
- Run end-to-end tests before each release
- Monitor production errors and add regression tests

