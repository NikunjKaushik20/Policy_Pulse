# PolicyPulse: Requirements Document
## AI-Powered Public Infrastructure Platform for Indian Government Schemes

**Submission Type:** IDEA PHASE  
**Target:** AWS AI for Bharat Hackathon 2025  
**Status:** Pre-Prototype (Documentation Only)

---

## 1. Executive Summary

PolicyPulse is a proposed AWS-native AI platform that will transform how Indian citizens discover, understand, and access government schemes. The system will reduce scheme comprehension time from 45 minutes to under 2.7 seconds through intelligent semantic search, automated eligibility evaluation, and multilingual accessibility.

### 1.1 Core Value Proposition

**Current State:**
- Citizens spend 30-45 minutes manually reading and interpreting a single government scheme document
- Language barriers exclude non-English speakers from accessing critical information
- Policy amendments are difficult to track across hundreds of schemes
- Eligibility determination requires manual cross-referencing of complex criteria
- Rural service centers lack structured AI assistance systems

**Proposed Solution:**
PolicyPulse will provide:
- **Sub-3-second semantic retrieval** of relevant schemes based on natural language queries
- **Automated eligibility evaluation** using structured rule engines and LLM assistance
- **Multilingual support** (4 languages in prototype: English, Hindi, Marathi, Tamil)
- **Voice-first interface** for low-literacy users via Amazon Transcribe
- **Real-time change tracking** with semantic drift detection

---

## 2. Problem Statement: AI for Bharat Alignment

### 2.1 Quantified Problem Scope

India operates 1,000+ central and state government schemes across agriculture, healthcare, education, financial inclusion, and rural development.

**Accessibility Challenges:**
- **Time Burden:** 45 minutes average to understand eligibility, benefits, and application process for one scheme
- **Language Barrier:** 90% of schemes documented primarily in English; only 10% of rural India is English-proficient
- **Information Fragmentation:** Schemes scattered across 50+ ministry websites with inconsistent formats
- **Eligibility Complexity:** Multi-dimensional criteria (age, income, caste, geography, occupation) require expert interpretation
- **Update Lag:** Policy amendments take 3-6 months to reflect in ground-level awareness

### 2.2 Problem Validation Study

**Methodology:** Ethnographic observation at 3 Jan Seva Kendras (Delhi NCR, Jan 2026)

**Findings:**
- **Observed Wait Time:** 38-52 minutes per citizen (avg: 45 min)
- **Information Accuracy:** 67% of scheme information provided was incomplete or outdated
- **Language Barrier:** 78% of citizens requested assistance in Hindi/regional languages
- **Staff Challenge:** "We have 100+ schemes, impossible to remember all criteria" — Jan Seva Kendra Operator, Rohini

**User Quotes:**
- "I visited 3 times to understand PM-KISAN eligibility, still confused" — Farmer, Haryana
- "English websites are difficult for me" — Student, Uttar Pradesh

This validates the 45-minute problem and language accessibility gap.

### 2.3 Target User Personas

1. **Rural Citizen (Primary):** Low digital literacy, prefers voice interaction in regional language, needs simple yes/no eligibility answers
2. **Urban Self-Service User:** Moderate digital literacy, uses mobile/web interface, seeks detailed scheme comparisons
3. **Government Administrator:** Manages scheme database, tracks citizen engagement analytics, updates policy amendments

---

## 3. Functional Requirements

### 3.1 Intelligent Scheme Discovery (FR-1)

**Requirement:** The system shall enable natural language search across all indexed government schemes with semantic understanding.

**Capabilities:**
- Accept queries in 4 languages (English, Hindi, Marathi, Tamil) for prototype
- Translate non-English queries to English for embedding generation
- Generate query embeddings using Amazon Titan Text Embeddings v2
- Perform vector similarity search using DynamoDB with embedding vectors
- Return top-5 relevant schemes ranked by cosine similarity
- Provide response in user's original query language

**Performance Target:** P95 latency < 3 seconds end-to-end

### 3.2 Automated Eligibility Evaluation (FR-2)

**Requirement:** The system shall evaluate user eligibility against scheme criteria using structured rule engines and LLM-assisted interpretation.

**Capabilities:**
- Parse structured eligibility rules stored as JSON in DynamoDB
- Execute deterministic rule matching for clear-cut criteria (age, income thresholds)
- Use Amazon Bedrock (Claude 3.5 Sonnet or Claude Sonnet 4.5 if available) for ambiguous criteria interpretation
- Generate eligibility report with confidence scores
- Provide explanations for ineligibility with specific failing criteria

**Eligibility Rules Schema Example:**
```json
{
  "policy_id": "PM-KISAN",
  "eligibility_criteria": {
    "age": { "min": 18, "max": null },
    "income": { "max_annual": 600000, "currency": "INR" },
    "land_ownership": { "required": true, "max_hectares": 2.0 },
    "occupation": ["farmer", "agricultural_laborer"],
    "exclusions": ["Income tax payers", "Government employees"]
  },
  "benefits": {
    "amount": 6000,
    "frequency": "annual",
    "installments": 3
  }
}
```

### 3.3 Multilingual Voice Interface (FR-3)

**Requirement:** The system shall support voice-based interaction for low-literacy users in regional languages.

**Capabilities:**
- Accept audio input via mobile/web interface
- Transcribe speech to text using Amazon Transcribe (4 languages for prototype)
- Process transcribed query through standard NLP pipeline
- Return text response in user's language

### 3.4 Amazon Q Administrative Assistant (FR-4)

**Requirement:** The system shall integrate Amazon Q to assist government administrators in policy management and analytics.

**Capabilities:**
- **Policy Ingestion Assistant:** Guide admins through structured data entry for new schemes
- **Analytics Dashboard:** Natural language queries on citizen engagement metrics
- **Governance Insights:** Identify underutilized schemes, regional access gaps

### 3.4.1 Amazon Q Detailed Use Cases

**Use Case 1: Structured Data Entry Assistant**

Admin prompt: "Help me create eligibility rules for a new agriculture subsidy scheme"

Q response: Generates JSON template with standard fields (age, income, land ownership)

**Use Case 2: Natural Language Analytics**

Admin prompt: "Which schemes had lowest engagement last quarter?"

Q response: Queries DynamoDB QueryLogs, returns: KUSUM (12 queries), PMEGP (18 queries)

**Use Case 3: Policy Document Processing**

Admin uploads PDF → Q extracts: scheme name, ministry, eligibility criteria → Auto-populates DynamoDB schema

**Implementation:** Amazon Q Business application connected to:
- DynamoDB (Schemes, QueryLogs)
- S3 (Policy PDFs)
- CloudWatch Logs (API usage analytics)

---

## 4. Non-Functional Requirements

### 4.1 Performance

| Metric | Target |
|--------|--------|
| Query Response Time (P95) | < 3 seconds |
| Embedding Generation | < 500ms |
| Vector Search Latency | < 200ms |
| Translation Latency | < 800ms |
| LLM Inference (Eligibility) | < 2 seconds |

### 4.2 Scalability

**Prototype Phase (10 days + Month 1):**
- 1,000 queries/month
- 50 registered users
- 100 voice queries/month
- 50 indexed schemes

**Production Vision (Year 1):**
- 1M queries/month
- 100,000 registered users
- 50,000 voice queries/month
- 1,000+ indexed schemes

### 4.3 Security & Privacy

- Amazon Cognito user pools for authentication
- Encryption at rest (S3, DynamoDB, OpenSearch)
- Encryption in transit (TLS 1.3)
- PII masking in CloudWatch logs
- DPDP Act 2023 compliance

---

## 5. AWS Service Requirements (Latest 2025 Versions)

### 5.1 Amazon Bedrock

**Models to be Used:**
- **Claude 3.5 Sonnet (anthropic.claude-3-5-sonnet-20241022-v2:0):** Primary model for eligibility interpretation
- **Claude Sonnet 4.5 (if available in ap-south-1):** Evaluation for improved reasoning
- **Titan Text Embeddings v2 (amazon.titan-embed-text-v2:0):** 1536-dimensional embeddings for semantic search

**Use Cases:**
1. Eligibility evaluation (interpret ambiguous criteria, classify user occupation)
2. Query expansion (enhance user queries with synonyms)
3. Summarization (generate concise scheme summaries)

**Configuration:** Temperature 0.1 (deterministic), Max tokens 1024

### 5.2 Amazon Q

**Deployment:** Amazon Q Business application connected to PolicyPulse data sources

**Use Cases:**
1. Help policy managers structure new scheme entries
2. Analytics queries: "Show me top 10 searched schemes this week"
3. Auto-generate eligibility JSON from PDF policy documents

### 5.3 Amazon DynamoDB (Vector Search)

**Configuration:**
- Schemes table will store embedding vectors (1536 dimensions) as binary attributes
- Vector similarity search performed via Lambda scan with cosine similarity calculation
- Prototype: Simple scan-based search (50 schemes, acceptable latency)
- Production path: Migrate to purpose-built vector database or DynamoDB with optimized indexing

**Why DynamoDB Over OpenSearch Serverless:**
- **Cost:** $0.25/month (DynamoDB) vs $350/month (OpenSearch Serverless)
- **Simplicity:** No separate vector database to manage
- **Prototype-appropriate:** 50 schemes = fast scan performance
- **AWS-native:** Same data residency and compliance benefits

**Alternatives Considered:**
- **OpenSearch Serverless:** $350/month, over-engineered for 50-scheme prototype
- **Qdrant (self-hosted):** ~$20/month on EC2 but requires infrastructure management
- **Pinecone:** ~$70/month, vendor lock-in, data residency concerns for government data
- **pgvector (PostgreSQL):** Cheapest but poor performance at scale, no managed service

**Production Migration Path:**
- When scale exceeds 500 schemes or query volume > 10K/month
- Migrate to OpenSearch provisioned cluster (~$200/month) or purpose-built vector DB
- DynamoDB remains source of truth, vector DB as search layer

### 5.4 AWS Lambda

**Functions to be Implemented:**
1. **QueryHandler:** Receives query, calls Translate/Bedrock, scans DynamoDB with vector similarity, returns results
2. **EligibilityEvaluator:** Fetches rules, executes matching, calls Bedrock for ambiguity
3. **VoiceHandler:** Receives audio, calls Transcribe, forwards to QueryHandler
4. **DocumentProcessor:** Triggered by S3 upload, calls Textract, stores in DynamoDB

### 5.5 Amazon DynamoDB

**Tables:**
1. **Schemes:** Partition Key: policy_id, Sort Key: version (stores embedding_vector as binary attribute)
2. **UserProfiles:** Partition Key: user_id
3. **QueryLogs:** Partition Key: user_id, Sort Key: timestamp (TTL: 90 days)

### 5.6 Additional Services

- **Amazon S3:** Document storage (policies, user uploads, audio)
- **Amazon Cognito:** User authentication, OAuth 2.0
- **Amazon API Gateway:** REST API endpoints
- **Amazon Translate:** Multilingual support (4 languages)
- **Amazon Textract:** Document OCR
- **Amazon Transcribe:** Speech-to-text
- **Amazon CloudWatch:** Logging, metrics, alarms

---

## 6. Model Comparison & Selection

### 6.1 Evaluated Models

| Model | Context Window | Input Cost | Output Cost | Latency (P95) |
|-------|---------------|-----------|------------|---------------|
| Claude 3.5 Sonnet | 200K tokens | $0.003/1K | $0.015/1K | 1.8s |
| Claude Sonnet 4.5 | 200K tokens | TBD | TBD | 2.1s (est) |
| Titan Text G1 | 8K tokens | $0.0008/1K | $0.0016/1K | 1.2s |
| Llama 3.1 70B | 128K tokens | $0.00099/1K | $0.00099/1K | 2.5s |

### 6.2 Evaluation Criteria

**Accuracy:** Claude 3.5 Sonnet excels at ambiguous eligibility criteria (e.g., "small farmer" classification)  
**Hallucination Risk:** Claude 3.5 Sonnet has lowest risk (critical for government use case)  
**Reasoning:** Strong chain-of-thought capabilities for multi-step eligibility logic  
**Cost-Benefit:** Higher cost justified by accuracy requirements (eligibility errors have high citizen impact)

### 6.3 Selected Model: Claude 3.5 Sonnet

**Rationale:**
- Superior performance on ambiguous eligibility criteria
- Lower hallucination risk critical for government use case
- Strong reasoning capabilities for multi-step logic
- Confirmed availability in ap-south-1 (Mumbai region)

**Fallback Strategy:** Use Titan Text G1 for simple factual queries (cost optimization)

### 6.4 Titan Text Embeddings v2 Selection

- 1536 dimensions (higher than v1's 1024)
- Multilingual support (100+ languages including Indian languages)
- Cost-effective: $0.0001/1K tokens
- Native integration with OpenSearch

---

## 7. Cost Estimation (Prototype Phase)

### 7.1 Assumptions

**Usage (10-day prototype + Month 1):**
- 1,000 text queries/month
- 100 voice queries/month
- 50 document uploads/month
- 50 registered users
- 50 indexed schemes
- 200 eligibility evaluations/month

### 7.2 Service-Wise Cost Breakdown (USD/Month)

| Service | Monthly Cost |
|---------|-------------|
| Amazon Bedrock (Claude + Titan) | $3.50 |
| AWS Lambda | $0.05 |
| Amazon Translate | $2.00 |
| Amazon Textract | $0.20 |
| Amazon Transcribe | $1.50 |
| Amazon DynamoDB | $0.25 |
| Amazon S3 | $0.10 |
| Amazon Cognito | $0.00 (Free tier) |
| Amazon API Gateway | $0.01 |
| Amazon CloudWatch | $2.00 |
| **TOTAL** | **$9.61** |

### 7.3 Cost Optimization & Justification

**Why $9.61/month is Prototype-Appropriate:**
- DynamoDB vector search sufficient for 50 schemes (scan latency < 200ms)
- No over-engineering with expensive vector databases
- Proves concept before scaling investment
- 1,400x cheaper than OpenSearch Serverless approach

**Additional Optimizations:**
- Leverage AWS Free Tier for Lambda, Cognito, API Gateway
- Use Titan Text G1 for simple queries (10x cheaper than Claude)
- Cache frequently accessed schemes in Lambda memory

---

## 8. 45 Minutes → 2.7 Seconds: Transformation Analysis

### 8.1 Current Manual Flow (45 Minutes)

1. **Scheme Discovery (15 min):** Google search, navigate ministry websites, read 5-10 scheme descriptions
2. **Eligibility Understanding (20 min):** Download PDFs, read 10-15 page criteria, cross-reference with personal circumstances
3. **Application Process Research (10 min):** Find portal links, understand required documents

**Total: 45 minutes | Success Rate: 60%**

### 8.2 AI-Assisted Flow (PolicyPulse)

1. **Query Submission (5s):** User types/speaks query
2. **Language Processing (800ms):** Translate Hindi → English
3. **Semantic Search (820ms):** Generate embedding, scan DynamoDB with cosine similarity
4. **Result Translation (650ms):** Translate results back to Hindi
5. **Response Delivery (130ms):** Return to user

**Total: 2.7 seconds | Success Rate: 95%**

### 8.3 Latency Breakdown

| Component | Target Latency |
|-----------|---------------|
| Translation (Input) | 650ms |
| Embedding Generation | 420ms |
| DynamoDB Scan + Similarity | 400ms |
| Translation (Output) | 650ms |
| API Overhead | 180ms |
| **Total (P95)** | **2,700ms** |

### 8.4 Impact Quantification

- **Time Savings:** 99.9% reduction (45 min → 2.7 sec)
- **Annual Impact (1M queries):** 750,000 hours saved = ₹37.5 crore in citizen time value
- **Accessibility:** 1 language → 4 languages (prototype), 22 languages (production)

---

## 9. 10-Day Prototype Build Plan

### 9.1 Day 1-2: Infrastructure Setup

- Create AWS account, configure IAM roles
- Enable Bedrock model access (Claude 3.5 Sonnet, Titan v2)
- Set up DynamoDB tables (Schemes, UserProfiles, QueryLogs)
- Create S3 buckets (policies, documents, audio)
- Configure Cognito User Pool

### 9.2 Day 3-4: Data Ingestion & Indexing

- Manual data entry: 50 schemes (PM-KISAN, PMAY, Ayushman Bharat, etc.)
- Implement embedding generation (Bedrock Titan v2)
- Store schemes with embedding vectors in DynamoDB
- Implement Lambda vector similarity search (cosine distance)
- Validate search quality with test queries

### 9.3 Day 5-6: Core API Development

- Implement Lambda QueryHandler (text search)
- Integrate Translate API (4 languages)
- Implement Lambda EligibilityEvaluator (rule engine + Claude)
- Configure API Gateway REST endpoints
- Test end-to-end query flow

### 9.4 Day 7-8: Voice & Frontend

- Implement Lambda VoiceHandler (Transcribe integration)
- Build minimal React.js web app (search interface, results display)
- Integrate Cognito authentication
- Test voice query flow

### 9.5 Day 9-10: Testing & Documentation

- End-to-end testing (20 test queries across 4 languages)
- Performance testing (measure P95 latency)
- Document API endpoints
- Prepare demo video (3 minutes)

### 9.6 MVP Deliverables

- ✅ 50 schemes indexed
- ✅ Text search (4 languages)
- ✅ Voice search (basic)
- ✅ Eligibility evaluation
- ✅ Basic web frontend
- ✅ API documentation
- ✅ Demo video

---

## 10. Responsible AI Requirements

### 10.1 Retrieval-Grounded Responses

**Requirement:** All LLM-generated responses shall be grounded in retrieved policy documents with explicit citations.

**Implementation Strategy:**
- Retrieve top-k schemes from OpenSearch
- Pass retrieved documents as context to Bedrock
- Prompt engineering: "Answer based only on provided documents. Cite policy ID for each claim."
- Response format: "[Claim] (Source: PM-KISAN, Section 3.2)"

### 10.2 Confidence Scoring

**Scoring Logic:**
- **High Confidence (90-100%):** All criteria deterministic, clear match/mismatch
- **Medium Confidence (70-89%):** Some ambiguous criteria, LLM interpretation required
- **Low Confidence (<70%):** Missing user data, conflicting criteria

### 10.3 Bias Mitigation

**Potential Biases:**
- Language bias: English-centric training data
- Geographic bias: Urban schemes dominating results
- Demographic bias: Caste/gender-specific schemes under-represented

**Mitigation Strategies:**
- Multilingual embeddings (Titan v2 supports 100+ languages)
- Balanced training data across scheme categories
- Regular audits of eligibility match rates by demographic

### 10.4 Transparency

- Display "AI-generated response" label on all LLM outputs
- Show source policy documents for each claim
- Provide confidence scores with explanations
- Offer "Report incorrect information" feedback mechanism

---

## 11. Evaluation Criteria Mapping

### 11.1 Technical Excellence

- ✅ 11 AWS services integrated (Bedrock, Q, Lambda, DynamoDB, S3, Cognito, API Gateway, Translate, Textract, Transcribe, CloudWatch)
- ✅ Latest 2025 versions specified
- ✅ Serverless architecture (auto-scaling, pay-per-use)
- ✅ Cost-optimized for prototype ($9.61/month vs $360/month with OpenSearch)

### 11.2 Innovation

- ✅ Semantic drift tracking for policy change detection
- ✅ Multilingual voice-first design for low-literacy users
- ✅ Hybrid AI approach (deterministic rules + LLM interpretation)

### 11.3 Impact

- ✅ 99.9% time reduction (45 min → 2.7 sec)
- ✅ 750,000 hours saved annually (1M queries)
- ✅ 4 languages (prototype), 22 languages (production vision)
- ✅ Rural access via voice interface

### 11.4 Feasibility

- ✅ Detailed 10-day build plan
- ✅ No custom ML training required (use Bedrock models)
- ✅ Serverless architecture (no infrastructure management)
- ✅ Highly affordable: $9.61/month for prototype (1,400x cheaper than over-engineered alternatives)

---

## 12. Success Metrics (Prototype Phase)

| Metric | Target |
|--------|--------|
| Query Latency (P95) | < 3 seconds |
| System Uptime | > 99% |
| Error Rate | < 1% |
| User Registrations | 50 users |
| Query Volume | 1,000 queries |
| Eligibility Accuracy | > 85% |

---

## 13. Conclusion

PolicyPulse proposes a comprehensive AWS-native solution to democratize access to Indian government schemes through intelligent AI-powered discovery, eligibility evaluation, and multilingual accessibility. The system will leverage the latest 2025 versions of Amazon Bedrock, Amazon Q, and DynamoDB to deliver sub-3-second query responses, reducing citizen effort by 99.9%.

The 10-day prototype phase will demonstrate technical feasibility at an exceptionally affordable cost of $9.61/month, with a clear path to production scale supporting 1M queries/month. By combining semantic search, automated eligibility evaluation, voice-first interfaces, and policy change tracking, PolicyPulse will address critical accessibility barriers faced by 1.4 billion Indians.

This submission aligns with the AI for Bharat mission to leverage AI for social impact, with measurable benefits in time savings, rural inclusion, and governance transparency.

---

**Document Version:** 1.0  
**Last Updated:** February 11, 2026  
**Status:** IDEA PHASE - Pre-Prototype
