---
title: "Claude Is Coming to On-Premises Data Centers: What AWS and Anthropic Announced"
seoTitle: "Claude on AWS: On-Premises AI and Managed Agents Explained"
description: "AWS and Anthropic bring Claude to on-premises data centers through AI Factories and introduce Claude Managed Agents for Amazon Bedrock."
image: "/images/claude-on-premises-aws-ai-factories/featured-claude-on-premises-data-center.svg"
date: 2026-12-02
category: "news"
tags: ["anthropic", "aws", "amazon-bedrock", "claude-enterprise", "ai-agents"]
sources:
  - title: "AWS and Anthropic extend their partnership (Amazon)"
    url: "https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents"
  - title: "Run Claude on premises via AWS AI Factories (Anthropic)"
    url: "https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories"
---

![Secure on-premises data center running Claude via AWS AI Factories](/images/claude-on-premises-aws-ai-factories/featured-claude-on-premises-data-center.svg)
*Figure 1: Claude on-premises via AWS AI Factories brings dedicated Anthropic inference inside customer data centers.*

Anthropic's Claude models are moving into a new deployment environment. On December 2, 2026, Amazon Web Services (AWS) and Anthropic announced that organizations can now run **Claude on-premises** inside their own data centers through **AWS AI Factories**.

The announcement also introduces **Claude Managed Agents for Amazon Bedrock**, a managed service designed to help developers build and operate AI agents capable of handling complex, multi-step tasks.

For businesses working with sensitive information, the development could make it easier to adopt advanced AI without sending inference data to a conventional public-cloud environment.

But what does on-premises Claude actually mean? How does the AWS infrastructure work? And what is the difference between AWS AI Factories and Claude Managed Agents?

Here is what businesses and developers need to know.

---

## What Did AWS and Anthropic Announce?

The December 2 announcement introduces two related offerings:

- **Claude through AWS AI Factories:** Organizations can access Claude models through Amazon Bedrock, with inference running on dedicated infrastructure inside their own data centers.
- **Claude Managed Agents for Amazon Bedrock:** Developers can build and deploy agents using Anthropic's agent framework through a managed AWS service. The service is currently available in **preview**.

Both offerings target organizations that want to use Claude for important business operations while maintaining greater control over infrastructure, data, and access permissions.

According to Amazon, the infrastructure is deployed and operated by AWS inside the customer's data center. Customers provide the physical space and power, while AWS manages the AI infrastructure.

Official announcement: [AWS and Anthropic extend their partnership](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents).

---

## 1. Claude Can Now Run Inside a Company's Own Data Center

Traditionally, businesses access Claude through Anthropic's cloud services or platforms such as Amazon Bedrock.

The new **AWS AI Factories** arrangement introduces another option: Claude inference can run on AI infrastructure physically located inside a customer's data center.

This is particularly relevant to organizations with strict data residency, confidentiality, or regulatory requirements.

For example, a financial institution may want to use Claude to analyze internal documents, support employees, or assist with risk-management workflows. However, its policies may require sensitive information to remain within its own data center. AWS AI Factories is designed to address this type of requirement.

![AWS AI Factories dedicated enterprise server infrastructure](/images/claude-on-premises-aws-ai-factories/aws-ai-factories-infrastructure.svg)
*Figure 2: How AWS AI Factories combines customer-provided data center space and power with AWS-managed AI infrastructure.*

### How AWS AI Factories Works

The deployment combines dedicated AI infrastructure with AWS services. The process works broadly as follows:

1. The customer provides data center space, electricity, and cooling.
2. AWS deploys and operates the dedicated infrastructure.
3. Claude is accessed through Amazon Bedrock.
4. Inference takes place on infrastructure inside the customer's data center.
5. Organizations can connect their existing AWS tools, services, and data pipelines.

AWS says the infrastructure can use accelerators such as **AWS Trainium** and **NVIDIA GPUs**, alongside networking, storage, and other AWS services. The deployment is managed by AWS, rather than independently installed and maintained by the customer.

### Which Claude Models Are Supported?

Anthropic's product information lists access to **Claude Opus**, **Claude Sonnet**, and **Claude Haiku** models through AWS AI Factories. Access to **Claude Fable** models varies by geography. New models are expected to become available in an AI Factory when they launch in AWS Regions, subject to the applicable availability conditions.

For organizations already building applications with Amazon Bedrock, the use of familiar APIs and capabilities should make integration more straightforward. (For an overview of Anthropic's current model tiers, see our guide to [Claude Models in 2026](/news/claude-models-in-2026-fable-opus-sonnet-haiku).)

Read Anthropic's product information: [Run Claude on premises via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories).

---

## 2. Why On-Premises Claude Matters for Businesses

The biggest implication is not simply where Claude runs. It is the possibility of bringing advanced AI capabilities into environments where data location and infrastructure controls are important requirements.

![Enterprise data sovereignty across regulated industries](/images/claude-on-premises-aws-ai-factories/enterprise-data-sovereignty.svg)
*Figure 3: Regulated industries—including finance, legal, energy, and government—exploring on-premises Claude deployments.*

Several industries could benefit:

### Financial Services
Banks and financial institutions process confidential customer information, transaction records, and internal risk assessments. An on-premises deployment could support applications such as:
- Internal document analysis.
- Customer-service assistance.
- Financial research and reporting.
- Risk-management workflows.
- Internal knowledge assistants.

### Legal Services
Law firms handle confidential client communications, contracts, and sensitive case documents. Claude could help with document review, legal research, and internal knowledge management while supporting deployment requirements that keep inference within a firm's data center environment.

### Government and Public Services
Government organizations may operate under strict sovereignty, security, and procurement requirements. Dedicated infrastructure could provide another way to introduce AI into approved environments, depending on the applicable security and regulatory arrangements.

### Energy and Industrial Organizations
Companies working with proprietary engineering information, operational data, and critical infrastructure may also find this deployment model relevant.

> [!NOTE]
> On-premises deployment does not automatically make every AI workflow compliant. Organizations still need to assess their legal obligations, security configuration, access controls, and data-governance policies.

---

## 3. Claude Managed Agents for Amazon Bedrock Enters Preview

The second major announcement concerns AI agents.

Anthropic and AWS are introducing **Claude Managed Agents for Amazon Bedrock**, a service that allows developers to create agents capable of completing long-running, multi-step tasks.

Unlike a basic chatbot that responds to individual prompts, an agent can plan work, use tools, execute code, and continue working through a sequence of actions.

![Claude Managed Agents multi-step workflow and IAM security](/images/claude-on-premises-aws-ai-factories/claude-managed-agents-workflow.svg)
*Figure 4: Claude Managed Agents for Amazon Bedrock (Preview) combines multi-step task execution with AWS IAM governance.*

With Claude Managed Agents, developers define the agent and its capabilities. Claude can then:
- Plan how to approach a task.
- Write and execute code.
- Call authorized tools.
- Work through multi-step processes.
- Use memory stores to carry information between sessions.

The service combines Anthropic's agent framework with AWS infrastructure and governance controls.

### How Does It Handle Security and Permissions?

According to Amazon, Bedrock runs the agent and stores its memory and session history. The tools and code used by the agent remain in the customer's AWS account.

Access is governed through **AWS Identity and Access Management (IAM)**, allowing organizations to control what each agent can access. Amazon also says customer agent input and output data stays within AWS and that AWS operators cannot access session data under the described service architecture.

> [!IMPORTANT]
> **Preview Status:** Claude Managed Agents for Amazon Bedrock is currently available in **preview**. Businesses should review the current preview documentation and service limitations before relying on it for production-critical processes.

---

## 4. On-Premises Claude vs. Claude Managed Agents: What's the Difference?

These two announcements are related, but they solve different problems:

| Feature | AWS AI Factories | Claude Managed Agents |
| :--- | :--- | :--- |
| **Main purpose** | Run Claude inference inside a customer's data center | Build and operate AI agents |
| **Primary audience** | Enterprises with infrastructure and data-location requirements | Developers and organizations building agent workflows |
| **Main platform** | Amazon Bedrock on AWS AI Factories | Amazon Bedrock |
| **Infrastructure** | Dedicated infrastructure in the customer's data center | Managed AWS service |
| **Availability** | Available in approved geographies | Preview |
| **Main benefit** | Data residency and dedicated AI infrastructure | Managed multi-step agent execution |

In simple terms, **AWS AI Factories** concerns *where* Claude runs, while **Claude Managed Agents** concerns *how* developers build and operate agents. Organizations may find value in one or both, depending on their architecture and requirements.

---

## 5. Which Organizations Are Already Exploring the Technology?

Amazon's announcement identifies several organizations exploring the use of AWS AI Factories for Claude deployments:

- **Akbank:** The Turkish bank sees potential in customer-service and risk-management applications while considering local regulatory requirements.
- **Forlex:** The Brazilian legal technology company is exploring the approach for legal workflows involving confidential client information.
- **Petrobras:** The Brazilian energy company is evaluating the infrastructure in connection with high-performance computing and digital sovereignty requirements.

These examples demonstrate the range of industries interested in dedicated AI infrastructure. However, being identified as an organization exploring the technology should not be confused with a confirmed, fully deployed production implementation.

---

## 6. Does This Mean Claude Is Now an Open-Source or Self-Hosted Model?

**No.** This distinction is important.

On-premises deployment does not mean Anthropic has released Claude's model weights for businesses to download and install on their own servers.

The new offering is based on AWS AI Factories: **AWS deploys and operates the infrastructure**, and **Claude is accessed through Amazon Bedrock**. Organizations can keep inference within their own data center environment, but the model remains an Anthropic product delivered through AWS.

This is a **managed deployment model**, not an independently operated open-weight model.

---

## 7. What Does This Announcement Mean for Developers?

For developers, the announcement creates additional possibilities for enterprise AI architecture. Teams already using Amazon Bedrock may be able to build applications that combine Claude models, existing AWS services, and internal data pipelines.

Potential projects include:
- Internal AI assistants for employees.
- Document-processing systems.
- Enterprise research agents.
- Automated business workflows.
- Software-development assistants.
- Multi-step operational agents.

**Claude Code** and **Claude Cowork** are also mentioned as Anthropic products that can be configured to use Claude through Amazon Bedrock in AWS AI Factories. (If you are new to Anthropic's CLI coding agent, check out our [Complete Claude Code Tutorial for Beginners](/tutorials/claude-code-tutorial-for-beginners).)

For developers, the next step is to understand the available Bedrock APIs, deployment requirements, identity permissions, and preview limitations.

---

## What Happens Next?

The announcement points toward a broader enterprise AI trend: organizations increasingly want the capabilities of advanced AI models without giving up control over where their data is processed.

AWS AI Factories addresses the infrastructure and deployment side of that challenge. Claude Managed Agents addresses the development and operation of AI agents.

The practical impact will depend on availability, cost, deployment complexity, model access, and how well these services integrate with existing enterprise systems. For now, organizations interested in the offering should contact their AWS or Anthropic account teams and review the approved-geography requirements.

---

## Frequently Asked Questions (FAQ)

### Can Claude now run on-premises?
Yes. AWS AI Factories now supports Claude inference inside a customer's own data center through Amazon Bedrock. AWS deploys and operates the infrastructure.

### Can I download Claude and install it on my own server?
No. This announcement does not make Claude an open-source or independently self-hosted model. The offering uses AWS-managed infrastructure and Amazon Bedrock.

### What is AWS AI Factories?
AWS AI Factories provides dedicated, managed AI infrastructure deployed inside a customer's data center. It allows organizations to access AI services, including Claude, while keeping inference within that environment.

### What is Claude Managed Agents for Amazon Bedrock?
It is a managed service that allows developers to build agents using Anthropic's agent framework on AWS. It supports multi-step tasks, tool use, code execution, and memory across sessions. It is currently in preview.

### Which industries could benefit from on-premises Claude?
Financial services, legal services, government, energy, and other regulated industries may benefit from the deployment model, depending on their security and data-residency requirements.

### Is on-premises Claude available everywhere?
No. Anthropic states that Claude via AWS AI Factories is available in approved geographies. Interested organizations should contact their Anthropic account team to confirm eligibility.

---

## Final Thoughts

The AWS and Anthropic announcement is an important development for enterprise AI. By bringing Claude inference into customers' own data centers, AWS AI Factories offers another deployment option for organizations with strict data-location and infrastructure requirements.

Meanwhile, Claude Managed Agents for Amazon Bedrock extends the partnership into agent development, giving teams a managed way to build AI systems that can execute complex, multi-step tasks. The bigger story is that Claude is moving beyond conventional chatbot usage and becoming part of a broader enterprise AI infrastructure and automation ecosystem.

*Follow [Claudaily](/news) for the latest Claude AI news, practical tutorials, and developer updates.*
