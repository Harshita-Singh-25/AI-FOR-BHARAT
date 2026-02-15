# Technical Design Document: SkillProof.AI

## Overview

### System Purpose

SkillProof.AI is a multi-agent AI system designed to transform unemployed Indian engineering graduates into job-ready candidates in 2-4 weeks (5x faster than the 3-6 month industry average). The platform addresses India's "Experience Paradox" by enabling users to build verifiable, company-specific skills through AI-guided learning, real-time mentorship, automated code review, and proactive job matching.

### Architecture Philosophy

The system follows a **serverless-first, event-driven, multi-agent architecture** built entirely on AWS managed services:

- **Serverless-First**: Zero server management using AWS Lambda, API Gateway, DynamoDB, and S3
- **Multi-Agent AI**: Six specialized AI agents (Company Intelligence, Roadmap Generator, Coding Mentor, Code Reviewer, Interview Simulator, Job Matcher) powered by AWS Bedrock
- **Event-Driven**: Asynchronous workflows orchestrated by Step Functions and EventBridge
- **Cost-Optimized**: Pay-per-use pricing, aggressive caching (60%+ hit rate), Spot instances for batch workloads

### Key Design Principles

1. **Scalability**: Auto-scale from 100 to 100,000 users without code changes through AWS managed services
2. **Cost Optimization**: Target $1/user/month through caching, ARM64 Lambdas, Spot instances, and Intelligent-Tiering storage
3. **Security-First**: Encryption everywhere (TLS 1.3 in transit, KMS at rest), least-privilege IAM, optional MFA
4. **Observability**: Full distributed tracing with X-Ray, custom CloudWatch dashboards, PagerDuty alerting


## High-Level Architecture

```mermaid
graph TB
    subgraph "FRONTEND LAYER"
        WEB[React Web App PWA<br/>Hosted on AWS Amplify<br/>CloudFront CDN]
        VSCODE[VS Code Extension<br/>TypeScript + WebSocket Client<br/>Local development environment]
        MOBILE[Mobile App Optional<br/>React Native<br/>Future release]
    end
    
    subgraph "API & ORCHESTRATION LAYER"
        APIGW_REST[API Gateway REST<br/>CRUD operations<br/>Lambda authorizer]
        APIGW_WS[API Gateway WebSocket<br/>Real-time mentor<br/>Persistent connections]
        SF[Step Functions<br/>Multi-agent orchestration<br/>Company analysis workflow]
        COGNITO[AWS Cognito<br/>User authentication<br/>JWT tokens + MFA]
    end
    
    subgraph "AI AGENT LAYER - Real-Time"
        INTEL[Company Intelligence Agent<br/>Lambda 2GB ARM64<br/>Scraping + Analysis]
        ROADMAP[Adaptive Roadmap Agent<br/>Lambda 1GB ARM64<br/>Personalized planning]
        CURATOR[Learning Path Curator<br/>Lambda 1GB ARM64<br/>Resource curation]
        MENTOR[Coding Mentor Agent<br/>Lambda 2GB ARM64<br/>Real-time hints]
    end
    
    subgraph "AI AGENT LAYER - Batch"
        REVIEW[Code Review Agent<br/>AWS Batch c5.xlarge Spot<br/>CodeGuru + Bedrock]
        INTERVIEW[Interview Simulator<br/>Lambda 2GB ARM64<br/>Polly + Transcribe]
        MATCHER[Job Matcher Agent<br/>Lambda 512MB ARM64<br/>EventBridge scheduled]
    end
    
    subgraph "DATA LAYER"
        DDB[(DynamoDB On-Demand<br/>Users, Projects, Reviews<br/>Jobs, Sessions)]
        S3[(S3 Intelligent-Tiering<br/>Resumes, Code, Recordings<br/>KMS encrypted)]
        REDIS[(ElastiCache Redis<br/>cache.t3.medium<br/>AI response cache)]
    end
    
    subgraph "ML & ANALYSIS"
        BEDROCK[AWS Bedrock<br/>Claude 3.5 Sonnet<br/>All AI logic]
        CODEGURU[AWS CodeGuru Reviewer<br/>Security + Performance<br/>$0.75 per review]
        POLLY[Amazon Polly Neural TTS<br/>Indian English voices<br/>Raveena, Aditi]
        TRANSCRIBE[Amazon Transcribe<br/>Real-time STT<br/>Indian English]
        COMPREHEND[Amazon Comprehend<br/>Sentiment + NLP<br/>Entity extraction]
    end
    
    subgraph "EXTERNAL INTEGRATIONS"
        LINKEDIN[LinkedIn Jobs API<br/>OAuth 2.0<br/>$99/month]
        NAUKRI[Naukri API<br/>Rate-limited<br/>1 req/sec]
        ANGELLIST[AngelList API<br/>Startup jobs<br/>Free tier]
        GITHUB[GitHub API<br/>Webhooks + REST<br/>5000 req/hr]
    end
    
    WEB --> APIGW_REST
    VSCODE --> APIGW_WS
    MOBILE --> APIGW_REST
    
    APIGW_REST --> COGNITO
    APIGW_WS --> COGNITO
    APIGW_REST --> SF
    
    SF --> INTEL
    SF --> ROADMAP
    SF --> CURATOR
    
    APIGW_WS --> MENTOR
    GITHUB --> REVIEW
    APIGW_REST --> INTERVIEW
    
    MATCHER --> LINKEDIN
    MATCHER --> NAUKRI
    MATCHER --> ANGELLIST
    
    INTEL --> BEDROCK
    ROADMAP --> BEDROCK
    CURATOR --> BEDROCK
    MENTOR --> BEDROCK
    REVIEW --> BEDROCK
    REVIEW --> CODEGURU
    INTERVIEW --> BEDROCK
    INTERVIEW --> POLLY
    INTERVIEW --> TRANSCRIBE
    INTERVIEW --> COMPREHEND
    
    INTEL --> DDB
    ROADMAP --> DDB
    CURATOR --> REDIS
    MENTOR --> REDIS
    REVIEW --> DDB
    INTERVIEW --> DDB
    INTERVIEW --> S3
    MATCHER --> DDB
    
    DDB --> S3
```


## Component Specifications

### Agent 1: Company Intelligence Agent

#### Technology Stack

- **Runtime**: AWS Lambda (Python 3.12, ARM64 Graviton2)
- **Memory**: 2048 MB (optimized for web scraping and data processing)
- **Timeout**: 5 minutes (300 seconds)
- **Concurrency**: Reserved capacity: 5 (for popular companies like Razorpay, Zerodha, Cred)
- **Trigger**: User action (manual input of company name via API Gateway)
- **IAM Role**: Read/Write DynamoDB, Read Secrets Manager, Invoke Bedrock

#### Input Schema

```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "targetCompany": "Razorpay",
  "requestTimestamp": "2026-02-15T10:30:00Z",
  "forceRefresh": false
}
```

#### Process Flow

1. **Cache Check** (0-2 seconds):
   - Query DynamoDB table `company_intelligence_cache`
   - Partition key: `company_name` (e.g., "Razorpay")
   - Check TTL: 7 days (604800 seconds)
   - If cache hit and not expired → Return cached data
   - If cache miss or `forceRefresh=true` → Proceed to scraping

2. **Job API Scraping** (10-30 seconds):
   - **LinkedIn Jobs API**: OAuth 2.0 authentication, fetch 100 most recent jobs
   - **Naukri API**: Rate limit 1 req/sec, fetch 50 jobs with exponential backoff
   - **AngelList API**: Free tier, fetch startup jobs (limit 100)
   - Parse job descriptions for: required skills, experience level, salary range

3. **Company Tech Blog Scraping** (15-30 seconds):
   - Identify tech blog URL (e.g., `razorpay.com/blog/engineering`)
   - Use BeautifulSoup with `requests` library
   - Respect `robots.txt` (check before scraping)
   - Extract: technology mentions, architecture patterns, case studies
   - Limit: 20 most recent blog posts

4. **GitHub Repository Analysis** (20-40 seconds):
   - Query GitHub API for organization repositories
   - Sort by stars (top 10 repositories)
   - Analyze: primary languages, frameworks in `package.json`/`requirements.txt`
   - Extract README.md technology stack sections

5. **Glassdoor Interview Data** (15-30 seconds):
   - Scrape interview experiences (Selenium headless Chrome)
   - Rate limit: 1 page per 5 seconds
   - Extract: common interview questions, difficulty level, process stages
   - Limit: 30 most recent interview experiences

6. **Data Aggregation & Analysis** (5-10 seconds):
   - Invoke AWS Bedrock (Claude 3.5 Sonnet) with prompt:
     ```
     Analyze the following data about {company_name} and extract:
     1. Top 10 most frequent technical skills with occurrence percentage
     2. Technology stack breakdown (backend, frontend, infrastructure)
     3. Common interview patterns and difficulty assessment
     
     Data: {scraped_data}
     ```
   - Parse Bedrock response into structured format

7. **Caching & Storage** (1-2 seconds):
   - Store aggregated results in DynamoDB with TTL
   - Cache in ElastiCache Redis (key: `company:{company_name}`, TTL: 24 hours)
   - Update user profile with `targetCompany` field


#### Output Schema

```json
{
  "companyName": "Razorpay",
  "dataCollectedAt": "2026-02-15T10:35:00Z",
  "dataSourcesUsed": ["LinkedIn", "Naukri", "AngelList", "TechBlog", "GitHub", "Glassdoor"],
  "techStack": {
    "backend": ["GraphQL", "Node.js", "Redis", "PostgreSQL", "Kafka"],
    "frontend": ["React", "TypeScript", "Redux"],
    "infrastructure": ["AWS", "Docker", "Kubernetes", "Terraform"],
    "tools": ["Git", "Jenkins", "Datadog", "Sentry"]
  },
  "skillFrequency": {
    "GraphQL": 0.73,
    "Redis": 0.68,
    "Docker": 0.45,
    "Kubernetes": 0.38,
    "TypeScript": 0.82,
    "PostgreSQL": 0.61
  },
  "jobData": {
    "totalJobsAnalyzed": 47,
    "backendRoles": 34,
    "frontendRoles": 13,
    "avgSalaryRange": "₹8-10 LPA",
    "experienceRequired": "0-2 years"
  },
  "interviewPatterns": {
    "commonQuestions": [
      "GraphQL schema design and optimization",
      "Microservices architecture patterns",
      "Payment system idempotency",
      "Redis caching strategies"
    ],
    "difficulty": "medium",
    "processStages": ["Phone screen", "Technical round 1", "Technical round 2", "Hiring manager"]
  },
  "companySpecificPatterns": [
    "Idempotency keys for payment APIs",
    "Event-driven architecture with Kafka",
    "GraphQL federation for microservices"
  ]
}
```

#### Error Handling

1. **API Rate Limit Exceeded**:
   - Implement exponential backoff: 1s, 2s, 4s, 8s, 16s, 32s
   - After 5 retries → Log error, continue with available data
   - Mark source as "unavailable" in response

2. **Scraping Blocked (403/429)**:
   - Fallback to cached generic company data (if available)
   - Return partial results with warning message
   - Alert operations team via SNS for manual review

3. **Bedrock Unavailable (500/503)**:
   - Retry up to 3 times with 2-second delay
   - If still failing → Return raw scraped data without AI analysis
   - Log error to CloudWatch with high severity

4. **Timeout (>5 minutes)**:
   - Lambda timeout → Return partial results collected so far
   - Store partial data in DynamoDB with `incomplete=true` flag
   - Schedule retry job in SQS for background completion


### Agent 2: Adaptive Roadmap Generator

#### Technology Stack

- **Runtime**: AWS Lambda (Python 3.12, ARM64 Graviton2)
- **Memory**: 1024 MB
- **Timeout**: 2 minutes (120 seconds)
- **Concurrency**: On-demand (no reserved capacity)
- **Trigger**: User action after company intelligence completes
- **IAM Role**: Read/Write DynamoDB, Invoke Bedrock

#### Input Schema

```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "companyIntelligence": {
    "companyName": "Razorpay",
    "skillFrequency": {"GraphQL": 0.73, "Redis": 0.68},
    "companySpecificPatterns": ["Idempotency keys", "Event-driven architecture"]
  },
  "userProfile": {
    "currentSkills": ["React", "Node.js", "MongoDB"],
    "availableTime": {
      "totalMonths": 3,
      "hoursPerDay": 3,
      "totalHours": 270
    }
  },
  "matchPercentage": 60
}
```

#### Process Flow

1. **Skill Gap Identification** (1-2 seconds):
   - Compare `userProfile.currentSkills` with `companyIntelligence.skillFrequency`
   - Categorize missing skills:
     - **Critical**: frequency >60% (e.g., GraphQL: 73%)
     - **Medium**: frequency 40-60% (e.g., Redis: 68%)
     - **Nice-to-have**: frequency <40%
   - Calculate hours needed per skill (based on complexity):
     - New framework: 60-80 hours
     - New tool: 20-40 hours
     - New pattern: 10-20 hours

2. **Timeline Optimization** (2-3 seconds):
   - Total available hours: `totalMonths × 30 × hoursPerDay`
   - Allocate hours: Critical (50%), Medium (30%), Interview prep (20%)
   - If timeline short (<1 month): Focus on 1 critical skill only
   - If timeline medium (1-3 months): Include 2-3 skills sequentially
   - If timeline long (>3 months): Include 3-5 skills with integration projects

3. **Roadmap Generation with Bedrock** (5-8 seconds):
   - Invoke AWS Bedrock with prompt:
     ```
     Create a week-by-week learning roadmap for a user with:
     - Current skills: {currentSkills}
     - Target company: {companyName}
     - Missing skills: {criticalSkills}
     - Available time: {totalHours} hours over {totalMonths} months
     - Hours per day: {hoursPerDay}
     
     For each week, provide:
     1. Learning objectives (30% of time)
     2. Hands-on project tasks (50% of time)
     3. Review and iteration (10% of time)
     4. Interview preparation (10% of time)
     
     Include specific milestones and deliverables.
     ```
   - Parse Bedrock response into structured weekly format

4. **Resource Curation** (3-5 seconds):
   - For each skill, curate resources:
     - Official documentation links
     - High-quality tutorials (YouTube, freeCodeCamp)
     - Company tech blog posts
     - GitHub example repositories
   - Store resource links in roadmap structure

5. **Storage & Tracking Setup** (1-2 seconds):
   - Store roadmap in DynamoDB table `learning_roadmaps`
   - Partition key: `userId`
   - Sort key: `roadmapId` (UUID)
   - Initialize progress tracking: `completedWeeks: 0`, `currentWeek: 1`


#### Output Schema

```json
{
  "roadmapId": "roadmap-550e8400-e29b-41d4-a716-446655440000",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "targetCompany": "Razorpay",
  "createdAt": "2026-02-15T10:40:00Z",
  "totalDuration": {
    "months": 3,
    "weeks": 12,
    "totalHours": 270
  },
  "skillsToLearn": [
    {
      "skill": "GraphQL",
      "priority": "critical",
      "allocatedHours": 80,
      "weeks": [1, 2, 3, 4]
    },
    {
      "skill": "Redis",
      "priority": "critical",
      "allocatedHours": 60,
      "weeks": [5, 6, 7]
    }
  ],
  "weeklyPlan": [
    {
      "weekNumber": 1,
      "skill": "GraphQL",
      "objectives": [
        "Understand GraphQL fundamentals (queries, mutations, subscriptions)",
        "Learn schema design principles",
        "Study Razorpay's GraphQL patterns from tech blog"
      ],
      "learningResources": [
        {"type": "documentation", "url": "https://graphql.org/learn/", "estimatedHours": 4},
        {"type": "tutorial", "url": "https://www.howtographql.com/", "estimatedHours": 6},
        {"type": "company_blog", "url": "https://razorpay.com/blog/graphql-api", "estimatedHours": 2}
      ],
      "projectTasks": [
        "Build simple GraphQL API with Node.js and Apollo Server",
        "Implement queries for user and product data",
        "Add mutations for creating and updating records"
      ],
      "deliverables": [
        "Working GraphQL API with 5+ queries and 3+ mutations",
        "GitHub repository with README documentation"
      ],
      "estimatedHours": 21
    }
  ],
  "milestones": [
    {
      "week": 4,
      "milestone": "Complete GraphQL project with 85%+ code quality",
      "deliverable": "Payment API with GraphQL (Razorpay-inspired patterns)"
    },
    {
      "week": 7,
      "milestone": "Complete Redis caching project",
      "deliverable": "API with Redis caching layer (60%+ cache hit rate)"
    },
    {
      "week": 12,
      "milestone": "Interview ready",
      "deliverable": "Portfolio with 2 production-quality projects"
    }
  ],
  "estimatedOutcome": {
    "currentMatch": 60,
    "targetMatch": 87,
    "improvement": 27,
    "timeToJobReady": "12 weeks"
  }
}
```


### Agent 3: Real-Time Coding Mentor

#### Technology Stack

- **Runtime**: AWS Lambda (Python 3.12, ARM64 Graviton2)
- **Memory**: 2048 MB (for Bedrock invocations)
- **Timeout**: 30 seconds (WebSocket connection timeout)
- **Concurrency**: Provisioned capacity: 10 (for low latency)
- **Trigger**: WebSocket message from VS Code extension
- **IAM Role**: Read/Write ElastiCache, Invoke Bedrock

#### WebSocket Connection Flow

1. **Connection Establishment**:
   - User opens VS Code extension
   - Extension connects to `wss://api.skillproof.ai/v1/mentor`
   - API Gateway validates Cognito JWT token
   - Connection stored in DynamoDB table `websocket_connections`
   - Connection ID mapped to userId

2. **Message Format (Client → Server)**:
```json
{
  "action": "getHint",
  "data": {
    "sessionId": "session-uuid",
    "code": "type Payment { amount: Float }",
    "cursorLine": 2,
    "cursorColumn": 25,
    "fileName": "schema.graphql",
    "projectContext": {
      "language": "GraphQL",
      "framework": "Apollo Server",
      "targetCompany": "Razorpay"
    },
    "recentChanges": [
      {"line": 1, "change": "added", "content": "type Payment {"},
      {"line": 2, "change": "added", "content": "  amount: Float"}
    ]
  }
}
```

#### Process Flow

1. **Debouncing** (handled by VS Code extension):
   - Extension waits 3 seconds after last keystroke
   - Prevents excessive API calls during active typing
   - Reduces costs and improves user experience

2. **Cache Check** (100-500ms):
   - Generate cache key: `SHA256(code_snippet + projectContext)`
   - Query ElastiCache Redis: `GET mentor:hint:{cache_key}`
   - If cache hit (target: 60%+ hit rate) → Return cached hint immediately
   - If cache miss → Proceed to Bedrock invocation

3. **Context Enrichment** (200-500ms):
   - Fetch user's target company patterns from DynamoDB
   - Retrieve company-specific best practices
   - Load previous hints from session history (last 5 interactions)

4. **Bedrock Invocation** (2-5 seconds):
   - Invoke AWS Bedrock (Claude 3.5 Sonnet) with prompt:
     ```
     You are an expert coding mentor helping a user learn {language} for {targetCompany}.
     
     Current code context:
     {code}
     
     User is at line {cursorLine}, column {cursorColumn}.
     
     Company-specific patterns to follow:
     {companyPatterns}
     
     Provide a brief, actionable hint (NOT full solution) to improve this code.
     Focus on:
     1. Best practices for {targetCompany}
     2. Common mistakes to avoid
     3. Performance or security considerations
     
     Keep hint under 100 words.
     ```
   - Parse Bedrock response

5. **Response Caching** (50-100ms):
   - Store hint in Redis: `SET mentor:hint:{cache_key} {hint} EX 86400` (24-hour TTL)
   - Update cache hit rate metric in CloudWatch

6. **Response Delivery** (100-200ms):
   - Send hint via WebSocket to VS Code extension
   - Log interaction in DynamoDB for analytics


#### Message Format (Server → Client)

```json
{
  "action": "hint",
  "data": {
    "message": "💡 For financial data, use Int (paise) instead of Float to avoid floating-point precision errors. Razorpay stores amounts in paise (₹1 = 100 paise) for accurate calculations.",
    "severity": "warning",
    "category": "best_practice",
    "references": [
      {
        "title": "Razorpay Amount Handling",
        "url": "https://razorpay.com/docs/payments/amount-handling"
      }
    ],
    "codeExample": "type Payment {\n  amountInPaise: Int!\n  currency: String!\n}",
    "cached": false,
    "responseTime": 3200
  }
}
```

#### Error Handling

1. **WebSocket Connection Drop**:
   - Extension detects disconnect
   - Buffer messages locally (max 10 messages)
   - Auto-reconnect with exponential backoff: 1s, 2s, 4s, 8s
   - Replay buffered messages after reconnection

2. **Bedrock Timeout (>10 seconds)**:
   - Return generic hint from fallback templates
   - Log timeout error to CloudWatch
   - Alert if timeout rate >5%

3. **Redis Unavailable**:
   - Skip cache check, invoke Bedrock directly
   - Log cache miss to CloudWatch
   - Alert if cache unavailability >1 minute

4. **Rate Limiting**:
   - Limit: 100 hints per user per hour
   - If exceeded → Return message: "Rate limit reached. Please wait before requesting more hints."
   - Reset counter every hour


### Agent 4: Code Review Agent

#### Technology Stack

- **Runtime**: AWS Batch (Docker container on EC2 Spot Instances)
- **Instance Type**: c5.xlarge (4 vCPU, 8 GB RAM)
- **Spot Instance**: 70% cost savings vs On-Demand
- **Timeout**: 15 minutes (900 seconds)
- **Trigger**: GitHub webhook → API Gateway → SQS → Batch Job
- **IAM Role**: Read GitHub API, Invoke CodeGuru, Invoke Bedrock, Read/Write DynamoDB, Read/Write S3

#### Input Schema

```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "projectId": "project-uuid",
  "githubRepoUrl": "https://github.com/rohan-kumar/razorpay-graphql-api",
  "commitSha": "a1b2c3d4e5f6",
  "targetCompany": "Razorpay",
  "iterationNumber": 1
}
```

#### Process Flow

1. **GitHub Code Fetch** (10-30 seconds):
   - Clone repository using GitHub API
   - Fetch all files (limit: 10,000 files, 100 MB total)
   - Parse project structure: detect language, framework, dependencies
   - Count lines of code (LOC) for metrics

2. **AWS CodeGuru Reviewer Invocation** (3-5 minutes):
   - Create CodeGuru repository association
   - Trigger code review for commit SHA
   - Wait for analysis completion (polling every 30 seconds)
   - Extract findings:
     - **Security**: SQL injection, XSS, hardcoded secrets, insecure dependencies
     - **Performance**: N+1 queries, inefficient algorithms, memory leaks
     - **Code Quality**: Code smells, duplicated code, complex functions

3. **Company Pattern Analysis with Bedrock** (2-3 minutes):
   - Invoke AWS Bedrock with prompt:
     ```
     Analyze this code for a {targetCompany} backend engineer position.
     
     Code files: {code_files}
     CodeGuru findings: {codeguru_findings}
     Company patterns: {company_specific_patterns}
     
     Provide structured feedback:
     1. Strengths (0-10 score for each):
        - Code organization
        - Error handling
        - Testing coverage
        - Documentation quality
     
     2. Critical Issues (with line numbers):
        - Security vulnerabilities
        - Performance bottlenecks
        - Logic errors
     
     3. Company-Specific Improvements:
        - Patterns {targetCompany} uses that are missing
        - Best practices from {targetCompany} tech blog
     
     4. Overall Score (0-100):
        - Security: 30%
        - Performance: 20%
        - Code Quality: 30%
        - Company Patterns: 20%
     ```
   - Parse Bedrock response into structured format

4. **Score Calculation** (1-2 seconds):
   - **Security Score** (30%):
     - 0 critical vulnerabilities: 100%
     - 1-2 critical: 70%
     - 3+ critical: 40%
   - **Performance Score** (20%):
     - Based on CodeGuru performance findings
     - 0 issues: 100%, 1-2 issues: 80%, 3+ issues: 60%
   - **Code Quality Score** (30%):
     - Based on code smells, duplication, complexity
     - Weighted average from CodeGuru metrics
   - **Company Patterns Score** (20%):
     - Based on Bedrock analysis of company-specific patterns
     - 5+ patterns implemented: 100%, 3-4: 80%, 1-2: 60%, 0: 40%
   - **Overall Score**: Weighted sum of above

5. **Report Generation** (2-3 seconds):
   - Generate detailed HTML report with:
     - Executive summary
     - Score breakdown with visualizations
     - Line-by-line issues with severity
     - Improvement recommendations
     - Code examples for fixes
   - Store report in S3: `s3://skillproof-reviews/{userId}/{projectId}/report_v{iteration}.html`

6. **Storage & Notification** (1-2 seconds):
   - Store review metadata in DynamoDB table `code_reviews`
   - If score >=85%: Mark project as "Approved", trigger resume update
   - If score <85%: Mark as "Needs Improvement", allow resubmission
   - Send SNS notification to user with score and report link


#### Output Schema

```json
{
  "reviewId": "review-uuid",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "projectId": "project-uuid",
  "iterationNumber": 1,
  "reviewedAt": "2026-02-15T11:00:00Z",
  "projectMetadata": {
    "githubRepoUrl": "https://github.com/rohan-kumar/razorpay-graphql-api",
    "commitSha": "a1b2c3d4e5f6",
    "linesOfCode": 1247,
    "language": "JavaScript",
    "framework": "Node.js + Apollo Server"
  },
  "scores": {
    "overall": 88,
    "security": 95,
    "performance": 85,
    "codeQuality": 82,
    "companyPatterns": 90
  },
  "strengths": [
    {
      "category": "Code Organization",
      "score": 9,
      "description": "Well-structured with clear separation of concerns (resolvers, schema, models)"
    },
    {
      "category": "Error Handling",
      "score": 8,
      "description": "Comprehensive error handling with custom error classes"
    },
    {
      "category": "Company Patterns",
      "score": 9,
      "description": "Implements idempotency keys for mutations (Razorpay pattern)"
    }
  ],
  "criticalIssues": [
    {
      "severity": "medium",
      "category": "performance",
      "file": "src/resolvers/payment.js",
      "line": 45,
      "issue": "N+1 query problem in payment history resolver",
      "recommendation": "Use DataLoader to batch database queries",
      "codeExample": "const paymentLoader = new DataLoader(keys => batchLoadPayments(keys));"
    }
  ],
  "companySpecificImprovements": [
    {
      "pattern": "Event-driven architecture",
      "currentImplementation": "Synchronous payment processing",
      "recommendation": "Emit events to Kafka/SQS after payment creation for async processing",
      "razorpayReference": "https://razorpay.com/blog/event-driven-payments"
    }
  ],
  "status": "approved",
  "reportUrl": "https://skillproof-reviews.s3.ap-south-1.amazonaws.com/550e8400.../report_v1.html",
  "nextSteps": [
    "Resume automatically updated with this project",
    "Project added to portfolio",
    "Ready for interview simulation"
  ]
}
```


### Agent 5: Voice Interview Simulator

#### Technology Stack

- **Runtime**: AWS Lambda (Python 3.12, ARM64 Graviton2)
- **Memory**: 2048 MB (for audio processing)
- **Timeout**: 25 minutes (1500 seconds for full interview)
- **Concurrency**: On-demand (interviews are scheduled, not concurrent)
- **Trigger**: User action (Start Mock Interview button)
- **IAM Role**: Read S3/GitHub, Invoke Bedrock, Invoke Polly, Invoke Transcribe, Invoke Comprehend, Read/Write DynamoDB

#### Input Schema

```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "projectId": "project-uuid",
  "interviewType": "technical",
  "duration": 20,
  "targetCompany": "Razorpay"
}
```

#### Process Flow

1. **Project Context Loading** (3-5 seconds):
   - Fetch project code from S3 or GitHub
   - Load code review report for weak areas
   - Fetch company interview patterns from DynamoDB
   - Parse project README for key features

2. **Question Generation with Bedrock** (5-8 seconds):
   - Invoke AWS Bedrock with prompt:
     ```
     Generate 5-7 technical interview questions for a candidate who built:
     Project: {projectName}
     Tech Stack: {techStack}
     Target Company: {targetCompany}
     
     Candidate's weak areas from code review: {weakAreas}
     Company interview patterns: {interviewPatterns}
     
     Questions should:
     1. Focus on the candidate's actual project code
     2. Include follow-up questions based on answers
     3. Cover: architecture decisions, trade-offs, scaling, error handling
     4. Match {targetCompany} interview difficulty
     
     Format: JSON array of question objects with difficulty level
     ```
   - Parse questions into structured format

3. **Interview Session Initialization** (1-2 seconds):
   - Create session in DynamoDB table `interview_sessions`
   - Store: sessionId, userId, projectId, questions, startTime
   - Initialize: currentQuestionIndex: 0, transcript: []

4. **Question-Answer Loop** (15-20 minutes):
   
   **For each question:**
   
   a. **Text-to-Speech with Amazon Polly** (1-2 seconds):
      - Convert question text to speech
      - Voice: Raveena (Indian English, Neural TTS)
      - Output format: MP3, 24kHz sample rate
      - Stream audio to frontend via WebSocket
   
   b. **User Answer Recording** (30-120 seconds):
      - Frontend captures audio from microphone
      - Stream audio chunks to Lambda via WebSocket
      - Store audio in S3: `s3://skillproof-interviews/{sessionId}/q{n}_audio.mp3`
   
   c. **Speech-to-Text with Amazon Transcribe** (2-4 seconds):
      - Invoke real-time streaming transcription
      - Language: en-IN (Indian English)
      - Output: Transcript with timestamps and confidence scores
   
   d. **Answer Analysis with Bedrock** (3-5 seconds):
      - Invoke AWS Bedrock with prompt:
        ```
        Question asked: {question}
        User's answer: {transcript}
        Project code context: {relevantCode}
        
        Analyze the answer for:
        1. Technical Accuracy (0-100): Does answer match the code?
        2. Clarity (0-100): Is explanation understandable?
        3. Confidence Markers: Count filler words ("um", "like", "basically")
        4. Completeness (0-100): Did they cover key points?
        
        Generate adaptive follow-up question based on answer quality.
        ```
      - Parse analysis results
   
   e. **Adaptive Follow-up** (1-2 seconds):
      - If answer score >80%: Ask deeper technical question
      - If answer score 50-80%: Ask clarifying question
      - If answer score <50%: Provide hint and rephrase question
      - Convert follow-up to speech with Polly
   
   f. **Continue Loop**: Repeat for 5-7 questions or 15-20 minutes

5. **Interview Completion & Analysis** (5-10 seconds):
   
   a. **Sentiment Analysis with Amazon Comprehend**:
      - Analyze full transcript for sentiment (positive, neutral, negative)
      - Extract key phrases and entities
      - Detect confidence level from language patterns
   
   b. **Performance Scoring**:
      - **Technical Accuracy** (0-100): Average of all answer accuracy scores
      - **Communication Quality** (0-100): Based on clarity scores and filler word count
      - **Confidence Level** (0-100): Based on sentiment analysis and speaking pace
      - **Overall Score**: Weighted average (Technical: 50%, Communication: 30%, Confidence: 20%)
   
   c. **Feedback Report Generation**:
      - Strengths: Best-answered questions
      - Areas for Improvement: Low-scoring questions with explanations
      - Filler Word Count: Total "um", "like", "basically" occurrences
      - Speaking Pace: Words per minute (target: 120-150 wpm)
      - Recommendations: Practice areas, resources

6. **Storage & Notification** (2-3 seconds):
   - Store transcript in S3 (encrypted): `s3://skillproof-interviews/{sessionId}/transcript.json`
   - Store audio recording in S3 (encrypted, 30-day retention)
   - Store performance metrics in DynamoDB
   - If overall score >=85%: Mark user as "Interview Ready"
   - Send SNS notification with feedback report link


#### Output Schema

```json
{
  "sessionId": "interview-session-uuid",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "projectId": "project-uuid",
  "completedAt": "2026-02-15T11:30:00Z",
  "duration": 18,
  "questionsAsked": 6,
  "scores": {
    "overall": 87,
    "technicalAccuracy": 90,
    "communicationQuality": 82,
    "confidenceLevel": 88
  },
  "transcript": {
    "s3Url": "s3://skillproof-interviews/interview-session-uuid/transcript.json",
    "wordCount": 2145,
    "speakingPace": 135
  },
  "audioRecording": {
    "s3Url": "s3://skillproof-interviews/interview-session-uuid/full_audio.mp3",
    "duration": 1080,
    "retentionDays": 30
  },
  "performanceAnalysis": {
    "strengths": [
      "Excellent explanation of GraphQL schema design decisions",
      "Clear articulation of idempotency implementation",
      "Good understanding of error handling patterns"
    ],
    "areasForImprovement": [
      "Could elaborate more on scaling strategies",
      "Reduce filler words (counted 23 'um', 15 'like')",
      "Speak slightly slower for better clarity (current: 165 wpm, target: 120-150 wpm)"
    ],
    "fillerWordCount": {
      "um": 23,
      "like": 15,
      "basically": 8,
      "total": 46
    },
    "sentimentAnalysis": {
      "overall": "positive",
      "confidence": 0.85,
      "keyPhrases": ["payment processing", "error handling", "database optimization"]
    }
  },
  "recommendations": [
    "Practice 2-3 more sessions to reduce filler words",
    "Review scaling strategies for GraphQL APIs",
    "Focus on speaking pace (slow down slightly)"
  ],
  "status": "interview_ready",
  "nextSteps": [
    "You're ready to apply for jobs!",
    "Job matching engine will notify you of opportunities"
  ]
}
```


### Agent 6: Proactive Job Matcher

#### Technology Stack

- **Runtime**: AWS Lambda (Python 3.12, ARM64 Graviton2)
- **Memory**: 512 MB (lightweight job matching logic)
- **Timeout**: 10 minutes (600 seconds for batch processing)
- **Concurrency**: 1 (scheduled job, no concurrent executions)
- **Trigger**: EventBridge scheduled rule (daily at 6 AM UTC)
- **IAM Role**: Read DynamoDB, Invoke Bedrock, Call external APIs, Send SNS notifications

#### Scheduled Trigger

```json
{
  "schedule": "cron(0 6 * * ? *)",
  "description": "Daily job matching at 6 AM UTC (11:30 AM IST)",
  "enabled": true
}
```

#### Process Flow

1. **Fetch Active Users** (2-5 seconds):
   - Query DynamoDB table `users` with filter: `status = 'active'` AND `interviewReady = true`
   - Fetch: userId, targetCompany, currentSkills, matchPercentage
   - Limit: 1000 users per execution (pagination for scale)

2. **Job API Queries** (30-60 seconds per API):
   
   **LinkedIn Jobs API**:
   - OAuth 2.0 authentication
   - Query: `company:{targetCompany} AND experience:0-2`
   - Limit: 100 jobs per company
   - Rate limit: 100 requests per hour
   
   **Naukri API**:
   - API key authentication
   - Query: `company:{targetCompany} AND experience:0-2`
   - Rate limit: 1 request per second
   - Implement exponential backoff
   
   **AngelList API**:
   - Free tier access
   - Query: `company:{targetCompany} AND role:backend`
   - Limit: 1000 requests per day

3. **Job Description Parsing with Bedrock** (2-3 seconds per job):
   - Invoke AWS Bedrock with prompt:
     ```
     Parse this job description and extract:
     1. Required skills (array of strings)
     2. Experience level (0-2 years, 2-5 years, etc.)
     3. Salary range (if mentioned)
     4. Application deadline (if mentioned)
     5. Key responsibilities
     
     Job Description: {jobDescription}
     
     Output as JSON.
     ```
   - Parse Bedrock response into structured format

4. **Match Percentage Calculation** (1-2 seconds per user-job pair):
   - Formula: `(Matched Skills / Required Skills) × 100`
   - Matched Skills: Intersection of user's currentSkills and job's requiredSkills
   - Example:
     - User skills: ["GraphQL", "Node.js", "Redis", "Docker"]
     - Job requires: ["GraphQL", "Node.js", "PostgreSQL", "Kubernetes", "Redis"]
     - Matched: 3 out of 5 = 60% match

5. **Match Comparison & Filtering** (1 second per user):
   - Fetch user's previous match percentage from DynamoDB
   - If new match > previous match: User improved, trigger notification
   - If new match >= 70%: High-quality match, prioritize notification
   - If new match < 50%: Low match, skip notification

6. **Prioritization & Ranking** (2-3 seconds):
   - Sort matches by weighted score:
     - Match Percentage: 40% weight
     - Application Deadline Urgency: 30% weight (closer deadline = higher priority)
     - Company Prestige Score: 20% weight (based on Glassdoor rating, funding)
     - Salary Fit: 10% weight (matches user's expected salary)
   - Top 10 matches per user

7. **Notification Dispatch** (5-10 seconds):
   - Send SNS notification with:
     - Email: Job details, match %, application link
     - In-app notification: Push to user dashboard
     - Push notification: If mobile app installed
   - Store notification in DynamoDB table `notifications`

8. **Application Tracking Setup** (1-2 seconds):
   - Store job matches in DynamoDB table `job_matches`
   - Initialize tracking: status = 'matched', appliedAt = null
   - User can click "Apply" to update status


#### Output Schema

```json
{
  "executionId": "job-matcher-2026-02-15",
  "executedAt": "2026-02-15T06:00:00Z",
  "usersProcessed": 847,
  "jobsScraped": 1243,
  "matchesFound": 3421,
  "notificationsSent": 1205,
  "topMatches": [
    {
      "userId": "550e8400-e29b-41d4-a716-446655440000",
      "jobId": "job-uuid-1",
      "jobTitle": "Backend Engineer",
      "company": "Razorpay",
      "matchPercentage": 87,
      "previousMatch": 60,
      "improvement": 27,
      "requiredSkills": ["GraphQL", "Node.js", "Redis", "PostgreSQL", "Kubernetes"],
      "matchedSkills": ["GraphQL", "Node.js", "Redis", "Docker"],
      "missingSkills": ["PostgreSQL", "Kubernetes"],
      "salaryRange": "₹8-10 LPA",
      "experienceRequired": "0-2 years",
      "applicationDeadline": "2026-03-01",
      "jobUrl": "https://razorpay.com/careers/backend-engineer-123",
      "priorityScore": 92,
      "notificationSent": true
    }
  ],
  "apiUsage": {
    "linkedin": {
      "requestsMade": 45,
      "jobsFetched": 523,
      "rateLimitRemaining": 55
    },
    "naukri": {
      "requestsMade": 120,
      "jobsFetched": 487,
      "rateLimitHit": false
    },
    "angellist": {
      "requestsMade": 38,
      "jobsFetched": 233,
      "rateLimitRemaining": 962
    }
  },
  "errors": [
    {
      "api": "naukri",
      "error": "Rate limit exceeded",
      "timestamp": "2026-02-15T06:15:00Z",
      "action": "Exponential backoff applied, retried successfully"
    }
  ]
}
```


## Data Models

### DynamoDB Table: users

**Partition Key**: `userId` (String, UUID)  
**Sort Key**: None (single-item table)  
**Billing Mode**: On-Demand

**Attributes**:
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "email": "rohan.kumar@example.com",
  "createdAt": "2026-02-01T10:00:00Z",
  "lastLoginAt": "2026-02-15T08:30:00Z",
  "status": "active",
  "interviewReady": false,
  "profile": {
    "fullName": "Rohan Kumar",
    "phone": "+919876543210",
    "location": {
      "city": "Lucknow",
      "state": "Uttar Pradesh",
      "country": "India"
    },
    "education": {
      "degree": "B.Tech",
      "branch": "Computer Science",
      "college": "ABC Institute of Technology",
      "graduationYear": 2025,
      "cgpa": 7.2
    }
  },
  "resumeUrl": "s3://skillproof-resumes/550e8400.../resume_v3.pdf",
  "resumeVersion": 3,
  "currentSkills": ["React", "Node.js", "MongoDB", "REST APIs", "GraphQL", "Redis"],
  "targetCompany": "Razorpay",
  "matchPercentage": 87,
  "availableTime": {
    "totalMonths": 3,
    "hoursPerDay": 3,
    "totalHours": 270
  },
  "subscriptionTier": "premium",
  "subscriptionExpiresAt": "2027-02-01T10:00:00Z",
  "preferences": {
    "language": "en",
    "notificationsEnabled": true,
    "emailAlerts": true,
    "pushNotifications": false
  },
  "completedProjects": 2,
  "approvedProjects": 2,
  "interviewSessionsCompleted": 3
}
```

**Global Secondary Indexes**:

1. **GSI1: email-index**
   - Partition Key: `email`
   - Use Case: Login lookup by email
   - Projection: ALL

2. **GSI2: targetCompany-index**
   - Partition Key: `targetCompany`
   - Sort Key: `matchPercentage` (Number)
   - Use Case: Job matcher queries (find all users targeting specific company, sorted by match %)
   - Projection: KEYS_ONLY

3. **GSI3: status-interviewReady-index**
   - Partition Key: `status`
   - Sort Key: `interviewReady`
   - Use Case: Job matcher queries (find all active, interview-ready users)
   - Projection: ALL


### DynamoDB Table: company_intelligence_cache

**Partition Key**: `companyName` (String)  
**Sort Key**: None  
**Billing Mode**: On-Demand  
**TTL Attribute**: `expiresAt` (7 days from creation)

**Attributes**:
```json
{
  "companyName": "Razorpay",
  "dataCollectedAt": "2026-02-15T10:35:00Z",
  "expiresAt": 1739721300,
  "dataSourcesUsed": ["LinkedIn", "Naukri", "AngelList", "TechBlog", "GitHub", "Glassdoor"],
  "techStack": {
    "backend": ["GraphQL", "Node.js", "Redis", "PostgreSQL", "Kafka"],
    "frontend": ["React", "TypeScript", "Redux"],
    "infrastructure": ["AWS", "Docker", "Kubernetes", "Terraform"],
    "tools": ["Git", "Jenkins", "Datadog", "Sentry"]
  },
  "skillFrequency": {
    "GraphQL": 0.73,
    "Redis": 0.68,
    "Docker": 0.45,
    "Kubernetes": 0.38,
    "TypeScript": 0.82,
    "PostgreSQL": 0.61
  },
  "jobData": {
    "totalJobsAnalyzed": 47,
    "backendRoles": 34,
    "frontendRoles": 13,
    "avgSalaryRange": "₹8-10 LPA",
    "experienceRequired": "0-2 years"
  },
  "interviewPatterns": {
    "commonQuestions": [
      "GraphQL schema design and optimization",
      "Microservices architecture patterns",
      "Payment system idempotency",
      "Redis caching strategies"
    ],
    "difficulty": "medium",
    "processStages": ["Phone screen", "Technical round 1", "Technical round 2", "Hiring manager"]
  },
  "companySpecificPatterns": [
    "Idempotency keys for payment APIs",
    "Event-driven architecture with Kafka",
    "GraphQL federation for microservices"
  ]
}
```

### DynamoDB Table: learning_roadmaps

**Partition Key**: `userId` (String, UUID)  
**Sort Key**: `roadmapId` (String, UUID)  
**Billing Mode**: On-Demand

**Attributes**:
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "roadmapId": "roadmap-uuid",
  "targetCompany": "Razorpay",
  "createdAt": "2026-02-15T10:40:00Z",
  "status": "in_progress",
  "currentWeek": 3,
  "completedWeeks": 2,
  "totalDuration": {
    "months": 3,
    "weeks": 12,
    "totalHours": 270
  },
  "skillsToLearn": [
    {
      "skill": "GraphQL",
      "priority": "critical",
      "allocatedHours": 80,
      "weeks": [1, 2, 3, 4],
      "status": "in_progress",
      "completedHours": 45
    }
  ],
  "weeklyPlan": [
    {
      "weekNumber": 1,
      "skill": "GraphQL",
      "status": "completed",
      "completedAt": "2026-02-08T18:00:00Z",
      "objectives": ["Understand GraphQL fundamentals"],
      "learningResources": [
        {"type": "documentation", "url": "https://graphql.org/learn/", "estimatedHours": 4, "completed": true}
      ],
      "projectTasks": ["Build simple GraphQL API"],
      "deliverables": ["Working GraphQL API with 5+ queries"],
      "estimatedHours": 21,
      "actualHours": 23
    }
  ],
  "estimatedOutcome": {
    "currentMatch": 60,
    "targetMatch": 87,
    "improvement": 27,
    "timeToJobReady": "12 weeks"
  }
}
```


### DynamoDB Table: projects

**Partition Key**: `userId` (String, UUID)  
**Sort Key**: `projectId` (String, UUID)  
**Billing Mode**: On-Demand

**Attributes**:
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "projectId": "project-uuid",
  "projectName": "Razorpay-Inspired Payment API",
  "description": "GraphQL API for payment processing with idempotency keys",
  "githubRepoUrl": "https://github.com/rohan-kumar/razorpay-graphql-api",
  "createdAt": "2026-02-10T10:00:00Z",
  "lastUpdatedAt": "2026-02-15T11:00:00Z",
  "status": "approved",
  "techStack": ["Node.js", "GraphQL", "Apollo Server", "PostgreSQL", "Redis"],
  "linesOfCode": 1247,
  "reviewScore": 88,
  "reviewIterations": 1,
  "latestReviewId": "review-uuid",
  "approvedAt": "2026-02-15T11:00:00Z",
  "addedToResume": true,
  "targetCompany": "Razorpay",
  "skillsDemonstrated": ["GraphQL", "Redis", "Idempotency patterns", "Error handling"]
}
```

### DynamoDB Table: code_reviews

**Partition Key**: `projectId` (String, UUID)  
**Sort Key**: `reviewId` (String, UUID)  
**Billing Mode**: On-Demand

**Attributes**:
```json
{
  "reviewId": "review-uuid",
  "projectId": "project-uuid",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "iterationNumber": 1,
  "reviewedAt": "2026-02-15T11:00:00Z",
  "commitSha": "a1b2c3d4e5f6",
  "scores": {
    "overall": 88,
    "security": 95,
    "performance": 85,
    "codeQuality": 82,
    "companyPatterns": 90
  },
  "strengths": [
    {
      "category": "Code Organization",
      "score": 9,
      "description": "Well-structured with clear separation of concerns"
    }
  ],
  "criticalIssues": [
    {
      "severity": "medium",
      "category": "performance",
      "file": "src/resolvers/payment.js",
      "line": 45,
      "issue": "N+1 query problem",
      "recommendation": "Use DataLoader"
    }
  ],
  "companySpecificImprovements": [
    {
      "pattern": "Event-driven architecture",
      "recommendation": "Emit events to Kafka/SQS after payment creation"
    }
  ],
  "reportUrl": "s3://skillproof-reviews/550e8400.../report_v1.html",
  "codeGuruFindings": 12,
  "bedrockTokensUsed": 15420
}
```

**Global Secondary Index**:
- **GSI1: userId-reviewedAt-index**
  - Partition Key: `userId`
  - Sort Key: `reviewedAt`
  - Use Case: Fetch user's review history sorted by date
  - Projection: ALL


### DynamoDB Table: interview_sessions

**Partition Key**: `userId` (String, UUID)  
**Sort Key**: `sessionId` (String, UUID)  
**Billing Mode**: On-Demand

**Attributes**:
```json
{
  "sessionId": "interview-session-uuid",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "projectId": "project-uuid",
  "startedAt": "2026-02-15T11:10:00Z",
  "completedAt": "2026-02-15T11:30:00Z",
  "duration": 18,
  "interviewType": "technical",
  "targetCompany": "Razorpay",
  "questionsAsked": 6,
  "scores": {
    "overall": 87,
    "technicalAccuracy": 90,
    "communicationQuality": 82,
    "confidenceLevel": 88
  },
  "transcriptUrl": "s3://skillproof-interviews/interview-session-uuid/transcript.json",
  "audioUrl": "s3://skillproof-interviews/interview-session-uuid/full_audio.mp3",
  "wordCount": 2145,
  "speakingPace": 135,
  "fillerWordCount": {
    "um": 23,
    "like": 15,
    "basically": 8,
    "total": 46
  },
  "sentimentAnalysis": {
    "overall": "positive",
    "confidence": 0.85
  },
  "status": "completed",
  "feedbackReportUrl": "s3://skillproof-interviews/interview-session-uuid/feedback.pdf"
}
```

### DynamoDB Table: job_matches

**Partition Key**: `userId` (String, UUID)  
**Sort Key**: `jobId` (String, UUID)  
**Billing Mode**: On-Demand

**Attributes**:
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "jobId": "job-uuid-1",
  "matchedAt": "2026-02-15T06:00:00Z",
  "jobTitle": "Backend Engineer",
  "company": "Razorpay",
  "matchPercentage": 87,
  "previousMatch": 60,
  "improvement": 27,
  "requiredSkills": ["GraphQL", "Node.js", "Redis", "PostgreSQL", "Kubernetes"],
  "matchedSkills": ["GraphQL", "Node.js", "Redis", "Docker"],
  "missingSkills": ["PostgreSQL", "Kubernetes"],
  "salaryRange": "₹8-10 LPA",
  "experienceRequired": "0-2 years",
  "applicationDeadline": "2026-03-01",
  "jobUrl": "https://razorpay.com/careers/backend-engineer-123",
  "jobDescription": "Full job description text...",
  "priorityScore": 92,
  "status": "matched",
  "appliedAt": null,
  "applicationStatus": null,
  "notificationSent": true,
  "notificationSentAt": "2026-02-15T06:05:00Z"
}
```

**Global Secondary Index**:
- **GSI1: userId-matchPercentage-index**
  - Partition Key: `userId`
  - Sort Key: `matchPercentage` (Number, descending)
  - Use Case: Fetch user's top job matches
  - Projection: ALL


### DynamoDB Table: websocket_connections

**Partition Key**: `connectionId` (String)  
**Sort Key**: None  
**Billing Mode**: On-Demand  
**TTL Attribute**: `expiresAt` (15 minutes from connection)

**Attributes**:
```json
{
  "connectionId": "abc123xyz",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "connectedAt": "2026-02-15T10:00:00Z",
  "expiresAt": 1739721900,
  "lastActivityAt": "2026-02-15T10:12:00Z",
  "sessionContext": {
    "projectId": "project-uuid",
    "targetCompany": "Razorpay",
    "currentFile": "src/schema.graphql"
  }
}
```

**Global Secondary Index**:
- **GSI1: userId-index**
  - Partition Key: `userId`
  - Use Case: Find all active connections for a user
  - Projection: ALL

### ElastiCache Redis Schema

**Instance Type**: cache.t3.medium (2 vCPU, 3.09 GB RAM)  
**Engine**: Redis 7.0  
**Encryption**: In-transit and at-rest enabled

**Key Patterns**:

1. **AI Mentor Hints**:
   - Key: `mentor:hint:{SHA256(code_snippet + context)}`
   - Value: JSON string with hint data
   - TTL: 86400 seconds (24 hours)
   - Example:
     ```
     Key: mentor:hint:a1b2c3d4e5f6...
     Value: {"message": "Use Int for amounts", "severity": "warning", ...}
     TTL: 86400
     ```

2. **Company Intelligence Cache**:
   - Key: `company:{companyName}`
   - Value: JSON string with company data
   - TTL: 86400 seconds (24 hours)
   - Example:
     ```
     Key: company:Razorpay
     Value: {"techStack": {...}, "skillFrequency": {...}, ...}
     TTL: 86400
     ```

3. **User Session Cache**:
   - Key: `session:{userId}`
   - Value: JSON string with session data
   - TTL: 3600 seconds (1 hour)
   - Example:
     ```
     Key: session:550e8400-e29b-41d4-a716-446655440000
     Value: {"currentProject": "project-uuid", "lastActivity": "2026-02-15T10:12:00Z"}
     TTL: 3600
     ```


## API Specifications

### REST API Endpoints (API Gateway)

**Base URL**: `https://api.skillproof.ai/v1`  
**Authentication**: Cognito JWT token in `Authorization` header  
**Rate Limiting**: 1000 requests per 5 minutes per IP (WAF rule)

#### POST /api/v1/analyze-company

**Description**: Trigger company intelligence analysis

**Authentication**: Required (Cognito JWT)

**Request**:
```json
{
  "targetCompany": "Razorpay",
  "forceRefresh": false
}
```

**Response (200 OK)**:
```json
{
  "analysisId": "analysis-uuid",
  "companyName": "Razorpay",
  "status": "completed",
  "dataCollectedAt": "2026-02-15T10:35:00Z",
  "skillGap": {
    "currentMatch": 60,
    "targetMatch": 87,
    "missingSkills": [
      {
        "skill": "GraphQL",
        "importance": "critical",
        "frequency": 0.73,
        "estimatedLearningHours": 80
      },
      {
        "skill": "Redis",
        "importance": "critical",
        "frequency": 0.68,
        "estimatedLearningHours": 60
      }
    ],
    "matchedSkills": ["React", "Node.js"],
    "companySpecificPatterns": [
      "Idempotency keys for payment APIs",
      "Event-driven architecture with Kafka"
    ]
  }
}
```

**Error Responses**:
- `400 Bad Request`: Invalid company name
- `401 Unauthorized`: Missing or invalid JWT token
- `429 Too Many Requests`: Rate limit exceeded
- `500 Internal Server Error`: Analysis failed

#### POST /api/v1/generate-roadmap

**Description**: Generate personalized learning roadmap

**Authentication**: Required (Cognito JWT)

**Request**:
```json
{
  "targetCompany": "Razorpay",
  "availableTime": {
    "totalMonths": 3,
    "hoursPerDay": 3
  }
}
```

**Response (200 OK)**:
```json
{
  "roadmapId": "roadmap-uuid",
  "status": "generated",
  "totalDuration": {
    "months": 3,
    "weeks": 12,
    "totalHours": 270
  },
  "skillsToLearn": [
    {
      "skill": "GraphQL",
      "priority": "critical",
      "allocatedHours": 80,
      "weeks": [1, 2, 3, 4]
    }
  ],
  "estimatedOutcome": {
    "currentMatch": 60,
    "targetMatch": 87,
    "improvement": 27
  },
  "nextSteps": [
    "Start Week 1: GraphQL Fundamentals",
    "Install VS Code extension for real-time mentorship"
  ]
}
```

#### POST /api/v1/submit-project

**Description**: Submit project for code review

**Authentication**: Required (Cognito JWT)

**Request**:
```json
{
  "projectName": "Razorpay-Inspired Payment API",
  "githubRepoUrl": "https://github.com/rohan-kumar/razorpay-graphql-api",
  "description": "GraphQL API for payment processing",
  "techStack": ["Node.js", "GraphQL", "PostgreSQL", "Redis"]
}
```

**Response (202 Accepted)**:
```json
{
  "projectId": "project-uuid",
  "status": "review_queued",
  "estimatedCompletionTime": "10 minutes",
  "message": "Your project has been queued for review. You'll receive an email when the review is complete."
}
```


#### GET /api/v1/projects/{projectId}/review

**Description**: Get code review results

**Authentication**: Required (Cognito JWT)

**Response (200 OK)**:
```json
{
  "reviewId": "review-uuid",
  "projectId": "project-uuid",
  "status": "approved",
  "reviewedAt": "2026-02-15T11:00:00Z",
  "scores": {
    "overall": 88,
    "security": 95,
    "performance": 85,
    "codeQuality": 82,
    "companyPatterns": 90
  },
  "reportUrl": "https://skillproof-reviews.s3.ap-south-1.amazonaws.com/.../report_v1.html",
  "nextSteps": [
    "Resume automatically updated",
    "Ready for interview simulation"
  ]
}
```

#### POST /api/v1/start-interview

**Description**: Start mock interview session

**Authentication**: Required (Cognito JWT)

**Request**:
```json
{
  "projectId": "project-uuid",
  "interviewType": "technical",
  "duration": 20
}
```

**Response (200 OK)**:
```json
{
  "sessionId": "interview-session-uuid",
  "status": "started",
  "firstQuestion": {
    "text": "Can you explain the architecture of your payment API?",
    "audioUrl": "https://skillproof-interviews.s3.ap-south-1.amazonaws.com/.../q1.mp3"
  },
  "websocketUrl": "wss://api.skillproof.ai/v1/interview?sessionId=interview-session-uuid"
}
```

#### GET /api/v1/job-matches

**Description**: Get personalized job matches

**Authentication**: Required (Cognito JWT)

**Query Parameters**:
- `limit`: Number of matches to return (default: 10, max: 50)
- `minMatch`: Minimum match percentage (default: 50)

**Response (200 OK)**:
```json
{
  "matches": [
    {
      "jobId": "job-uuid-1",
      "jobTitle": "Backend Engineer",
      "company": "Razorpay",
      "matchPercentage": 87,
      "improvement": 27,
      "salaryRange": "₹8-10 LPA",
      "applicationDeadline": "2026-03-01",
      "jobUrl": "https://razorpay.com/careers/backend-engineer-123",
      "matchedSkills": ["GraphQL", "Node.js", "Redis"],
      "missingSkills": ["PostgreSQL", "Kubernetes"]
    }
  ],
  "totalMatches": 15,
  "lastUpdated": "2026-02-15T06:00:00Z"
}
```

#### GET /api/v1/resume/latest

**Description**: Download latest resume

**Authentication**: Required (Cognito JWT)

**Response (200 OK)**:
```json
{
  "resumeId": "resume-uuid",
  "version": 3,
  "generatedAt": "2026-02-15T11:05:00Z",
  "downloadUrl": "https://skillproof-resumes.s3.ap-south-1.amazonaws.com/.../resume_v3.pdf?X-Amz-Expires=86400&...",
  "expiresAt": "2026-02-16T11:05:00Z"
}
```


### WebSocket API

**Connection URL**: `wss://api.skillproof.ai/v1/mentor`

#### Connection Handshake

**Client → Server**:
```json
{
  "action": "connect",
  "auth": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Server → Client (Success)**:
```json
{
  "action": "connected",
  "connectionId": "abc123xyz",
  "message": "WebSocket connection established",
  "expiresIn": 900
}
```

#### Get Coding Hint

**Client → Server**:
```json
{
  "action": "getHint",
  "data": {
    "sessionId": "session-uuid",
    "code": "type Payment { amount: Float }",
    "cursorLine": 2,
    "cursorColumn": 25,
    "fileName": "schema.graphql",
    "projectContext": {
      "language": "GraphQL",
      "framework": "Apollo Server",
      "targetCompany": "Razorpay"
    }
  }
}
```

**Server → Client (Hint Response)**:
```json
{
  "action": "hint",
  "data": {
    "message": "💡 For financial data, use Int (paise) instead of Float to avoid floating-point precision errors.",
    "severity": "warning",
    "category": "best_practice",
    "references": [
      {
        "title": "Razorpay Amount Handling",
        "url": "https://razorpay.com/docs/payments/amount-handling"
      }
    ],
    "codeExample": "type Payment {\n  amountInPaise: Int!\n  currency: String!\n}",
    "cached": false,
    "responseTime": 3200
  }
}
```

#### Ask Question

**Client → Server**:
```json
{
  "action": "askQuestion",
  "data": {
    "question": "How should I implement idempotency for payment mutations?",
    "context": {
      "currentFile": "src/resolvers/payment.js",
      "targetCompany": "Razorpay"
    }
  }
}
```

**Server → Client (Answer Response)**:
```json
{
  "action": "answer",
  "data": {
    "answer": "Idempotency ensures that duplicate requests don't create multiple payments. Razorpay uses idempotency keys:\n\n1. Client sends unique key in request header\n2. Server checks if key exists in cache/database\n3. If exists, return cached response\n4. If new, process payment and cache response\n\nImplementation:\n- Use Redis to store idempotency keys (24-hour TTL)\n- Key format: `idempotency:{userId}:{key}`\n- Store full response for replay",
    "codeExample": "// Middleware\nconst checkIdempotency = async (key) => {\n  const cached = await redis.get(`idempotency:${key}`);\n  if (cached) return JSON.parse(cached);\n  return null;\n};",
    "references": [
      {
        "title": "Razorpay Idempotency Guide",
        "url": "https://razorpay.com/docs/api/idempotency"
      }
    ],
    "responseTime": 4500
  }
}
```

#### Connection Close

**Server → Client (Idle Timeout)**:
```json
{
  "action": "disconnect",
  "reason": "idle_timeout",
  "message": "Connection closed due to 15 minutes of inactivity"
}
```


## Sequence Diagrams

### Real-Time AI Mentorship Flow

```mermaid
sequenceDiagram
    participant User as User (VS Code)
    participant Ext as VS Code Extension
    participant APIGW as API Gateway (WebSocket)
    participant Lambda as Coding Mentor Lambda
    participant Redis as ElastiCache Redis
    participant Bedrock as AWS Bedrock
    
    User->>Ext: Types code: "amount: Float"
    Ext->>Ext: Debounce (3 seconds)
    Ext->>APIGW: WebSocket message with code context
    APIGW->>Lambda: Invoke with event
    Lambda->>Redis: Check cache (hash of code snippet)
    
    alt Cache Hit (60% of requests)
        Redis-->>Lambda: Return cached hint
        Lambda-->>APIGW: Hint response (500ms)
        APIGW-->>Ext: WebSocket message
        Ext->>User: Display hint in sidebar
    else Cache Miss (40% of requests)
        Redis-->>Lambda: No cached hint
        Lambda->>Bedrock: Invoke with prompt + code context
        Note over Bedrock: Claude 3.5 Sonnet<br/>analyzes code
        Bedrock-->>Lambda: Generated hint (3-5s)
        Lambda->>Redis: Cache hint (24h TTL)
        Lambda-->>APIGW: Hint response
        APIGW-->>Ext: WebSocket message
        Ext->>User: Display hint in sidebar
    end
```

### Code Review Pipeline Flow

```mermaid
sequenceDiagram
    participant User as User (VS Code)
    participant GitHub as GitHub
    participant APIGW as API Gateway
    participant SQS as SQS Queue
    participant Batch as AWS Batch
    participant CodeGuru as AWS CodeGuru
    participant Bedrock as AWS Bedrock
    participant DDB as DynamoDB
    participant S3 as S3
    participant SNS as SNS
    
    User->>GitHub: Push code (git push)
    GitHub->>APIGW: Webhook trigger
    APIGW->>SQS: Queue review job
    SQS->>Batch: Start Batch job (Spot Instance)
    
    Batch->>GitHub: Fetch code files
    GitHub-->>Batch: Return code
    
    Batch->>CodeGuru: Invoke code review
    Note over CodeGuru: Security + Performance<br/>analysis (3-5 min)
    CodeGuru-->>Batch: Findings (security, performance, quality)
    
    Batch->>Bedrock: Analyze with company patterns
    Note over Bedrock: Claude 3.5 Sonnet<br/>company-specific review
    Bedrock-->>Batch: Structured feedback + score
    
    Batch->>Batch: Calculate overall score (0-100)
    
    alt Score >= 85% (Approved)
        Batch->>DDB: Store review (status: approved)
        Batch->>S3: Upload HTML report
        Batch->>SNS: Notify user (approved)
        SNS-->>User: Email: "Project approved! Resume updated."
    else Score < 85% (Needs Improvement)
        Batch->>DDB: Store review (status: needs_improvement)
        Batch->>S3: Upload HTML report
        Batch->>SNS: Notify user (needs improvement)
        SNS-->>User: Email: "Review complete. Score: 72%. Resubmit after fixes."
    end
```


### Voice Interview Simulation Flow

```mermaid
sequenceDiagram
    participant User as User (Web App)
    participant Frontend as React Frontend
    participant Lambda as Interview Lambda
    participant Bedrock as AWS Bedrock
    participant Polly as Amazon Polly
    participant Transcribe as Amazon Transcribe
    participant Comprehend as Amazon Comprehend
    participant DDB as DynamoDB
    participant S3 as S3
    
    User->>Frontend: Click "Start Mock Interview"
    Frontend->>Lambda: POST /start-interview
    Lambda->>DDB: Fetch project code + review
    Lambda->>Bedrock: Generate interview questions
    Bedrock-->>Lambda: 5-7 questions
    Lambda->>DDB: Create interview session
    Lambda->>Polly: Convert Q1 to speech (Raveena voice)
    Polly-->>Lambda: Audio MP3
    Lambda-->>Frontend: Session ID + Q1 audio URL
    Frontend->>User: Play question audio
    
    loop For each question (5-7 questions)
        User->>Frontend: Speak answer (microphone)
        Frontend->>Lambda: Stream audio via WebSocket
        Lambda->>S3: Store audio
        Lambda->>Transcribe: Real-time speech-to-text
        Transcribe-->>Lambda: Transcript
        Lambda->>Bedrock: Analyze answer quality
        Bedrock-->>Lambda: Accuracy + Clarity scores + Follow-up
        Lambda->>Polly: Convert follow-up to speech
        Polly-->>Lambda: Audio MP3
        Lambda-->>Frontend: Follow-up audio
        Frontend->>User: Play follow-up question
    end
    
    User->>Frontend: Interview complete (time limit)
    Frontend->>Lambda: End interview
    Lambda->>Comprehend: Sentiment analysis on full transcript
    Comprehend-->>Lambda: Sentiment + confidence
    Lambda->>Lambda: Calculate scores (Technical, Communication, Confidence)
    Lambda->>S3: Store transcript + audio (encrypted)
    Lambda->>DDB: Store performance metrics
    
    alt Overall Score >= 85%
        Lambda->>DDB: Update user (interviewReady: true)
        Lambda-->>Frontend: Status: "Interview Ready"
        Frontend->>User: "Congratulations! You're ready to apply for jobs."
    else Overall Score < 85%
        Lambda-->>Frontend: Status: "Practice More"
        Frontend->>User: "Practice 2-3 more sessions. Focus on: [areas]"
    end
```


### Proactive Job Matching Flow

```mermaid
sequenceDiagram
    participant EB as EventBridge
    participant Lambda as Job Matcher Lambda
    participant DDB as DynamoDB
    participant LinkedIn as LinkedIn Jobs API
    participant Naukri as Naukri API
    participant AngelList as AngelList API
    participant Bedrock as AWS Bedrock
    participant SNS as SNS
    participant User as User
    
    EB->>Lambda: Trigger (daily at 6 AM UTC)
    Lambda->>DDB: Fetch active users (status: active, interviewReady: true)
    DDB-->>Lambda: 847 users
    
    loop For each target company
        Lambda->>LinkedIn: Query jobs (OAuth 2.0)
        LinkedIn-->>Lambda: 100 jobs
        Lambda->>Naukri: Query jobs (rate-limited)
        Naukri-->>Lambda: 50 jobs
        Lambda->>AngelList: Query jobs
        AngelList-->>Lambda: 30 jobs
    end
    
    loop For each job
        Lambda->>Bedrock: Parse job description
        Bedrock-->>Lambda: Required skills + experience + salary
    end
    
    loop For each user
        Lambda->>Lambda: Calculate match % for each job
        Lambda->>DDB: Fetch user's previous match %
        
        alt Match improved (new > previous)
            Lambda->>DDB: Store job match
            Lambda->>SNS: Send notification
            SNS-->>User: Email: "New job match! 87% (↑27%)"
            SNS-->>User: In-app notification
        else Match not improved
            Lambda->>Lambda: Skip notification
        end
    end
    
    Lambda->>DDB: Update job match statistics
    Lambda-->>EB: Execution complete (1205 notifications sent)
```


## Security Architecture

### Authentication Flow

```mermaid
sequenceDiagram
    participant User as User
    participant Frontend as React Frontend
    participant Cognito as AWS Cognito
    participant APIGW as API Gateway
    participant Authorizer as Lambda Authorizer
    participant Lambda as Backend Lambda
    
    User->>Frontend: Enter email + password
    Frontend->>Cognito: InitiateAuth
    Cognito->>Cognito: Validate credentials
    
    alt Valid Credentials
        Cognito-->>Frontend: JWT Access Token (15 min) + Refresh Token (7 days)
        Frontend->>Frontend: Store tokens (secure storage)
        Frontend->>APIGW: API request with JWT in Authorization header
        APIGW->>Authorizer: Validate JWT
        Authorizer->>Authorizer: Verify signature + expiration
        
        alt Valid JWT
            Authorizer-->>APIGW: Allow (IAM policy)
            APIGW->>Lambda: Forward request with userId
            Lambda-->>APIGW: Response
            APIGW-->>Frontend: Response
        else Invalid/Expired JWT
            Authorizer-->>APIGW: Deny
            APIGW-->>Frontend: 401 Unauthorized
            Frontend->>Cognito: Refresh token
            Cognito-->>Frontend: New JWT
        end
    else Invalid Credentials
        Cognito-->>Frontend: Error: Invalid credentials
        Frontend->>User: Display error
    end
```

### Authorization Model

**IAM Roles & Policies**:

1. **Lambda Execution Role (Company Intelligence Agent)**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:*:table/company_intelligence_cache"
    },
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": "arn:aws:bedrock:ap-south-1::foundation-model/anthropic.claude-3-5-sonnet-*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:*:secret:linkedin-api-key-*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:ap-south-1:*:log-group:/aws/lambda/company-intelligence-*"
    }
  ]
}
```

2. **Lambda Execution Role (Code Review Agent)**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "codeguru-reviewer:CreateCodeReview",
        "codeguru-reviewer:DescribeCodeReview",
        "codeguru-reviewer:ListRecommendations"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::skillproof-reviews/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:Encrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "arn:aws:kms:ap-south-1:*:key/*",
      "Condition": {
        "StringEquals": {
          "kms:ViaService": "s3.ap-south-1.amazonaws.com"
        }
      }
    }
  ]
}
```

### Encryption Strategy

**Data in Transit**:
- All API endpoints enforce TLS 1.3 (minimum TLS 1.2)
- API Gateway custom domain with ACM certificate
- WebSocket connections encrypted with TLS
- No plain HTTP allowed (redirect to HTTPS)

**Data at Rest**:

1. **DynamoDB**:
   - Encryption at rest using AWS KMS customer-managed key (CMK)
   - Key rotation enabled (automatic annual rotation)
   - Separate CMK per environment (dev, staging, prod)

2. **S3 Buckets**:
   - Server-side encryption with KMS (SSE-KMS)
   - Bucket-level encryption enforced
   - Deny unencrypted uploads (bucket policy)
   - Example bucket policy:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::skillproof-resumes/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

3. **ElastiCache Redis**:
   - Encryption in transit enabled (TLS)
   - Encryption at rest enabled (AWS-managed key)
   - Auth token required for connections

### Network Security

**VPC Configuration** (if Lambda requires VPC):
- Private subnets for Lambda functions
- NAT Gateway for external API calls
- Security groups with least-privilege rules
- No direct internet access for Lambda

**WAF Rules** (API Gateway):
1. **Rate Limiting**: 1000 requests per 5 minutes per IP
2. **SQL Injection Prevention**: Block common SQL injection patterns
3. **XSS Protection**: Block common XSS patterns
4. **Geo-Blocking**: Optional (block requests from specific countries)
5. **IP Whitelist**: Optional (allow only specific IPs for admin endpoints)


### Secrets Management

**AWS Secrets Manager**:
- Store all API keys, database credentials, third-party tokens
- Automatic rotation enabled (where supported)
- Access via IAM roles (no hardcoded secrets)

**Secrets Stored**:
1. `linkedin-api-key`: LinkedIn Jobs API OAuth credentials
2. `naukri-api-key`: Naukri API key
3. `angellist-api-key`: AngelList API key
4. `github-webhook-secret`: GitHub webhook signature verification
5. `jwt-secret`: JWT signing secret (Cognito manages this)

**Access Pattern**:
```python
import boto3
import json

def get_secret(secret_name):
    client = boto3.client('secretsmanager', region_name='ap-south-1')
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

# Usage in Lambda
linkedin_creds = get_secret('linkedin-api-key')
access_token = linkedin_creds['access_token']
```

### Compliance & Monitoring

**AWS GuardDuty**:
- Threat detection for AWS accounts
- Monitor for: Compromised credentials, Unusual API calls, Malicious IP addresses
- Alerts sent to SNS → PagerDuty

**AWS Config**:
- Compliance monitoring for AWS resources
- Rules:
  - S3 buckets must have encryption enabled
  - DynamoDB tables must have point-in-time recovery
  - Lambda functions must have IAM roles (no wildcard permissions)
  - API Gateway must have logging enabled

**CloudWatch Logs**:
- All Lambda functions log to CloudWatch
- Log retention: 2 years (compliance requirement)
- Structured logging (JSON format) with correlation IDs
- Example log entry:
```json
{
  "timestamp": "2026-02-15T10:35:00Z",
  "level": "INFO",
  "correlationId": "abc123xyz",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "action": "company_intelligence_analysis",
  "company": "Razorpay",
  "duration": 45000,
  "status": "success"
}
```

**Audit Trails**:
- All user actions logged in DynamoDB table `audit_logs`
- Partition key: `userId`, Sort key: `timestamp`
- Retention: 2 years
- Logged actions: Login, Data access, Data modification, Data deletion


## Cost Breakdown

### Monthly Cost Estimate (1,000 Active Users)

#### Compute Services

**AWS Lambda**:
- **Company Intelligence Agent** (2GB, ARM64, 5 min avg):
  - Invocations: 1,000 users × 1 analysis = 1,000 invocations
  - Duration: 1,000 × 300 seconds = 300,000 seconds
  - GB-seconds: 300,000 × 2 GB = 600,000 GB-seconds
  - Cost: 600,000 × $0.0000133333 = $8.00

- **Roadmap Generator** (1GB, ARM64, 2 min avg):
  - Invocations: 1,000 × 1 = 1,000
  - GB-seconds: 1,000 × 120 × 1 = 120,000
  - Cost: 120,000 × $0.0000133333 = $1.60

- **Coding Mentor** (2GB, ARM64, 5 sec avg):
  - Invocations: 1,000 users × 100 hints/month = 100,000
  - Cache hit rate: 60% → 40,000 Bedrock calls
  - GB-seconds: 40,000 × 5 × 2 = 400,000
  - Cost: 400,000 × $0.0000133333 = $5.33
  - Provisioned Concurrency (10 instances): 10 × $0.0000041667 × 730 hours × 2 GB = $60.83

- **Interview Simulator** (2GB, ARM64, 20 min avg):
  - Invocations: 1,000 × 3 sessions = 3,000
  - GB-seconds: 3,000 × 1200 × 2 = 7,200,000
  - Cost: 7,200,000 × $0.0000133333 = $96.00

- **Job Matcher** (512MB, ARM64, 10 min daily):
  - Invocations: 30 per month
  - GB-seconds: 30 × 600 × 0.5 = 9,000
  - Cost: 9,000 × $0.0000133333 = $0.12

**Total Lambda**: $171.88/month

**AWS Batch** (Code Review):
- Instance: c5.xlarge Spot (4 vCPU, 8 GB RAM)
- Spot price: ~$0.051/hour (70% savings vs On-Demand $0.17/hour)
- Reviews: 1,000 users × 2 projects = 2,000 reviews
- Duration: 2,000 × 10 minutes = 20,000 minutes = 333 hours
- Cost: 333 × $0.051 = $16.98

**Total Compute**: $188.86/month

#### AI/ML Services

**AWS Bedrock** (Claude 3.5 Sonnet):
- **Input Tokens**:
  - Company Intelligence: 1,000 × 5,000 tokens = 5M tokens
  - Roadmap: 1,000 × 3,000 tokens = 3M tokens
  - Coding Mentor: 40,000 × 500 tokens = 20M tokens
  - Code Review: 2,000 × 10,000 tokens = 20M tokens
  - Interview: 3,000 × 2,000 tokens = 6M tokens
  - Job Matcher: 30 × 10,000 tokens = 0.3M tokens
  - **Total Input**: 54.3M tokens × $0.003/1K = $162.90

- **Output Tokens**:
  - Company Intelligence: 1,000 × 2,000 tokens = 2M tokens
  - Roadmap: 1,000 × 3,000 tokens = 3M tokens
  - Coding Mentor: 40,000 × 200 tokens = 8M tokens
  - Code Review: 2,000 × 5,000 tokens = 10M tokens
  - Interview: 3,000 × 1,000 tokens = 3M tokens
  - Job Matcher: 30 × 5,000 tokens = 0.15M tokens
  - **Total Output**: 26.15M tokens × $0.015/1K = $392.25

**Total Bedrock**: $555.15/month

**AWS CodeGuru Reviewer**:
- Reviews: 2,000 per month
- Cost: 2,000 × $0.75 = $1,500.00

**Amazon Polly** (Neural TTS):
- Characters: 3,000 sessions × 5,000 characters = 15M characters
- Cost: 15M × $0.000016 = $240.00

**Amazon Transcribe** (Real-time):
- Minutes: 3,000 sessions × 20 minutes = 60,000 minutes
- Cost: 60,000 × $0.024 = $1,440.00

**Amazon Comprehend**:
- Units: 3,000 sessions × 2,000 characters = 6M characters = 600 units (10K chars/unit)
- Cost: 600 × $0.0001 = $0.06

**Total AI/ML**: $3,735.21/month

#### Data Storage

**DynamoDB** (On-Demand):
- Write Request Units: 10,000 per month
- Read Request Units: 50,000 per month
- Storage: 5 GB
- Cost: (10,000 × $1.25/million) + (50,000 × $0.25/million) + (5 × $0.25) = $0.0125 + $0.0125 + $1.25 = $1.28

**S3** (Intelligent-Tiering):
- Storage: 100 GB (resumes, code, recordings)
- Frequent Access: 50 GB × $0.023 = $1.15
- Infrequent Access: 30 GB × $0.0125 = $0.38
- Archive: 20 GB × $0.004 = $0.08
- Requests: 10,000 PUT + 50,000 GET = $0.05 + $0.04 = $0.09
- **Total S3**: $1.70

**ElastiCache Redis** (cache.t3.medium):
- Instance: cache.t3.medium (2 vCPU, 3.09 GB RAM)
- Cost: $0.068/hour × 730 hours = $49.64

**Total Data Storage**: $52.62/month

#### Networking & Integration

**API Gateway** (REST):
- Requests: 1,000 users × 100 requests = 100,000
- Cost: 100,000 × $0.0000035 = $0.35

**API Gateway** (WebSocket):
- Connections: 1,000 users × 10 sessions = 10,000
- Messages: 10,000 × 100 messages = 1M messages
- Connection cost: 10,000 × $0.00001 = $0.10
- Message cost: 1M × $0.0000012 = $1.20
- **Total WebSocket**: $1.30

**EventBridge**:
- Events: 30 per month (daily job matcher)
- Cost: 30 × $0.000001 = $0.00003

**SNS**:
- Notifications: 1,000 users × 5 notifications = 5,000
- Email: 5,000 × $0.00002 = $0.10
- HTTP: 5,000 × $0.00000006 = $0.0003
- **Total SNS**: $0.10

**Total Networking**: $1.75/month

#### External APIs

**LinkedIn Jobs API**: $99.00/month (paid tier)  
**Naukri API**: $0.00 (free tier with rate limits)  
**AngelList API**: $0.00 (free tier)  
**GitHub API**: $0.00 (free tier, 5000 req/hr)

**Total External APIs**: $99.00/month

### Grand Total

| Category | Monthly Cost |
|----------|--------------|
| Compute | $188.86 |
| AI/ML Services | $3,735.21 |
| Data Storage | $52.62 |
| Networking | $1.75 |
| External APIs | $99.00 |
| **TOTAL** | **$4,077.44** |

**Cost Per Active User**: $4,077.44 / 1,000 = **$4.08/user/month**

### Cost Optimization Strategies

1. **Increase Cache Hit Rate** (60% → 75%):
   - Reduce Bedrock calls by 15%
   - Savings: $555.15 × 0.15 = $83.27/month

2. **Optimize CodeGuru Usage**:
   - Use CodeGuru only for final review (not iterations)
   - Reduce reviews by 50%: $1,500 → $750
   - Savings: $750/month

3. **S3 Lifecycle Policies**:
   - Move old recordings to Glacier after 90 days
   - Savings: ~$0.50/month (minimal impact)

4. **Lambda Memory Optimization**:
   - Right-size Lambda functions based on actual usage
   - Potential savings: 10-20% of Lambda costs = $17-34/month

**Optimized Cost Per User**: ~$3.00/user/month (with optimizations)


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Company Intelligence Cache Consistency

*For any* company name, if company intelligence data is cached in DynamoDB with a 7-day TTL, then querying the same company within 7 days should return the cached data without re-scraping, and the cached data should match the original scraped data.

**Validates: Requirements 1.7**

### Property 2: Match Percentage Monotonicity

*For any* user, when a new project is approved (score >=85%) and added to their skills, the match percentage with their target company should either increase or remain the same, never decrease.

**Validates: Requirements 1.5**

### Property 3: Roadmap Time Allocation Completeness

*For any* user-provided timeline (months and hours per day), the sum of allocated hours across all skills in the generated roadmap should equal the total available hours (months × 30 × hours/day), with no overallocation or underutilization beyond 5% tolerance.

**Validates: Requirements 2.2, 2.4**

### Property 4: WebSocket Connection Idempotency

*For any* user, establishing multiple WebSocket connections should result in only one active connection per user, with previous connections automatically closed to prevent resource leaks.

**Validates: Requirements 3.1, 3.12**

### Property 5: Coding Hint Cache Effectiveness

*For any* code snippet and project context, if the same code snippet is requested multiple times, the cache hit rate should be at least 60% after the first request, reducing Bedrock API calls and response time to <500ms for cached hints.

**Validates: Requirements 3.7, 3.11**

### Property 6: Code Review Score Determinism

*For any* project code, submitting the same code (same commit SHA) for review multiple times should produce scores within ±5% variance, ensuring consistency in the review process.

**Validates: Requirements 4.9**

### Property 7: Quality Gate Enforcement

*For any* project submission, if the overall code review score is <85%, the project should be marked as "Needs Improvement" and should NOT trigger resume update or be added to the user's portfolio.

**Validates: Requirements 4.10, 4.11**

### Property 8: Interview Question Relevance

*For any* interview session, all generated questions should reference specific aspects of the user's project code (file names, functions, architecture decisions), ensuring questions are project-specific and not generic.

**Validates: Requirements 5.2**

### Property 9: Speech Transcription Round-Trip Accuracy

*For any* user's spoken answer during interview simulation, the transcription accuracy (measured by word error rate) should be <15% for Indian English accents, ensuring reliable answer analysis.

**Validates: Requirements 5.7**

### Property 10: Interview Readiness Threshold

*For any* user, the "Interview Ready" status should only be set to true when the overall interview simulation score is >=85%, ensuring users are adequately prepared before job applications.

**Validates: Requirements 5.16**

### Property 11: Job Match Percentage Accuracy

*For any* user and job posting, the match percentage should be calculated as (number of matched skills / number of required skills) × 100, and should always be between 0 and 100 inclusive.

**Validates: Requirements 6.5**

### Property 12: Job Match Notification Trigger

*For any* user, a job match notification should only be sent when the new match percentage is greater than the previously stored match percentage, preventing duplicate notifications for unchanged matches.

**Validates: Requirements 6.7**

### Property 13: Resume Version Monotonicity

*For any* user, when a new project is approved and the resume is updated, the resume version number should increment by exactly 1, and the new resume should include all previously approved projects plus the new one.

**Validates: Requirements 7.1, 7.7**

### Property 14: Resume Generation Idempotency

*For any* user profile and set of approved projects, generating the resume multiple times with the same input data should produce identical content (excluding timestamps), ensuring consistency.

**Validates: Requirements 7.5**

### Property 15: Data Encryption Completeness

*For any* data stored in S3 or DynamoDB, the data should be encrypted at rest using AWS KMS, and any attempt to store unencrypted data should be rejected by bucket policies or table settings.

**Validates: Requirements 8.2, 8.3, 8.9**

### Property 16: JWT Token Expiration Enforcement

*For any* API request, if the JWT token has expired (>15 minutes since issuance), the request should be rejected with 401 Unauthorized, and the user should be required to refresh the token.

**Validates: Requirements 8.5, 8.7**

### Property 17: Data Deletion Completeness

*For any* user requesting data deletion, all user data should be removed from DynamoDB (all tables with userId), S3 (all objects with userId prefix), and ElastiCache (all keys with userId) within 24 hours, with confirmation sent via email.

**Validates: Requirements 8.10**

### Property 18: API Response Time SLA

*For any* API endpoint, the 95th percentile response time should be ≤5 seconds, ensuring acceptable user experience even under load.

**Validates: Requirements 9.1**

### Property 19: Lambda Auto-Scaling Correctness

*For any* sudden increase in concurrent users (e.g., 100 to 1000), Lambda functions should auto-scale without manual intervention, and no requests should be throttled due to insufficient capacity.

**Validates: Requirements 9.3**

### Property 20: Cache Hit Rate Monitoring

*For any* week of operation, if the ElastiCache hit rate drops below 50%, a CloudWatch alarm should trigger and send an SNS alert to the operations team for investigation.

**Validates: Requirements 9.6**

### Property 21: Cost Per User Target

*For any* month of operation, the total AWS cost divided by the number of active users should be ≤$5/user/month (with optimization target of $3/user/month), ensuring business profitability.

**Validates: Requirements 10.6**

### Property 22: Spot Instance Cost Savings

*For any* code review job executed on AWS Batch, using Spot Instances should result in at least 60% cost savings compared to On-Demand pricing, while maintaining <10% job interruption rate.

**Validates: Requirements 10.2**


## Error Handling

### Error Categories

1. **Transient Errors** (Retry with exponential backoff):
   - External API rate limits (LinkedIn, Naukri, GitHub)
   - AWS service throttling (Bedrock, CodeGuru)
   - Network timeouts
   - Database connection failures

2. **Permanent Errors** (Fail fast, log, alert):
   - Invalid user input (malformed data)
   - Authentication failures (invalid JWT)
   - Authorization failures (insufficient permissions)
   - Resource not found (user, project, company)

3. **Degraded Service Errors** (Fallback to cached/partial data):
   - Bedrock unavailable → Use cached responses or templates
   - CodeGuru unavailable → Skip CodeGuru, use Bedrock only
   - External API unavailable → Use cached company data

### Retry Strategy

**Exponential Backoff Configuration**:
```python
import time
import random

def exponential_backoff_retry(func, max_retries=5, base_delay=1, max_delay=32):
    for attempt in range(max_retries):
        try:
            return func()
        except RetryableError as e:
            if attempt == max_retries - 1:
                raise
            delay = min(base_delay * (2 ** attempt), max_delay)
            jitter = random.uniform(0, delay * 0.1)  # Add 10% jitter
            time.sleep(delay + jitter)
            print(f"Retry attempt {attempt + 1} after {delay + jitter:.2f}s")
```

**Retry Configuration by Service**:
- **LinkedIn API**: Max 5 retries, base delay 2s, max delay 60s
- **Naukri API**: Max 3 retries, base delay 1s, max delay 10s
- **Bedrock**: Max 3 retries, base delay 2s, max delay 16s
- **CodeGuru**: Max 2 retries, base delay 5s, max delay 30s

### Circuit Breaker Pattern

**Implementation for External APIs**:
```python
class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
    
    def call(self, func):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "HALF_OPEN"
            else:
                raise CircuitBreakerOpenError("Circuit breaker is OPEN")
        
        try:
            result = func()
            if self.state == "HALF_OPEN":
                self.state = "CLOSED"
                self.failure_count = 0
            return result
        except Exception as e:
            self.failure_count += 1
            self.last_failure_time = time.time()
            if self.failure_count >= self.failure_threshold:
                self.state = "OPEN"
            raise
```

### Error Response Format

**Standard Error Response**:
```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Company name is required",
    "details": {
      "field": "targetCompany",
      "constraint": "non-empty string"
    },
    "requestId": "abc123xyz",
    "timestamp": "2026-02-15T10:35:00Z"
  }
}
```

**Error Codes**:
- `INVALID_INPUT`: User input validation failed
- `UNAUTHORIZED`: Authentication failed
- `FORBIDDEN`: Authorization failed
- `NOT_FOUND`: Resource not found
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `SERVICE_UNAVAILABLE`: External service unavailable
- `INTERNAL_ERROR`: Unexpected server error

### Logging Strategy

**Structured Logging Format**:
```json
{
  "timestamp": "2026-02-15T10:35:00Z",
  "level": "ERROR",
  "correlationId": "abc123xyz",
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "service": "company-intelligence-agent",
  "action": "scrape_linkedin_jobs",
  "error": {
    "type": "RateLimitError",
    "message": "LinkedIn API rate limit exceeded",
    "statusCode": 429,
    "retryAfter": 60
  },
  "context": {
    "company": "Razorpay",
    "attempt": 3,
    "maxRetries": 5
  }
}
```

### Alerting Thresholds

**CloudWatch Alarms**:
1. **Lambda Error Rate**: Alert if >5% of invocations fail
2. **API Gateway 5xx Errors**: Alert if >2% of requests return 5xx
3. **Bedrock Latency**: Alert if P95 latency >10 seconds
4. **DynamoDB Throttling**: Alert if any throttled requests
5. **Cache Hit Rate**: Alert if <50% for 1 hour
6. **Cost Anomaly**: Alert if daily cost >150% of average

**PagerDuty Integration**:
- Critical alerts: Page on-call engineer immediately
- Warning alerts: Create ticket for next business day
- Info alerts: Log only, no notification


## Testing Strategy

### Dual Testing Approach

The system employs both **unit testing** and **property-based testing** as complementary strategies:

- **Unit Tests**: Verify specific examples, edge cases, and error conditions
- **Property Tests**: Verify universal properties across all inputs through randomization
- Both are necessary for comprehensive coverage

### Unit Testing

**Framework**: pytest (Python), Jest (TypeScript/JavaScript)

**Unit Test Coverage**:

1. **Company Intelligence Agent**:
   - Test scraping with mocked API responses
   - Test cache hit/miss scenarios
   - Test error handling (rate limits, timeouts)
   - Test data aggregation logic

2. **Roadmap Generator**:
   - Test timeline calculations with various inputs
   - Test skill prioritization logic
   - Test resource curation
   - Test edge cases (1 month, 12 months, 1 hour/day, 8 hours/day)

3. **Coding Mentor**:
   - Test cache key generation
   - Test WebSocket message parsing
   - Test hint formatting
   - Test connection management

4. **Code Review Agent**:
   - Test score calculation with various CodeGuru findings
   - Test quality gate enforcement (85% threshold)
   - Test report generation
   - Test iteration tracking

5. **Interview Simulator**:
   - Test question generation
   - Test transcription parsing
   - Test sentiment analysis
   - Test score calculation

6. **Job Matcher**:
   - Test match percentage calculation
   - Test prioritization algorithm
   - Test notification triggering logic

**Example Unit Test**:
```python
import pytest
from agents.roadmap_generator import calculate_total_hours, allocate_hours

def test_calculate_total_hours_basic():
    """Test total hours calculation with standard input"""
    result = calculate_total_hours(months=3, hours_per_day=3)
    assert result == 270  # 3 * 30 * 3

def test_calculate_total_hours_edge_cases():
    """Test edge cases for total hours calculation"""
    assert calculate_total_hours(1, 1) == 30
    assert calculate_total_hours(12, 8) == 2880
    
def test_allocate_hours_proportional():
    """Test that hours are allocated proportionally"""
    total_hours = 270
    allocation = allocate_hours(total_hours)
    
    assert allocation['critical'] == 135  # 50%
    assert allocation['medium'] == 81     # 30%
    assert allocation['interview'] == 54  # 20%
    assert sum(allocation.values()) == total_hours

def test_quality_gate_enforcement():
    """Test that projects <85% are rejected"""
    from agents.code_review import enforce_quality_gate
    
    result = enforce_quality_gate(score=82)
    assert result['status'] == 'needs_improvement'
    assert result['resume_updated'] == False
    
    result = enforce_quality_gate(score=88)
    assert result['status'] == 'approved'
    assert result['resume_updated'] == True
```


### Property-Based Testing

**Framework**: Hypothesis (Python), fast-check (TypeScript/JavaScript)

**Configuration**: Minimum 100 iterations per property test (due to randomization)

**Property Test Examples**:

```python
from hypothesis import given, strategies as st
from agents.roadmap_generator import calculate_total_hours, allocate_hours
from agents.company_intelligence import calculate_match_percentage

@given(
    months=st.integers(min_value=1, max_value=12),
    hours_per_day=st.integers(min_value=1, max_value=8)
)
def test_property_roadmap_time_allocation_completeness(months, hours_per_day):
    """
    Property 3: Roadmap Time Allocation Completeness
    Feature: skillproof-ai, Property 3: For any user-provided timeline, 
    the sum of allocated hours should equal total available hours
    """
    total_hours = calculate_total_hours(months, hours_per_day)
    allocation = allocate_hours(total_hours)
    
    # Sum of allocated hours should equal total (within 5% tolerance)
    allocated_sum = sum(allocation.values())
    tolerance = total_hours * 0.05
    assert abs(allocated_sum - total_hours) <= tolerance

@given(
    user_skills=st.lists(st.text(min_size=1, max_size=20), min_size=0, max_size=10),
    required_skills=st.lists(st.text(min_size=1, max_size=20), min_size=1, max_size=10)
)
def test_property_match_percentage_accuracy(user_skills, required_skills):
    """
    Property 11: Job Match Percentage Accuracy
    Feature: skillproof-ai, Property 11: Match percentage should be 
    (matched skills / required skills) × 100, between 0 and 100
    """
    match_pct = calculate_match_percentage(user_skills, required_skills)
    
    # Match percentage should be between 0 and 100
    assert 0 <= match_pct <= 100
    
    # Calculate expected match
    matched = len(set(user_skills) & set(required_skills))
    expected = (matched / len(required_skills)) * 100
    assert abs(match_pct - expected) < 0.01  # Floating point tolerance

@given(
    score=st.integers(min_value=0, max_value=100)
)
def test_property_quality_gate_enforcement(score):
    """
    Property 7: Quality Gate Enforcement
    Feature: skillproof-ai, Property 7: Projects <85% should NOT trigger resume update
    """
    from agents.code_review import enforce_quality_gate
    
    result = enforce_quality_gate(score)
    
    if score < 85:
        assert result['status'] == 'needs_improvement'
        assert result['resume_updated'] == False
    else:
        assert result['status'] == 'approved'
        assert result['resume_updated'] == True

@given(
    projects=st.lists(
        st.fixed_dictionaries({
            'projectId': st.uuids(),
            'projectName': st.text(min_size=1, max_size=50),
            'score': st.integers(min_value=85, max_value=100)
        }),
        min_size=1,
        max_size=5
    )
)
def test_property_resume_version_monotonicity(projects):
    """
    Property 13: Resume Version Monotonicity
    Feature: skillproof-ai, Property 13: Resume version should increment by 1 
    for each new approved project
    """
    from agents.resume_builder import generate_resume
    
    current_version = 1
    for i, project in enumerate(projects):
        resume = generate_resume(projects[:i+1], current_version)
        expected_version = current_version + 1
        assert resume['version'] == expected_version
        current_version = expected_version

@given(
    code_snippet=st.text(min_size=10, max_size=500),
    context=st.fixed_dictionaries({
        'language': st.sampled_from(['JavaScript', 'Python', 'TypeScript']),
        'framework': st.sampled_from(['React', 'Node.js', 'Django']),
        'targetCompany': st.sampled_from(['Razorpay', 'Zerodha', 'Cred'])
    })
)
def test_property_coding_hint_cache_effectiveness(code_snippet, context):
    """
    Property 5: Coding Hint Cache Effectiveness
    Feature: skillproof-ai, Property 5: Same code snippet should hit cache 
    on subsequent requests
    """
    from agents.coding_mentor import get_hint
    
    # First request (cache miss)
    hint1 = get_hint(code_snippet, context)
    assert hint1['cached'] == False
    
    # Second request (should be cache hit)
    hint2 = get_hint(code_snippet, context)
    assert hint2['cached'] == True
    assert hint2['message'] == hint1['message']
    assert hint2['responseTime'] < 500  # <500ms for cached response
```

### Integration Testing

**Test Scenarios**:

1. **End-to-End User Journey**:
   - Signup → Company analysis → Roadmap generation → Build project → Code review → Interview → Job alert
   - Verify data flows correctly through all agents
   - Verify state transitions in DynamoDB

2. **WebSocket Resilience**:
   - Connect → Send 100 messages → Disconnect → Reconnect → Resume
   - Verify connection management and message buffering

3. **GitHub Webhook Processing**:
   - Push code → Trigger webhook → Queue review → Process review → Store results
   - Verify asynchronous workflow completion

4. **Job Matching Workflow**:
   - EventBridge trigger → Fetch users → Query APIs → Calculate matches → Send notifications
   - Verify scheduled execution and notification delivery

**Example Integration Test**:
```python
import pytest
from tests.integration.helpers import create_test_user, cleanup_test_data

@pytest.mark.integration
def test_end_to_end_user_journey():
    """Test complete user journey from signup to job match"""
    # Setup
    user = create_test_user()
    
    try:
        # Step 1: Company analysis
        analysis = analyze_company(user['userId'], 'Razorpay')
        assert analysis['status'] == 'completed'
        assert analysis['skillGap']['currentMatch'] < 100
        
        # Step 2: Generate roadmap
        roadmap = generate_roadmap(user['userId'], 'Razorpay', months=3, hours_per_day=3)
        assert roadmap['status'] == 'generated'
        assert len(roadmap['weeklyPlan']) == 12
        
        # Step 3: Submit project for review
        project = submit_project(user['userId'], 'test-repo-url')
        assert project['status'] == 'review_queued'
        
        # Wait for review completion (mock or actual)
        review = wait_for_review(project['projectId'], timeout=60)
        assert review['status'] in ['approved', 'needs_improvement']
        
        # Step 4: If approved, verify resume updated
        if review['status'] == 'approved':
            resume = get_latest_resume(user['userId'])
            assert resume['version'] > 1
            assert any(p['projectId'] == project['projectId'] for p in resume['projects'])
        
        # Step 5: Start interview
        interview = start_interview(user['userId'], project['projectId'])
        assert interview['status'] == 'started'
        
        # Step 6: Complete interview (mock)
        complete_interview(interview['sessionId'], mock_responses=True)
        session = get_interview_session(interview['sessionId'])
        assert session['status'] == 'completed'
        
        # Step 7: Verify job matches
        matches = get_job_matches(user['userId'])
        assert len(matches) > 0
        
    finally:
        # Cleanup
        cleanup_test_data(user['userId'])
```

### Load Testing

**Tool**: Locust (Python-based load testing)

**Test Scenarios**:

1. **100 Concurrent Users** (Normal Load):
   - Simulate 100 users running full workflow
   - Target: <5 seconds response time (P95)
   - Target: <1% error rate

2. **500 Concurrent WebSocket Connections**:
   - Establish 500 WebSocket connections
   - Send 100 messages per connection
   - Target: <2 seconds message latency (P95)

3. **Lambda Cold Start Performance**:
   - Invoke Lambda functions after 15 minutes idle
   - Target: <1 second cold start time
   - Measure with/without provisioned concurrency

**Example Locust Test**:
```python
from locust import HttpUser, task, between

class SkillProofUser(HttpUser):
    wait_time = between(1, 3)
    
    def on_start(self):
        """Login and get JWT token"""
        response = self.client.post("/api/v1/auth/login", json={
            "email": "test@example.com",
            "password": "TestPassword123!"
        })
        self.token = response.json()['accessToken']
        self.headers = {"Authorization": f"Bearer {self.token}"}
    
    @task(3)
    def analyze_company(self):
        """Test company analysis endpoint"""
        self.client.post("/api/v1/analyze-company", 
                        json={"targetCompany": "Razorpay"},
                        headers=self.headers)
    
    @task(2)
    def generate_roadmap(self):
        """Test roadmap generation endpoint"""
        self.client.post("/api/v1/generate-roadmap",
                        json={
                            "targetCompany": "Razorpay",
                            "availableTime": {"totalMonths": 3, "hoursPerDay": 3}
                        },
                        headers=self.headers)
    
    @task(1)
    def get_job_matches(self):
        """Test job matches endpoint"""
        self.client.get("/api/v1/job-matches?limit=10",
                       headers=self.headers)
```


## Deployment Strategy

### Infrastructure as Code

**Tool**: AWS CDK (Cloud Development Kit) with TypeScript

**Stack Organization**:

1. **Networking Stack** (if VPC required):
   - VPC with public/private subnets
   - NAT Gateway
   - Security groups
   - VPC endpoints for AWS services

2. **Data Stack**:
   - DynamoDB tables with GSIs
   - S3 buckets with lifecycle policies
   - ElastiCache Redis cluster
   - KMS keys for encryption

3. **Compute Stack**:
   - Lambda functions with IAM roles
   - AWS Batch compute environment
   - API Gateway (REST + WebSocket)
   - Step Functions state machines

4. **AI/ML Stack**:
   - Bedrock model access
   - CodeGuru Reviewer configuration
   - Polly, Transcribe, Comprehend setup

5. **Monitoring Stack**:
   - CloudWatch dashboards
   - CloudWatch alarms
   - SNS topics for alerts
   - X-Ray tracing configuration

**Example CDK Stack**:
```typescript
import * as cdk from 'aws-cdk-lib';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as apigateway from 'aws-cdk-lib/aws-apigateway';

export class SkillProofDataStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string, props?: cdk.StackProps) {
    super(scope, id, props);
    
    // DynamoDB Table: users
    const usersTable = new dynamodb.Table(this, 'UsersTable', {
      tableName: 'skillproof-users',
      partitionKey: { name: 'userId', type: dynamodb.AttributeType.STRING },
      billingMode: dynamodb.BillingMode.ON_DEMAND,
      encryption: dynamodb.TableEncryption.CUSTOMER_MANAGED,
      pointInTimeRecovery: true,
      removalPolicy: cdk.RemovalPolicy.RETAIN,
    });
    
    // GSI: email-index
    usersTable.addGlobalSecondaryIndex({
      indexName: 'email-index',
      partitionKey: { name: 'email', type: dynamodb.AttributeType.STRING },
      projectionType: dynamodb.ProjectionType.ALL,
    });
    
    // GSI: targetCompany-index
    usersTable.addGlobalSecondaryIndex({
      indexName: 'targetCompany-index',
      partitionKey: { name: 'targetCompany', type: dynamodb.AttributeType.STRING },
      sortKey: { name: 'matchPercentage', type: dynamodb.AttributeType.NUMBER },
      projectionType: dynamodb.ProjectionType.KEYS_ONLY,
    });
    
    // S3 Bucket: resumes
    const resumesBucket = new s3.Bucket(this, 'ResumesBucket', {
      bucketName: 'skillproof-resumes',
      encryption: s3.BucketEncryption.KMS,
      versioned: true,
      lifecycleRules: [
        {
          id: 'delete-old-versions',
          noncurrentVersionExpiration: cdk.Duration.days(365),
        },
      ],
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
    });
    
    // Export resources for other stacks
    new cdk.CfnOutput(this, 'UsersTableName', {
      value: usersTable.tableName,
      exportName: 'SkillProofUsersTableName',
    });
  }
}
```

### CI/CD Pipeline

**Tool**: GitHub Actions

**Pipeline Stages**:

1. **Lint** (on every commit):
   - Python: flake8, black, mypy
   - TypeScript: eslint, prettier
   - Duration: 1-2 minutes

2. **Test** (on every commit):
   - Unit tests: pytest, jest
   - Property tests: Hypothesis, fast-check
   - Coverage threshold: 80%
   - Duration: 5-10 minutes

3. **Build** (on every commit):
   - Package Lambda functions
   - Build Docker images for Batch
   - Synthesize CDK stacks
   - Duration: 3-5 minutes

4. **Deploy to Dev** (on push to `develop` branch):
   - Deploy all CDK stacks to dev environment
   - Run smoke tests
   - Duration: 10-15 minutes

5. **Integration Tests** (after dev deployment):
   - Run integration test suite
   - Verify end-to-end workflows
   - Duration: 15-20 minutes

6. **Deploy to Staging** (on push to `main` branch):
   - Deploy all CDK stacks to staging environment
   - Run full test suite
   - Duration: 10-15 minutes

7. **Manual Approval** (before production):
   - Review deployment plan
   - Approve via GitHub Actions UI
   - Duration: Manual (human review)

8. **Deploy to Production** (after approval):
   - Blue-Green deployment strategy
   - Deploy to production environment
   - Monitor for errors
   - Duration: 10-15 minutes

**Example GitHub Actions Workflow**:
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: pip install flake8 black mypy
      - name: Lint Python
        run: |
          flake8 src/
          black --check src/
          mypy src/
  
  test:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run unit tests
        run: pytest tests/unit/ --cov=src --cov-report=xml
      - name: Run property tests
        run: pytest tests/property/ --hypothesis-profile=ci
      - name: Upload coverage
        uses: codecov/codecov-action@v3
  
  deploy-dev:
    runs-on: ubuntu-latest
    needs: test
    if: github.ref == 'refs/heads/develop'
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install CDK
        run: npm install -g aws-cdk
      - name: Deploy to dev
        run: |
          cd infrastructure
          npm install
          cdk deploy --all --require-approval never
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          AWS_REGION: ap-south-1
          ENVIRONMENT: dev
  
  deploy-prod:
    runs-on: ubuntu-latest
    needs: test
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://api.skillproof.ai
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install CDK
        run: npm install -g aws-cdk
      - name: Deploy to production
        run: |
          cd infrastructure
          npm install
          cdk deploy --all --require-approval never
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID_PROD }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY_PROD }}
          AWS_REGION: ap-south-1
          ENVIRONMENT: prod
```

### Blue-Green Deployment

**Strategy**: Use Lambda aliases and weighted routing

1. **Deploy New Version**:
   - Deploy new Lambda function version
   - Create alias pointing to new version with 0% traffic

2. **Gradual Traffic Shift**:
   - Shift 10% traffic to new version
   - Monitor for 10 minutes
   - If no errors, shift 50% traffic
   - Monitor for 10 minutes
   - If no errors, shift 100% traffic

3. **Rollback Plan**:
   - If error rate >5%, immediately rollback to previous version
   - Update alias to point to previous version
   - Investigate issues in new version

**Example CDK Configuration**:
```typescript
const lambdaFunction = new lambda.Function(this, 'CompanyIntelligenceAgent', {
  // ... function configuration
});

const alias = new lambda.Alias(this, 'ProdAlias', {
  aliasName: 'prod',
  version: lambdaFunction.currentVersion,
});

// Gradual deployment
new codedeploy.LambdaDeploymentGroup(this, 'DeploymentGroup', {
  alias: alias,
  deploymentConfig: codedeploy.LambdaDeploymentConfig.LINEAR_10PERCENT_EVERY_10MINUTES,
  alarms: [errorRateAlarm, latencyAlarm],
});
```

### Monitoring & Alerting

**CloudWatch Dashboards**:

1. **User Metrics Dashboard**:
   - Active users (daily, weekly, monthly)
   - User journey funnel (signup → job offer)
   - Retention rate
   - Engagement metrics (projects completed, interviews taken)

2. **AI Performance Dashboard**:
   - Bedrock latency (P50, P95, P99)
   - Cache hit rate (Redis)
   - CodeGuru review duration
   - Interview simulation accuracy

3. **Cost Dashboard**:
   - Daily cost by service
   - Cost per active user
   - Budget vs actual spend
   - Cost anomaly detection

4. **System Health Dashboard**:
   - Lambda error rate
   - API Gateway latency
   - DynamoDB throttling
   - WebSocket connection count

**PagerDuty Integration**:
- Critical alerts: Page on-call engineer immediately
- Warning alerts: Create ticket for next business day
- Escalation policy: If not acknowledged in 15 minutes, escalate to manager

