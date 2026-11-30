
---
title: "Blog 3"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Building a RAG Chatbot on AWS with Terraform: From Architecture Diagram to Reproducible Infrastructure

> “The dev environment is already running. What needs to be configured again to set up production?”

In the previous article, I shared a RAG chatbot architecture using S3, Bedrock Knowledge Base, Lambda, API Gateway, Cognito, and various security and monitoring components.

When multiple services are interconnected, manual configuration becomes increasingly difficult to track: one environment has the required IAM permissions while another does not, or a rule has been modified directly in the console without being documented.

In this article, I will transition that architecture to an infrastructure management approach using **Terraform**, combined with **GitHub Actions**, so that infrastructure changes can be reviewed and approved before deployment.

## 1. How Does Terraform Help?

**Terraform** is an Infrastructure as Code (IaC) tool that allows infrastructure to be defined through configuration files, specifying which resources are required, their properties, and how they are connected.

For a RAG chatbot, the configuration may include document storage buckets, vector indexes, Knowledge Bases, Lambda functions, APIs, and associated access permissions.

When additional environments are needed, the team can reuse shared configurations and provide environment-specific values. When changes are required, `terraform plan` shows which resources are expected to be created, modified, or replaced, allowing reviewers to inspect them beforehand.

Since configurations are stored in Git, the team can review the change history, approved modifications, and versions used for deployment.

## 2. Dividing the Architecture into Six Modules

In the architecture diagram, I organize the infrastructure into modules based on their responsibilities:

- **storage:** S3 for document storage, S3 Vectors, and encryption key configurations.
- **knowledge-base:** Bedrock Knowledge Base, data sources, and IAM roles for data retrieval.
- **ingestion:** EventBridge and Lambda for initiating document synchronization.
- **chat-api:** API Gateway, Lambda for question answering, Cognito, and DynamoDB.
- **edge:** CloudFront and AWS WAF.
- **observability:** CloudWatch, CloudTrail, and AWS Budgets based on monitoring requirements.

Modules exchange information through inputs and outputs. For example, `storage` provides the vector index ARN for `knowledge-base` to use. Terraform relies on these references to determine resource dependencies.

This modular approach helps identify where changes should be made and what needs to be reviewed. However, a single change may still affect multiple modules. For example, modifying the embedding configuration may require changes to the vector index.

Dev and prod environments share the same modules but maintain separate configurations and states. In addition to resource names, these environments may differ in capacity, log retention periods, data protection policies, and deployment permissions.

## 3. State: What Needs to Be Prepared First?

Terraform uses state to track the resources managed by its configuration. When multiple team members work together, a shared state storage location and a locking mechanism are recommended to prevent concurrent operations from overwriting each other.

In this architecture, state is stored in **Amazon S3**, with versioning, encryption, and restricted access enabled. The S3 backend supports state locking through the `use_lockfile` option.

The bucket and permissions required by the backend must be prepared before the application infrastructure can use them. These resources can be separated into a `bootstrap` directory with independently managed state, rather than being grouped with the frequently changing chatbot infrastructure.

**Terraform state may contain sensitive information. Do not commit state files to Git or share them as ordinary configuration files.**

## 4. How Does GitHub Actions Handle Deployment?

The proposed workflow in the architecture diagram is as follows:

1. A developer modifies the configuration and opens a Pull Request.
2. GitHub Actions checks formatting with `fmt`, validates the configuration with `validate`, and generates a `plan`.
3. Reviewers inspect the proposed changes, particularly resources that will be deleted or replaced.
4. After merging into `main`, the pipeline deploys to the dev environment according to the configured workflow.
5. For production deployment, the pipeline waits for approval through a GitHub Environment configured with required reviewers and deployment conditions.

To access AWS, GitHub Actions uses **OIDC (OpenID Connect)** to obtain temporary credentials instead of storing long-term access keys in the repository.

The IAM role's trust policy must restrict access to the appropriate repository, branch, or environment. AWS permissions should also be granted only to trusted workflows and source code.

Permissions for `plan` and `apply` should be separated. The role responsible for running plan requires read access to the infrastructure and the necessary backend permissions, including lock file operations when state locking is enabled. The apply role requires permissions to modify resources within its managed scope.

Plan and apply must correspond to the same configuration version and target environment. If a new plan is generated before applying changes, an appropriate mechanism must ensure that the updated changes are properly reviewed.

## 5. Commonly Overlooked Aspects of RAG Infrastructure

Creating a Knowledge Base does not mean that the chatbot immediately has access to data. Documents still need to be ingested, and the ingestion job must complete successfully.

When multiple files are updated simultaneously, events should be grouped, duplicates handled, and subsequent synchronization jobs monitored. If an ingestion job is already running, new events should not simply be ignored under the assumption that all changes have been processed.

The vector index dimensions must match the output configuration of the embedding model. This value should be managed consistently, and the Terraform plan should be carefully reviewed when changes are made, as replacing the index may require data to be ingested again.

When using **AWS WAF** to protect CloudFront, the web ACL and related WAF resources must be created in `us-east-1`. Terraform can use a provider alias for these resources, even when the chatbot's primary services operate in another AWS Region.

For original documents and data that require long-term retention, appropriate protection, backup, and recovery policies should be established. The `prevent_destroy` lifecycle setting can help prevent certain deletion operations through Terraform while it remains declared, but it does not replace other data protection measures.

Terraform and provider versions should also be constrained to tested versions. The dependency lock file should be maintained, and service availability in the selected AWS Region should be verified before deployment.

## 6. What Happens If Someone Makes Changes Directly in the Console?

When inspecting infrastructure and generating a plan, Terraform can detect many out-of-band changes to the resources and attributes it manages. This is commonly known as **drift**.

The team must decide whether to retain those changes and update the configuration accordingly or restore the infrastructure to its desired state. If these changes are ignored, a subsequent apply operation may overwrite the manually modified configuration.

Therefore, in addition to Pull Request pipelines, periodic drift detection can be introduced, along with an agreed process for documenting emergency changes made directly in the console.

## 7. Where Should We Start?

I would start with the dev environment: prepare the backend, deploy a small portion of the infrastructure, review the plan, and verify the results before expanding to the complete architecture.

Next, I would create an additional environment using the same set of modules, verify that the states are properly separated, and ensure that the pipeline permissions are appropriately scoped. This is also an opportunity to review assumptions that may have been hardcoded into the initial environment.

Terraform enables infrastructure configurations to be reused. However, for the chatbot to function after deployment, application code, source data, ingestion processes, and operational configurations must also be managed.

When these components are properly coordinated, teams can more easily create additional environments, review infrastructure changes, and hand over the system.

![Blog 3 Architecture Diagram](/images/Blog/blog3.jpg)

**If you have used Terraform in a real-world project, which aspect do you find the most challenging: organizing modules, managing state, or designing pipeline permissions?**

## References

- [HashiCorp — Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3)
- [GitHub Docs — Configuring OpenID Connect in Amazon Web Services](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [AWS Docs — Synchronizing Bedrock Knowledge Base Data](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-direct-ingestion.html)
- [AWS Docs — How AWS WAF works](https://docs.aws.amazon.com/waf/latest/developerguide/how-aws-waf-works.html)

Post Link <https://www.facebook.com/groups/awsstudygroupfcj/posts/2354289198669372>