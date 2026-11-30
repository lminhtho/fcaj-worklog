
---
title: "Blog 1"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# RAG Chatbot on AWS: Answering Questions from Internal Documents with Source Citations

> “Where can I find the business travel reimbursement procedure?”  
> “Are employees on probation entitled to annual leave?”  
> “Is this guideline still valid?”

The information is often already available within the company. However, to answer a single question, employees may still need to search through multiple PDF files, browse internal wikis, check document versions, and consult the responsible personnel.

This is a suitable use case for getting started with a RAG chatbot on Amazon Bedrock. In this article, I share the architecture illustrated in the diagram, from document ingestion to delivering answers to users, along with important considerations for internal deployment.

## 1. How Does RAG Work?

**RAG (Retrieval-Augmented Generation)** combines information retrieval with answer generation.

When a question is submitted, the system retrieves relevant document passages and provides them to the model as context. The model uses this information to generate an answer, while the application displays source citations for users to verify.

For example, when asked about business travel expenses, the chatbot searches the company's travel expense policy. When the policy changes, you can update the documents and synchronize the Knowledge Base without retraining the model every time a regulation is modified.

However, RAG can still generate incorrect answers if it retrieves the wrong documents, uses outdated versions, or produces unsupported interpretations. Source citations help users verify the answers.

## 2. Document Ingestion Workflow: Steps A1–A5 in the Diagram

Administrators upload approved documents to **Amazon S3**. Wiki content must be exported or synchronized into a compatible format when following this workflow.

Once event integration is enabled and configured, S3 sends events to **Amazon EventBridge**. EventBridge triggers **AWS Lambda** to call `StartIngestionJob`, initiating data synchronization with Bedrock Knowledge Base.

Based on the selected configuration, the system parses documents, divides their content into smaller chunks, and generates embeddings. An embedding is a numerical representation of content that enables semantic search.

The vectors are stored in a vector store, such as **S3 Vectors** or **OpenSearch Serverless**, as illustrated in the architecture diagram.

**Two important considerations:**

- Uploading files to S3 does not mean the chatbot can immediately use those documents. The synchronization results must be verified.
- `StartIngestionJob` synchronizes the entire data source. When multiple files are updated, events should be grouped, and situations where an ingestion job is already running should be handled appropriately.

During data preparation, metadata such as department, effective date, and access scope should be assigned to documents. This information helps retrieve the appropriate documents during the question-answering process.

## 3. Question-Answering Workflow: Steps 1–8 in the Diagram

Employees sign in and submit questions through a web interface. **Amazon CloudFront** delivers the interface, while **AWS WAF** applies the configured protection rules.

**Amazon API Gateway** authenticates requests before forwarding them to Lambda. The backend identifies the user, verifies session ownership, and determines which documents the user is authorized to access.

Lambda calls `RetrieveAndGenerate`. Bedrock retrieves relevant passages within the authorized scope, provides context to the model, and returns an answer along with citation information.

The application stores conversation history in **Amazon DynamoDB** and displays the generated answers and document sources for employees to verify.

For follow-up questions such as “What about employees on probation?”, the application must maintain the correct conversation session. `RetrieveAndGenerate` creates a `sessionId` during the initial request. The backend stores and reuses this value for subsequent interactions within the same session.

**Storing conversation history in DynamoDB alone is not sufficient for the model to automatically understand previous interactions.**

## 4. Does Signing In Grant Access to All Documents?

This aspect must be carefully designed before making the chatbot available to a larger group of users.

**Amazon Cognito** helps identify users. However, the backend must still determine which documents each user is authorized to access.

For example, all employees may be allowed to view general leave policies, while salary-related documents are restricted to authorized groups. Retrieval filters must be constructed using verified user identities rather than allowing users to specify their own permissions through parameters submitted from the browser.

Both document excerpts and source links must also be checked. If the answer is filtered but the source citations still expose restricted content, access control is incomplete.

**Bedrock Guardrails** help control inputs and generated responses according to the configured policies. However, Guardrails do not replace authorization mechanisms and do not filter raw document references returned in this workflow.

## 5. What Should Be Monitored in Production?

In addition to answer quality, I would focus on the following aspects:

- **IAM:** Grant each component only the permissions required to perform its responsibilities.
- **Encryption and logging:** Protect data, determine what information is logged, and define retention periods.
- **CloudWatch:** Monitor errors, latency, synchronization status, and application metrics.
- **CloudTrail:** Configure data events for Knowledge Bases if auditing `Retrieve` and `RetrieveAndGenerate` operations is required, as these events are not logged by default.
- **Cost management:** Measure costs across data ingestion, storage, retrieval, and answer generation. Use AWS Budgets to support cost alerts.

Before expanding the system, test questions with clear answers, questions requiring information from multiple sources, questions with insufficient supporting data, and questions involving documents that users are not authorized to access.

If I were starting the implementation, I would select a small collection of approved documents, prepare a set of business-related questions, and evaluate the generated answers and source citations before expanding to other departments.

Once the chatbot can successfully answer questions using internal documents, the next step could be enabling agents to submit leave requests, create support tickets, or look up orders. I will discuss tool integration through MCP in the next article.

**If you were implementing this solution within your company, would you start with HR documents, operational procedures, or product documentation?**

![Blog 1 Architecture Diagram](/images/Blog/blog1.jpg)

## References

- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Amazon Bedrock - RetrieveAndGenerate](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_RetrieveAndGenerate.html)
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)

Post Link <https://www.facebook.com/groups/awsstudygroupfcj/posts/2354284405336518>
