# Requirements Document: SkillProof.AI

## Introduction

### Problem Statement

India faces a critical "Experience Paradox" where 1.5 million engineering graduates are produced annually, yet 80% struggle to find relevant employment. The core issue is not a lack of technical knowledge, but the inability to PROVE job-specific skills that target companies actually need. Fresh graduates build generic projects (todo apps, blog APIs) that fail to demonstrate company-specific competencies, resulting in rejection rates exceeding 98% for cold applications.

### Solution Overview

SkillProof.AI is a multi-agent AI system that transforms unemployed graduates into job-ready candidates through:

1. **Job-First Discovery**: Scraping target company tech stacks from job APIs, blogs, and GitHub to identify exact skill gaps
2. **Adaptive Learning Sprints**: Personalized 2-week to 6-month roadmaps based on user availability (1-8 hours/day)
3. **Real-Time AI Mentorship**: VS Code extension with WebSocket connection providing context-aware coding guidance
4. **Automated Code Verification**: AWS Bedrock + CodeGuru for production-quality code review with 85%+ quality gates
5. **Voice Interview Simulation**: Amazon Polly + Transcribe for realistic project-based interview practice
6. **Proactive Job Matching**: EventBridge-scheduled monitoring with match percentage tracking

### Target Outcomes

- **Time-to-Job Reduction**: 5x faster placement (2-4 weeks vs 3-6 months industry average)
- **Application Success Rate**: 7.5x improvement (15% vs 2% for cold applications)
- **Salary Impact**: ₹2-3 LPA higher than peers without platform assistance
- **Skill Verification**: 85%+ code quality threshold for portfolio inclusion


## Glossary

- **Skill Sprint**: A focused 2-12 week learning period dedicated to mastering one specific technology or skill required by target companies
- **Proof-of-Skill**: A production-quality GitHub project that achieves 85%+ AI review score, demonstrating mastery of company-specific patterns
- **Quality Gate**: The 85% code quality threshold required for a project to be included in the user's portfolio and resume
- **Company Intelligence**: Aggregated data (1000+ data points) scraped from job APIs, company tech blogs, public GitHub repositories, and Glassdoor interview experiences
- **EARS Notation**: Easy Approach to Requirements Syntax - a structured format for writing acceptance criteria using patterns like "WHEN [condition] THE SYSTEM SHALL [behavior]"
- **Match Percentage**: Calculated score (0-100%) representing alignment between user's current skills and target company requirements, weighted by skill criticality
- **Multi-Agent AI System**: Architecture where specialized AI agents (Company Intelligence, Roadmap Generator, Coding Mentor, Code Reviewer, Interview Simulator, Job Matcher) work independently but share context
- **WebSocket Connection**: Persistent bidirectional communication channel between VS Code extension and backend for real-time AI mentorship
- **Context-Aware Guidance**: AI hints that consider current code, file structure, project type, and company-specific patterns rather than generic suggestions
- **Production-Quality Code**: Code that passes security analysis, performance benchmarks, follows best practices, and implements patterns used by target companies


## User Personas

### Persona 1: Rohan Kumar (Primary - The Unemployed Fresher)

**Demographics:**
- Age: 23 years
- Location: Tier-2 city (Lucknow, Uttar Pradesh, India)
- Education: B.Tech Computer Science Engineering, average college (not IIT/NIT), CGPA: 7.2/10
- Current Situation: 6 months post-graduation, 0 job offers despite 200+ applications submitted

**Technical Background:**
- Skills Acquired: React, Node.js, MongoDB (learned through YouTube tutorials and Udemy courses)
- Current Projects: 2 generic projects (Todo application with CRUD operations, Blog API with authentication)
- Development Environment: VS Code, Git basics, familiar with npm/yarn
- Coding Ability: Can implement features by following tutorials, struggles with architectural decisions

**Career Goals:**
- Dream Job: Backend Engineer at Razorpay (₹8-10 LPA / $10,000-12,000 annually)
- Motivation: Prove he's not "unemployable", support family financially, work at product company

**Pain Points:**
- Doesn't understand WHY applications are rejected (resume looks identical to peers)
- Built generic projects that don't demonstrate company-specific competencies
- Cannot confidently explain design decisions or trade-offs in interviews
- Unaware of specific skills that target companies actually need (e.g., GraphQL, Redis, idempotency patterns)
- Lacks structured guidance on what to build next

**Behavioral Characteristics:**
- Technical Comfort Level: High (can code independently)
- Interview Anxiety: Medium (knows theory, lacks communication confidence)
- Learning Style: Hands-on builder, prefers practical projects over theoretical courses
- Time Availability: 6-8 hours/day (unemployed, highly motivated)
- Budget Sensitivity: High (limited savings, needs affordable solution)


### Persona 2: Priya Sharma (Secondary - The Career Switcher)

**Demographics:**
- Age: 27 years
- Location: Metro city (Bangalore, Karnataka, India)
- Current Role: Manual QA Tester (₹4 LPA / $5,000 annually), 3 years experience
- Goal: Transition to Backend Development (₹8-12 LPA / $10,000-14,000 annually)

**Technical Background:**
- Current Skills: Manual testing, basic SQL, API testing with Postman, bug tracking tools
- Learning Progress: Completed online JavaScript course, building first Node.js project
- Development Environment: Just started using VS Code, learning Git workflows
- Coding Ability: Beginner to intermediate, can write simple functions, learning data structures

**Career Goals:**
- Target Role: Backend Developer at mid-sized product company
- Timeline: 6 months to make the switch without income gap
- Motivation: Career growth, higher salary, more challenging technical work

**Pain Points:**
- Overwhelmed by "learn everything" roadmaps (full-stack, DevOps, system design)
- No time for 6-month full-time bootcamps (₹2-3 lakhs cost)
- Doesn't know which companies actively hire career switchers
- Lacks portfolio to demonstrate coding ability to recruiters
- Uncertain about skill prioritization (what to learn first vs later)

**Behavioral Characteristics:**
- Technical Comfort Level: Medium (knows testing, learning to code)
- Interview Anxiety: High (no coding interview experience, fears live coding)
- Learning Style: Structured learner, needs clear milestones and validation
- Time Availability: 2 hours/day (working full-time, weekends for projects)
- Budget Sensitivity: Medium (has income, willing to invest in career switch)

**Constraints:**
- Cannot quit current job (financial responsibilities)
- Limited daily time (2 hours maximum on weekdays)
- Needs flexible learning schedule (some weeks busier than others)


### Persona 3: Ankit Verma (Tertiary - The Proactive Student)

**Demographics:**
- Age: 21 years
- Location: Tier-1 city (Pune, Maharashtra, India)
- Current Status: Final year B.Tech Computer Science, graduating in 6 months
- Academic Performance: CGPA 8.5/10, strong fundamentals, active in coding clubs

**Technical Background:**
- Skills: Strong DSA foundation, Java, Python, basic web development
- Projects: College projects (library management system, college website)
- Development Environment: Comfortable with VS Code, Git, Linux basics
- Coding Ability: Strong problem-solving, can implement algorithms, learning system design

**Career Goals:**
- Target: Secure off-campus offer at product company (₹10+ LPA) before graduation
- Motivation: Avoid mass recruiters from campus placements (₹3-4 LPA), work on challenging problems
- Timeline: 6 months to build strong portfolio before graduation

**Pain Points:**
- Campus placements limited to mass recruiters with low salary packages
- Wants off-campus opportunities at product companies (Razorpay, Zerodha, Cred)
- Doesn't know how to stand out from peers with similar academic backgrounds
- Generic college projects don't demonstrate real-world skills
- Uncertain about what companies actually look for beyond DSA

**Behavioral Characteristics:**
- Technical Comfort Level: High (strong fundamentals, needs practical application)
- Interview Anxiety: Low (confident in abilities, needs focused preparation)
- Learning Style: Self-directed learner, quick to pick up new technologies
- Time Availability: 3-4 hours/day (college coursework + placement prep)
- Budget Sensitivity: Low (family support, willing to invest in career)

**Constraints:**
- College coursework and exams (periodic time crunches)
- Campus placement preparation (DSA practice, aptitude tests)
- Needs to balance multiple priorities simultaneously


## Functional Requirements

### Requirement 1: Company Intelligence & Skill Gap Analysis

**User Story:** As a fresh graduate (Rohan), I want to understand exactly which skills I'm missing for my target company, so that I can focus my limited time on what actually matters for getting hired.

#### Acceptance Criteria

1. WHEN user inputs target company name (e.g., "Razorpay") THE System SHALL scrape official job APIs (LinkedIn Jobs, Naukri, AngelList) within 60 seconds
2. WHEN job data is collected THE System SHALL scrape company tech blog, public GitHub repositories, and Glassdoor interview data within 120 seconds
3. WHEN company data is scraped THE System SHALL identify top 5 most frequent skills with percentage occurrence (e.g., "GraphQL: 73% of backend roles")
4. WHEN user uploads resume PDF THE System SHALL parse skills using Amazon Textract and Comprehend with 90%+ accuracy
5. WHEN user skills are compared to company requirements THE System SHALL calculate match percentage (0-100%) using weighted scoring (critical skills = 40%, medium = 30%, nice-to-have = 30%)
6. WHEN gap analysis completes THE System SHALL display current match percentage, critical missing skills (>60% frequency), medium gaps (40-60% frequency), and user strengths (matched skills)
7. WHEN gap report is generated THE System SHALL cache company data in DynamoDB with 7-day TTL to reduce API costs
8. WHEN displaying results THE System SHALL show evidence-based insights (e.g., "GraphQL appears in 34 of 47 Razorpay backend postings")
9. WHEN API rate limit is exceeded THE System SHALL implement exponential backoff with initial delay 1 second, maximum 5 retries, maximum delay 32 seconds
10. WHEN scraping fails for any source THE System SHALL continue with available data and mark missing sources in the report


### Requirement 2: Adaptive Learning Roadmap Generation

**User Story:** As a working professional (Priya), I want a personalized learning plan that fits my 2 hours/day constraint, so that I can progress toward my career goals without quitting my current job.

#### Acceptance Criteria

1. WHEN user provides available time (total months and hours per day) THE System SHALL validate input (1-12 months, 1-8 hours/day) before proceeding
2. WHEN timeline is provided THE System SHALL calculate total available hours (months × 30 days × hours/day)
3. WHEN total hours are calculated THE System SHALL generate week-by-week roadmap within 10 seconds using AWS Bedrock
4. WHEN roadmap is generated THE System SHALL allocate hours proportionally: critical skills (50%), medium skills (30%), interview preparation (20%)
5. WHEN timeline is short (<1 month total) THE System SHALL focus on 1 critical skill only with 85%+ quality project requirement
6. WHEN timeline is medium (1-3 months total) THE System SHALL include 2-3 skills sequentially with progressive complexity
7. WHEN timeline is long (>3 months total) THE System SHALL include 3-5 skills with increasing complexity and integration projects
8. WHEN displaying roadmap THE System SHALL show weekly milestones: learning resources (30%), building projects (50%), review iterations (10%), interview preparation (10%)
9. WHEN roadmap is displayed THE System SHALL show estimated outcome: target match percentage increase, timeline to job-ready status
10. WHEN roadmap is finalized THE System SHALL store in DynamoDB for progress tracking with userId as partition key
11. WHEN user requests roadmap modification THE System SHALL regenerate while preserving completed milestones
12. WHEN roadmap includes external resources THE System SHALL curate links to official documentation, high-quality tutorials, and company tech blogs


### Requirement 3: Real-Time AI Coding Mentor (VS Code Extension)

**User Story:** As a student learning new technology (Rohan), I want AI guidance while I'm actually coding, so that I learn best practices immediately instead of copying-pasting from tutorials without understanding.

#### Acceptance Criteria

1. WHEN VS Code extension is installed and activated THE System SHALL establish WebSocket connection to API Gateway within 2 seconds
2. WHEN WebSocket connection is established THE System SHALL authenticate using Cognito JWT token with 15-minute expiration
3. WHEN user opens project folder THE Extension SHALL send initial context: file structure, detected language, detected framework
4. WHEN user types code THE Extension SHALL debounce changes (3-second delay) before sending to backend
5. WHEN code context is sent THE System SHALL include: current line, current function, current file, project metadata
6. WHEN Lambda receives code context THE System SHALL check ElastiCache Redis for similar patterns (cache key: hash of code snippet)
7. WHEN cache hit occurs THE System SHALL return cached hint within 500 milliseconds (60%+ hit rate target)
8. WHEN cache miss occurs THE System SHALL invoke AWS Bedrock with prompt: user code, company-specific patterns, best practices
9. WHEN Bedrock generates hint THE System SHALL provide context-aware guidance (NOT full solution) within 5 seconds
10. WHEN hint is generated THE System SHALL display in VS Code sidebar panel (non-intrusive, expandable)
11. WHEN hint is displayed THE System SHALL cache response in Redis with 24-hour TTL for cost optimization
12. WHEN WebSocket is idle for 15 minutes THE System SHALL close connection and notify user
13. WHEN connection drops THE Extension SHALL buffer locally and auto-reconnect with exponential backoff (1s, 2s, 4s, 8s)
14. WHEN user explicitly asks question THE System SHALL provide detailed explanation (not just next step hint)
15. WHEN hint includes code example THE System SHALL limit to 5-10 lines maximum (guidance, not full implementation)


### Requirement 4: Automated Code Review System

**User Story:** As a user who completed a project (Rohan), I want expert-level code review with company-specific feedback, so that I know my code is production-ready and not just "works on my machine."

#### Acceptance Criteria

1. WHEN user clicks "Submit for Review" in extension THE System SHALL push code to GitHub repository (public)
2. WHEN code is pushed THE GitHub webhook SHALL trigger API Gateway within 30 seconds
3. WHEN webhook is received THE System SHALL invoke Code Review Lambda (2GB memory, 10-minute timeout)
4. WHEN Lambda starts THE System SHALL fetch all code files from GitHub repository using GitHub API
5. WHEN code is fetched THE System SHALL invoke AWS CodeGuru Reviewer for security and performance analysis (3-5 minutes)
6. WHEN CodeGuru completes THE System SHALL extract: security issues, performance bottlenecks, code smells
7. WHEN CodeGuru results are ready THE System SHALL invoke AWS Bedrock with prompt: code files, CodeGuru findings, company-specific patterns
8. WHEN Bedrock analyzes code THE System SHALL generate structured report with sections: strengths (with 0-10 scores), critical issues (with line numbers and severity), company-specific improvements (patterns target company uses)
9. WHEN report is generated THE System SHALL calculate overall score (0-100%): security (30%), performance (20%), code quality (30%), company patterns (20%)
10. WHEN score is calculated and <85% THE System SHALL mark project as "Needs Improvement" and allow resubmission
11. WHEN score is >=85% THE System SHALL mark project as "Approved" and trigger resume update
12. WHEN review completes THE System SHALL store report in DynamoDB with: userId, projectId, score, iteration number, timestamp
13. WHEN review is stored THE System SHALL send SNS notification to user: email and in-app alert
14. WHEN user resubmits THE System SHALL increment iteration number and compare against previous review for improvement tracking
15. WHEN review identifies security vulnerability THE System SHALL mark as critical and require fix before approval


### Requirement 5: Voice-Based Mock Interview Simulator

**User Story:** As a candidate preparing for interviews (Priya with high anxiety), I want realistic practice with AI that asks about MY projects, so that I can improve both technical explanation and communication confidence.

#### Acceptance Criteria

1. WHEN user clicks "Start Mock Interview" THE System SHALL load project code context from S3 or GitHub within 5 seconds
2. WHEN context is loaded THE System SHALL generate 5-7 interview questions using AWS Bedrock based on: user's project code, company interview data (Glassdoor), user's weak areas from code review
3. WHEN questions are generated THE System SHALL create interview session in DynamoDB: sessionId, userId, projectId, questions, timestamp
4. WHEN interview begins THE System SHALL use Amazon Polly to convert first question to speech (Neural TTS, Indian English - Raveena voice)
5. WHEN audio is generated THE System SHALL stream to frontend and play automatically
6. WHEN user speaks answer THE Frontend SHALL stream audio to Lambda via WebSocket
7. WHEN audio is received THE System SHALL invoke Amazon Transcribe for real-time speech-to-text conversion with <2 second latency
8. WHEN transcription completes THE System SHALL invoke AWS Bedrock to analyze: technical accuracy (does answer match code?), clarity (is explanation understandable?), confidence markers (filler words: "um", "like", "basically")
9. WHEN analysis completes THE System SHALL generate adaptive follow-up question based on user's answer quality
10. WHEN follow-up is generated THE System SHALL use Amazon Polly to speak next question and continue cycle for 15-20 minutes
11. WHEN interview ends (time limit or user stops) THE System SHALL invoke Amazon Comprehend for sentiment analysis on full transcript
12. WHEN sentiment analysis completes THE System SHALL calculate performance scores: technical accuracy (0-100%), communication quality (0-100%), confidence level (0-100%)
13. WHEN scores are calculated THE System SHALL generate detailed feedback report: strengths, areas for improvement, filler word count, speaking pace (words/minute)
14. WHEN report is generated THE System SHALL store: transcript (S3, encrypted), audio recording (S3, encrypted, 30-day retention), performance metrics (DynamoDB)
15. WHEN overall score is <85% THE System SHALL recommend: practice 2-3 more sessions, focus areas for improvement
16. WHEN overall score is >=85% THE System SHALL mark user as "Interview Ready" and enable job applications


### Requirement 6: Proactive Job Matching Engine

**User Story:** As a user who completed skill sprints (Rohan now at 87% match), I want to be automatically notified when I qualify for jobs, so that I don't miss opportunities while they're still open.

#### Acceptance Criteria

1. WHEN EventBridge scheduled rule triggers (daily at 6 AM UTC) THE Job Matcher Lambda SHALL execute
2. WHEN Lambda executes THE System SHALL fetch all active users with target companies from DynamoDB
3. WHEN users are fetched THE System SHALL query job APIs: LinkedIn Jobs API (OAuth 2.0), Naukri API (rate-limited), AngelList API
4. WHEN job data is retrieved THE System SHALL parse job descriptions using AWS Bedrock to extract: required skills, experience level, salary range, application deadline
5. WHEN skills are extracted THE System SHALL calculate match percentage for each user: (matched skills / required skills) × 100
6. WHEN match percentage is calculated THE System SHALL compare against user's previous match stored in DynamoDB
7. WHEN match percentage increases (due to newly completed project) THE System SHALL trigger SNS notification
8. WHEN notification is triggered THE System SHALL send: email with job details and match percentage, in-app notification, push notification (if mobile app installed)
9. WHEN user views job matches in dashboard THE System SHALL display: job title, company name, match percentage (with delta indicator), application deadline, salary range
10. WHEN displaying matches THE System SHALL prioritize by: match percentage (40% weight), application deadline urgency (30%), company prestige score (20%), salary fit (10%)
11. WHEN user clicks "Apply" THE System SHALL trigger application package generation
12. WHEN generating package THE System SHALL update resume with new projects and create customized cover letter using AWS Bedrock
13. WHEN package is ready THE System SHALL present for user review before submission
14. WHEN user confirms THE System SHALL track application status in DynamoDB: jobId, userId, appliedAt, status (pending/interview/rejected/offer)
15. WHEN job posting expires THE System SHALL remove from active matches and archive in DynamoDB


### Requirement 7: Dynamic Resume Builder

**User Story:** As a user who completed a project (Rohan with approved GraphQL project), I want my resume automatically updated with professional descriptions, so that I always have a ready-to-send version without manual editing.

#### Acceptance Criteria

1. WHEN code review passes (score >=85%) THE System SHALL trigger Resume Update Lambda within 30 seconds
2. WHEN Lambda is triggered THE System SHALL fetch: user profile (name, education, contact), approved projects (all with score >=85%), target company tech stack
3. WHEN project data is fetched THE System SHALL invoke AWS Bedrock to generate project description with structure: project title, technologies used (comma-separated), problem solved (1 line), impact achieved (quantified: "reduced query time by 60%"), company-specific patterns (e.g., "Implemented idempotency keys for payment APIs")
4. WHEN description is generated THE System SHALL limit to 3-4 bullet points per project (not full paragraphs)
5. WHEN descriptions are ready THE System SHALL use Python library (ReportLab or WeasyPrint) to generate PDF with: consistent formatting (fonts: Arial or Calibri, size: 10-11pt), sections: Contact Info, Education, Skills, Projects, Awards (if any)
6. WHEN PDF is generated THE System SHALL upload to S3 bucket (encrypted with KMS) with versioning enabled
7. WHEN upload completes THE System SHALL store metadata in DynamoDB: resumeId, userId, version number, s3Url, generatedAt
8. WHEN user downloads resume THE System SHALL serve latest version with pre-signed URL (24-hour expiration)
9. WHEN user requests specific version THE System SHALL support version history (keep last 10 versions, 1-year retention)
10. WHEN resume is updated THE System SHALL send notification: "Resume updated with [ProjectName] project - Download now"
11. WHEN resume generation fails THE System SHALL retry up to 3 times with exponential backoff before alerting user


### Requirement 8: Data Security & Privacy

**User Story:** As a user sharing personal information and code (Rohan), I want my data protected with industry-standard security, so that my resume, projects, and interview recordings are never exposed or misused.

#### Acceptance Criteria

1. WHEN any API request is made THE System SHALL enforce TLS 1.3 for all data in transit (no plain HTTP)
2. WHEN data is stored in DynamoDB THE System SHALL encrypt at rest using AWS KMS customer-managed keys (CMK)
3. WHEN data is stored in S3 THE System SHALL encrypt at rest using AWS KMS with bucket-level encryption
4. WHEN user creates account THE System SHALL use AWS Cognito with: email/password authentication, password complexity requirements (minimum 8 characters, uppercase, lowercase, number, symbol), optional MFA (SMS or authenticator app)
5. WHEN user logs in THE System SHALL issue JWT token with 15-minute expiration (refresh token with 7-day expiration)
6. WHEN Lambda function executes THE System SHALL use IAM roles with least-privilege policies (no wildcard permissions)
7. WHEN API Gateway receives request THE System SHALL use Lambda authorizer to validate JWT token before routing
8. WHEN sensitive API keys are needed THE System SHALL retrieve from AWS Secrets Manager (never hardcoded)
9. WHEN S3 buckets are created THE System SHALL enforce: private ACL (no public access), versioning enabled, lifecycle policies (auto-delete old versions after 1 year)
10. WHEN user requests data deletion THE System SHALL: delete all DynamoDB records (userId as partition key), delete all S3 objects (resume PDFs, code repos, recordings), remove from ElastiCache, complete within 24 hours and send confirmation email
11. WHEN WAF is configured THE System SHALL implement rules: rate limiting (1000 requests per 5 minutes per IP), SQL injection prevention, XSS protection, geo-blocking (if required)
12. WHEN monitoring is enabled THE System SHALL use: AWS GuardDuty for threat detection, AWS Config for compliance monitoring, CloudWatch Logs with 2-year retention for audit trails
13. WHEN password reset is requested THE System SHALL send verification code to registered email with 15-minute expiration
14. WHEN suspicious activity is detected THE System SHALL lock account and notify user via email


### Requirement 9: Performance & Scalability

**User Story:** As a platform operator, I want the system to handle growth from 100 to 100,000 users without manual intervention, so that we can focus on features instead of infrastructure management.

#### Acceptance Criteria

1. WHEN API Gateway receives request THE System SHALL respond within 5 seconds (95th percentile) for all endpoints
2. WHEN Lambda function is invoked cold THE System SHALL have cold start time <1 second (using provisioned concurrency for critical functions)
3. WHEN concurrent users increase THE Lambda SHALL auto-scale without configuration (AWS manages scaling automatically)
4. WHEN DynamoDB receives traffic spike THE On-Demand pricing SHALL handle load without throttling (no manual capacity management)
5. WHEN ElastiCache is queried THE System SHALL achieve 60%+ cache hit rate for AI responses (measure via CloudWatch custom metric)
6. WHEN cache hit rate is measured weekly THE System SHALL alert if drops below 50% (indicates cache strategy needs optimization)
7. WHEN external API is called (job APIs, GitHub) THE System SHALL implement exponential backoff: initial delay 1 second, maximum 5 retries, maximum delay 32 seconds
8. WHEN API rate limit is hit THE System SHALL queue requests in SQS and retry after cooldown period
9. WHEN CloudWatch Alarms are configured THE System SHALL alert on: Lambda error rate >5%, API Gateway 5xx errors >2%, AWS Bedrock latency >10 seconds (P95), DynamoDB throttled requests >0
10. WHEN cost exceeds budget THE System SHALL send SNS alert to admin: daily cost tracking, weekly cost summary with breakdown by service
11. WHEN Step Functions orchestrate workflows THE System SHALL have total execution time <15 minutes for complex flows (company analysis → roadmap → resource curation)
12. WHEN WebSocket connections are active THE System SHALL support 500+ concurrent connections per API Gateway instance
13. WHEN database queries execute THE System SHALL use DynamoDB GSI (Global Secondary Index) for efficient lookups by email and target company


### Requirement 10: Cost Optimization

**User Story:** As a platform operator with limited budget, I want to minimize AWS costs while maintaining quality, so that the business remains profitable and can offer affordable pricing to students.

#### Acceptance Criteria

1. WHEN Lambda functions are deployed THE System SHALL use ARM64 (Graviton2) architecture for 20% cost savings over x86
2. WHEN Code Review jobs are queued THE System SHALL use AWS Batch with Spot Instances for 70% cost savings (acceptable for non-time-critical tasks)
3. WHEN AI response is generated THE System SHALL cache in ElastiCache Redis (24-hour TTL) to reduce AWS Bedrock API calls by 60%
4. WHEN S3 objects are created THE System SHALL use Intelligent-Tiering storage class for automatic cost optimization based on access patterns
5. WHEN DynamoDB items are cached THE System SHALL implement TTL (Time-To-Live) for automatic expiration (company data: 7 days, user sessions: 1 hour)
6. WHEN CloudWatch custom metrics are published THE System SHALL track cost per user: total AWS spend / active users (target: ₹80/user/month or $1/user)
7. WHEN monthly cost exceeds budget threshold THE System SHALL send SNS alert: budget exceeded by X%, cost breakdown by service
8. WHEN Lambda functions run THE System SHALL optimize memory allocation: right-size based on actual usage (avoid over-provisioning)
9. WHEN API Gateway processes requests THE System SHALL cache responses where appropriate (GET endpoints with low mutation rate)
10. WHEN AWS Bedrock is invoked THE System SHALL: use caching for similar prompts, limit context window size (only send relevant context), monitor token usage per request
11. WHEN S3 lifecycle policies are configured THE System SHALL: move infrequently accessed objects to Glacier after 90 days, delete temporary files after 30 days
12. WHEN CloudWatch Logs are generated THE System SHALL set retention period to 2 years (balance compliance and cost)


## Non-Functional Requirements

### NFR1: Reliability

- **System Uptime**: 99.5% measured monthly (allows ~3.6 hours downtime per month)
- **Data Durability**: 99.999999999% (11 nines) for S3 Standard storage class
- **Backup Strategy**: DynamoDB point-in-time recovery enabled with 35-day retention window
- **Failure Recovery**: Automatic retry with exponential backoff for transient failures
- **Data Consistency**: Strong consistency for critical operations (user authentication, payment processing)

### NFR2: Availability

- **Multi-AZ Deployment**: All critical services (DynamoDB, ElastiCache, RDS if used) deployed across multiple availability zones
- **Failover Time**: <2 minutes for database and cache failures with automatic failover
- **Regional Deployment**: Primary region (ap-south-1 - Mumbai, India) for data residency compliance
- **Disaster Recovery**: Backup region (ap-southeast-1 - Singapore) with cross-region replication for critical data
- **Health Checks**: API Gateway health checks every 30 seconds with automatic traffic routing

### NFR3: Observability

- **Logging**: All Lambda functions log to CloudWatch in structured JSON format with correlation IDs
- **Distributed Tracing**: AWS X-Ray enabled for all requests with end-to-end trace visibility
- **Custom Dashboards**: Real-time dashboards showing: user journey metrics (signup → job offer), AI performance (latency, accuracy, cache hit rate), cost per user breakdown
- **Alerting**: PagerDuty integration for critical alerts with escalation policies
- **Metrics Retention**: CloudWatch metrics retained for 15 months for trend analysis

### NFR4: Compliance

- **GDPR Compliance**: Right to access (user can download all data), right to delete (complete data removal within 24 hours), data portability (export in JSON format)
- **Indian Data Regulations**: All user data stored in Indian AWS region (ap-south-1) to comply with data localization requirements
- **Privacy Policy**: Clear disclosure of data usage, AI training exclusion, no third-party data sharing without consent
- **Audit Trails**: All data access logged with user ID, timestamp, action type for compliance audits
- **Data Retention**: Personal data deleted after 2 years of inactivity unless user opts for longer retention


## Success Metrics

### User Adoption Metrics

- **Registered Users**: 10,000 registered users within 6 months of launch
- **Retention Rate**: 70% retention rate (Month 1 → Month 2) indicating product-market fit
- **Engagement**: 5+ skill sprints per active user demonstrating sustained engagement
- **Completion Rate**: 60%+ of users complete at least one project to 85%+ quality gate
- **Daily Active Users**: 30% of registered users active weekly (3,000 WAU at 10,000 users)

### Placement Impact Metrics

- **Time to Job Offer**: Reduce from 3-6 months (industry average) to 2-4 weeks (5x faster)
- **Application Success Rate**: Increase from 2% (cold applications) to 15% (with proof-of-skill portfolio) - 7.5x improvement
- **Salary Improvement**: ₹2-3 LPA (₹200,000-300,000 or $2,500-3,750) higher than peers without platform
- **Interview Conversion**: 40%+ of users who complete interview simulation receive interview calls
- **Offer Acceptance**: 80%+ of users accept offers (indicating quality matches)

### Technical Performance Metrics

- **AI Response Time**: <5 seconds (95th percentile) for all AI-powered features
- **Code Review Completion**: <10 minutes for 500 lines of code including CodeGuru and Bedrock analysis
- **Interview Simulation Latency**: <2 seconds conversational delay for natural interaction
- **System Uptime**: 99.5% monthly uptime (measured via API Gateway health checks)
- **Cache Hit Rate**: >60% for AI responses reducing Bedrock costs significantly

### Cost Efficiency Metrics

- **Cost Per Active User**: <₹80/month ($1/month) to maintain profitability at scale
- **Cache Hit Rate**: >60% for AI responses to minimize expensive Bedrock API calls
- **Spot Instance Usage**: >70% for batch workloads (code reviews) for cost optimization
- **S3 Storage Optimization**: >50% of objects in Intelligent-Tiering or Glacier after 90 days
- **Lambda Cost**: <$0.10 per user per month through ARM64 and right-sizing


## Out of Scope (Explicitly Excluded from MVP)

The following features are NOT included in the initial version and are planned for future releases:

1. **DSA Practice Platform**: No LeetCode-style coding challenges or algorithm practice (future: integrate LeetCode API for comprehensive preparation)

2. **System Design Course**: No architecture flashcards, system design courses, or design pattern tutorials (focus is hands-on building, not theoretical learning)

3. **Salary Negotiation Coach**: No offer negotiation guidance, salary benchmarking, or negotiation scripts (future feature after job placement)

4. **Peer Code Reviews**: Only AI reviews in MVP (future: peer review marketplace where experienced developers review for credits)

5. **Group Learning/Cohorts**: Individual learning only, no cohort-based programs or group projects (future: cohort-based learning with peer accountability)

6. **Mobile Native App**: Web-based Progressive Web App (PWA) only (future: React Native app for iOS and Android with offline capabilities)

7. **Offline Mode**: Internet connection required for all features (future: offline VS Code hints using cached responses)

8. **Multiple Language Tracks**: Node.js backend focus only in MVP (future: Python, Java, Go, Rust tracks based on user demand)

9. **Video Tutorials**: Curated external links only, no original video content (future: original video content with Indian instructors)

10. **Resume Templates**: Single professional template only (future: multiple industry-specific templates - startup, enterprise, consulting)

11. **Referral System**: No referral rewards or affiliate program (future: refer-a-friend program with credits)

12. **Company-Specific Bootcamps**: No dedicated bootcamps for specific companies (future: Razorpay Bootcamp, Zerodha Bootcamp with guaranteed interviews)

13. **Live Mentorship**: No human mentors or 1-on-1 sessions (AI-only in MVP, future: hybrid AI + human mentorship)

14. **Job Application Tracking**: Basic tracking only (future: full ATS with interview scheduling, follow-up reminders, offer comparison)

15. **Competitive Programming**: No contest participation or rating tracking (future: integration with Codeforces, CodeChef)


## Assumptions & Dependencies

### Assumptions

1. **Internet Connectivity**: Users have stable internet connection (minimum 2 Mbps for video resources, 512 Kbps for voice interview)

2. **Git Knowledge**: Users have basic Git knowledge (can clone, commit, push) or willing to learn through provided tutorials

3. **VS Code Installation**: Users have VS Code installed or willing to install (free, cross-platform)

4. **Valid Email**: Users have valid email addresses for authentication and notifications

5. **Public Tech Presence**: Target companies maintain public tech blogs, GitHub repositories, or job postings for intelligence gathering

6. **English Proficiency**: Users have basic English reading comprehension (technical documentation is primarily in English)

7. **Device Requirements**: Users have laptop or desktop computer (minimum 4GB RAM, modern browser)

8. **GitHub Account**: Users have or can create free GitHub account for code hosting and portfolio

9. **Payment Method**: Users have UPI, credit card, or debit card for premium subscription (if applicable)

10. **Legal Age**: Users are 18+ years old or have parental consent for account creation

### Dependencies

#### External APIs

1. **LinkedIn Jobs API**: Availability and stability (paid tier: $99/month, 1000 requests/day limit)

2. **Naukri API**: Stability and rate limits (free tier with 1 request/second limit, may require partnership for higher limits)

3. **AngelList API**: Access for job data (free for job listings, authentication required)

4. **GitHub API**: Rate limits (5000 requests/hour authenticated, 60 requests/hour unauthenticated)

5. **Glassdoor Scraping**: Compliance with robots.txt and terms of service (may require official API partnership)

#### AWS Services

1. **AWS Bedrock Availability**: Claude 3.5 Sonnet model available in ap-south-1 (Mumbai) region

2. **AWS CodeGuru Reviewer**: Pricing stability ($0.75 per review) and availability in target region

3. **Amazon Polly Neural Voices**: Indian English voices (Raveena, Aditi) availability and quality

4. **Amazon Transcribe**: Real-time streaming support for Indian English accent with acceptable accuracy

5. **AWS Service Quotas**: Sufficient quotas for Lambda concurrent executions (1000+), API Gateway connections (500+), DynamoDB throughput

#### Open Source Libraries

1. **VS Code Extension API**: Stability and backward compatibility for extension development

2. **React 18+**: For frontend development with modern features (Suspense, Concurrent Rendering)

3. **Python 3.12+**: For Lambda functions with latest performance improvements

4. **ReportLab/WeasyPrint**: For PDF resume generation with consistent formatting

5. **BeautifulSoup/Scrapy**: For web scraping with robots.txt compliance

#### Legal & Compliance

1. **Terms of Service Compliance**: All scraped sources comply with robots.txt and acceptable use policies

2. **GDPR/Indian Data Protection**: Compliance with data protection regulations (Digital Personal Data Protection Act 2023)

3. **AWS Acceptable Use Policy**: All usage complies with AWS terms (no abuse, no illegal content)

4. **Job API Terms**: Compliance with LinkedIn, Naukri, AngelList terms of service for job data usage

5. **GitHub Terms**: Compliance with GitHub terms for webhook usage and repository hosting

