
---
title: "Blog 2"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Connecting MCP Tools to Enterprise AI Agents on AWS: Which Approach Should You Choose?

> “Allowing AI to check leave balances is fine. But if AI can submit leave requests, create tickets, or issue refunds, how do we control those actions?”

In the previous article, I shared a RAG chatbot architecture for answering questions based on internal documents. When moving toward business operations, agents need additional tools to connect with enterprise systems.

**MCP (Model Context Protocol)** provides a standardized protocol for agents to use these tools.

When implementing MCP in an enterprise environment, several additional questions arise: How can existing APIs be integrated? Who is authorized to call specific tools? Where are credentials stored? If an incorrect action occurs, can it be traced?

In the architecture diagram, I divide the system into two layers: the tool layer through **AgentCore Gateway** and the agent layer using models on **Amazon Bedrock**.

## 1. Tool Layer: What Does AgentCore Gateway Do?

Gateway provides a unified access point for the tools that agents are authorized to use. Depending on existing systems, you can integrate Lambda functions, APIs through OpenAPI, or MCP servers instead of rebuilding the entire business logic.

For example, if a company already has an API for checking leave balances, it can retain its existing HR system and add an integration layer that allows agents to call the appropriate functionality.

**There are two authentication directions to distinguish:**

- **Inbound:** Authenticates the caller accessing Gateway, such as through a user's JWT or an application's IAM identity.
- **Outbound:** Authenticates Gateway when calling target systems, using IAM roles or credentials managed through AgentCore Identity, depending on the target type.

This approach enables centralized credential management and reduces the need to include API keys in source code or prompts.

Gateway can also integrate interceptors to process requests and responses, along with **AgentCore Policy** to evaluate authorization rules using Cedar before executing tools.

## 2. Agent Layer: Three Integration Approaches

### Approach A — Reusing Existing Bedrock Agents

If an enterprise has already built agents using Bedrock Agents, it can use the `RETURN_CONTROL` mechanism to allow the application to act as a bridge to MCP.

When an agent needs to perform an action, the application receives the action name and parameters, calls the MCP tool through Gateway, and returns the result to the agent.

This approach is suitable for organizations that want to reuse their existing configurations. However, the application must manage the MCP client, tool mapping, and result-processing loop.

### Approach B — Server-Side Tool Calling with the Responses API

With supported models and configurations, Gateway can be declared in the list of available tools. Bedrock handles tool discovery, execution, and returning results to the model, reducing the amount of orchestration code required in the application.

In the IAM-based integration described in this article, Gateway receives the application's identity. This identity does not automatically represent each individual employee using the application.

Setting `require_approval` to `never` also does not provide a human approval step between tool calls in this workflow. Therefore, I would prioritize read-only or low-risk tools and restrict the available toolset according to each use case.

### Approach C — Building Custom Agents on AgentCore Runtime

You can build agents using **Strands Agents**, **LangGraph**, or another suitable framework, use models available on Bedrock, and deploy them to AgentCore Runtime.

The agent acts as an MCP client. With an appropriate authentication flow, the agent can forward the user's token so that Gateway can evaluate permissions based on the individual's identity.

This approach is suitable for multi-step workflows, session management, error handling, and additional approval steps. However, the development team must implement and maintain these components.

**Quick selection based on requirements:**

- **Existing Bedrock Agents:** Consider Approach A.
- **Simple assistants, low-risk tools, and reduced orchestration code:** Consider Approach B.
- **Detailed identity management and business workflow control:** Consider Approach C.

All three approaches can reuse the tool layer through Gateway. When changing the agent implementation approach, authentication and authorization configurations must still be reviewed.

## 3. Example: An Employee Requests Leave

With Approach C, the workflow may proceed as follows:

1. The employee signs in to the application and submits a request.
2. The application invokes the agent and provides authentication information according to the configured workflow.
3. The model selects the leave request creation tool, and the agent sends the request to Gateway.
4. Gateway authenticates the caller and evaluates authorization policies.
5. If authorized, Gateway calls the HR system and returns the result to the agent.
6. The application notifies the employee of the result, while logs and traces are recorded according to the monitoring configuration.

Creating a leave request and approving it must also be clearly distinguished when designing tools.

**An agent should not receive additional permissions simply because a user expresses a request in natural language.**

## 4. Controlling Actions Through Policies

Suppose an enterprise allows automatic refunds below USD 1,000. AgentCore Policy can evaluate the refund amount before allowing the tool to execute.

Requests exceeding the limit must be redirected to an approval workflow designed by the application. A request being blocked by a policy does not automatically create an approval process.

Similarly, tools that provide access to salary reports must be restricted to authorized user groups. Policies based on JWT group claims require the user's identity to be forwarded to Gateway and correctly mapped according to the configuration.

When `ENFORCE` mode is enabled, requests must be authorized by an appropriate `permit` policy. A `forbid` policy takes precedence in the event of a conflict.

The `LOG_ONLY` mode can be used initially to observe policy evaluation results without blocking requests. Both permitted and denied scenarios should then be tested before switching enforcement modes.

**Guardrails** help control content, while policies and business systems must still validate action permissions and parameters.

## 5. Where Should We Start?

I would begin with a small group of read-only tools, such as checking leave balances, viewing orders, or reading support tickets. Then, I would evaluate identity management, access permissions, logging, and error handling within a single department.

When introducing write permissions, each tool must have a clearly defined scope. Creating tickets, deleting data, and issuing refunds have different levels of impact and therefore require appropriate controls for each action.

**Key considerations before expanding:**

- Which tools are available to each user group or application.
- Where credentials are managed and what permissions they provide.
- How parameters are validated by tools and business systems.
- Which actions require human approval and where approval takes place.
- What sensitive data may appear in results and logs.
- Who monitors errors, denied requests, and unusual tool-calling behavior.

MCP standardizes tool integration. However, for agents to operate effectively in enterprise environments, identity management, authorization, and workflow controls must be designed alongside the integration layer.

![Blog 2 Architecture Diagram](/images/Blog/blog2.jpg)

## References

Post Link <https://www.facebook.com/groups/awsstudygroupfcj/posts/2354288608669431>
