---
title: "Event 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event Report: "Amazon Bedrock Knowledge Sharing Session with FCAJ Mentors"

## Event Objectives

- Introduce Amazon Bedrock and how to build Generative AI applications on AWS.
- Provide guidance on selecting and invoking foundation models securely while maintaining cost control.
- Explain Retrieval-Augmented Generation (RAG) using Knowledge Bases, Guardrails, and agents.
- Provide opportunities for internship teams to present their project architectures and receive feedback.

## Event Information

| Category | Details |
| -------- | -------- |
| Event | Amazon Bedrock Knowledge Sharing Session |
| Date | November 14, 2026 |
| Location | AWS Vietnam Office, Ho Chi Minh City |
| Speakers | FCAJ Mentors |
| Participants | FCAJ Interns |
| My Role | Attendee |

## Key Highlights

### 1. Introduction to Amazon Bedrock

- A fully managed, serverless service that provides a unified API to access multiple foundation models from Amazon (Amazon Nova) and other providers, including Anthropic, Meta, Mistral AI, and Cohere.
- Supports token-based pricing through on-demand inference, as well as batch inference and provisioned throughput for large and consistent workloads.
- Prompts and generated outputs are not used to train models or shared with model providers.

### 2. Model Selection

- Compare model quality, latency, input and output pricing per million tokens, context window size, supported input types (text, images, and documents), and tool-use capabilities.
- Review model cards to understand supported AWS Regions and inference types. Some models are only available through cross-Region inference profiles, such as APAC profiles, which route requests across AWS Regions within the same geographical area.
- Request model access and check service quotas at the beginning of the project rather than waiting until the final development stage.

### 3. Invoking Models Using the Converse API

- Provides a consistent request format across supported models, including system prompts, messages, inference parameters (temperature and maximum tokens), and tools.
- Tool use allows models to return structured JSON that applications can validate instead of relying on unstructured text.
- Prompt caching enables the reuse of long and repetitive context, such as system prompts and documents, to reduce costs and latency.
- Streaming through ConverseStream is suitable for chat-based user interfaces.

### 4. AI Agents

- Amazon Bedrock Agents and Amazon Bedrock AgentCore support running AI agents on AWS, while open-source frameworks such as Strands Agents allow developers to build agents through code.
- There are trade-offs between autonomous agents and predefined workflows. Autonomous agents provide greater flexibility, while predefined workflows, such as AWS Step Functions, are easier to test, audit, and manage in terms of cost.

### 5. Project Architecture Presentations

- Internship teams presented the AWS architectures of their projects. Many designs deployed agents developed using Strands Agents on Amazon ECS with AWS Fargate in private subnets, stored container images in Amazon ECR, used an Application Load Balancer as the entry point, and integrated monitoring tools such as Langfuse.
- Each presentation was followed by a Q&A session covering data flow, security, and architectural costs. These discussions helped me understand the key aspects that evaluators consider when reviewing system architecture diagrams.

## Lessons Learned

- Gained a better understanding of how Amazon Bedrock supports the development of Generative AI applications through foundation models without requiring infrastructure management.
- Learned how to select suitable models based on project requirements, including quality, cost, latency, data processing capabilities, and tool-use support.
- Understood how to use the Converse API, Prompt Caching, and Streaming to optimize performance, costs, and user experience.
- Gained knowledge of the roles of Amazon Bedrock Agents, Amazon Bedrock AgentCore, and Strands Agents in building and deploying AI agents on AWS.
- Understood the differences between autonomous AI agents and predefined workflows, enabling me to select appropriate solutions based on business requirements.
- Learned how to design AWS architectures through practical project presentations, particularly by combining Amazon ECS, AWS Fargate, Amazon ECR, and Application Load Balancer.
- Improved my ability to analyze, evaluate, and present system architecture diagrams based on security, performance, scalability, and cost optimization.
- Acquired additional knowledge and practical experience that can be applied to the development of AI applications on AWS in the future.

## Application to Work

- Apply Amazon Bedrock to develop Generative AI applications such as chatbots, virtual assistants, and automated information processing systems.
- Select appropriate foundation models based on project requirements to balance quality, performance, and operational costs.
- Use the Converse API, Prompt Caching, and Streaming to optimize AI integration into applications.
- Apply Amazon Bedrock AgentCore and Strands Agents to build AI agents that support business process automation.
- Utilize knowledge of Amazon ECS, AWS Fargate, Amazon ECR, and Application Load Balancer to design and deploy applications on AWS.
- Prioritize security, scalability, system monitoring, and cost optimization throughout the software development process.
- Apply insights gained from project presentations and Q&A sessions to improve my system architecture design, analysis, and presentation skills in practical projects.

## Event Experience

Through the knowledge shared by the mentors, I gained a better understanding of how to use Amazon Bedrock to build Generative AI applications. Practical examples helped me understand how to select appropriate foundation models, optimize costs, and deploy AI agents based on specific business requirements.

### Learning from Other Teams' Architectures

The architecture presentations by other internship teams allowed me to explore different approaches to designing and deploying systems on AWS. I had the opportunity to learn how Strands Agents, Amazon ECS, AWS Fargate, Amazon ECR, and Application Load Balancer can be combined to build scalable and secure systems.

### Networking and Knowledge Sharing

The event provided an opportunity to meet mentors and other members of the internship program. Through discussions and Q&A sessions, I was able to learn from others' experiences, expand my technical knowledge, and improve my communication and teamwork skills.

### Key Takeaways

- Verify model access permissions, supported AWS Regions, and service quotas before deploying AI applications.
- Select technologies based on practical requirements rather than focusing solely on emerging technologies.
- Maintain a balance between performance, security, scalability, and cost when designing system architectures.
- Understand the differences between autonomous AI agents and predefined workflows to select appropriate implementation approaches.
- Prepare thoroughly when presenting system architectures, particularly regarding data flow, security mechanisms, and incident-handling strategies.
- Actively seek knowledge, accept constructive feedback, and apply what I have learned to practical projects.

### Photos from the Event

![Event Photo 0](/images/event1/hinh0.jpg)

![Event Photo 1](/images/event1/hinh1.jpg)

![Event Photo 2](/images/event1/hinh2.jpg)

![Event Photo 3](/images/event1/hinh3.jpg)

![Event Photo 4](/images/event1/hinh4.jpg)

![Event Photo 5](/images/event1/hinh5.jpg)

![Event Photo 6](/images/event1/hinh6.jpg)

> Overall, the event not only provided valuable technical knowledge but also helped me improve my approach to application design, system modernization, and effective collaboration across teams.