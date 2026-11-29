---
title: "Event 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Event Report: MEET UP

### Event Information

| Item     | Details                                             |
| -------- | --------------------------------------------------- |
| Date     | November 14, 2026                                   |
| Time     | 09:00–12:00 (UTC+7)                                 |
| Location | Floor 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role     | Attendee                                            |

### Purpose

Learn what it takes to move an AI prototype into production, and how Amazon Bedrock AgentCore helps run agents securely and at scale.

### Featured Speakers

- **Trần Phương Huyền** – AI Engineer Fresher, FPT Software.
- **Nguyễn Lâm Anh** – AI Engineer, FCAJ.
- **Huỳnh An Khương** – AI Engineer, FPT Software.
- **Nguyễn Quốc Bảo** – Cloud Engineer, AWS First Cloud AI Journey.
- **Khang Dương** – FCAJ member.

### Sessions

#### Session 1: From Prototype to Production – Secure, Reliable, Scalable Enterprise AI on the Cloud (Khang Dương)

- A restaurant analogy ran through the talk: a prototype is a home kitchen, enterprise AI is a restaurant chain, and the cloud is the central kitchen.
- Academic AI optimizes accuracy on a clean, fixed dataset; enterprise AI must deliver business value on real, changing data for millions of users, 24/7.
- A real AI system needs more than a model: data pipeline, monitoring, and four pillars – security (KMS, IAM, Guardrails), elastic scalability (Lambda, Auto Scaling, Load Balancer), reliability (health checks, retry, failover, alarms), and cost (pay-per-use, right-sizing, caching).
- Use AI wisely: a large model orchestrates while small, cheap models handle simple tasks, and repeated questions are cached.

#### Session 2: Enterprise Challenges and Amazon Bedrock AgentCore (Nguyễn Lâm Anh)

- Prototypes struggle in production because every team rebuilds the same agent setup; the Duolingo case shows why a shared agent platform matters.
- Strands Agents SDK builds the agent inside the application (model + tools, e.g. an order lookup tool); AgentCore Runtime runs it with managed compute, isolated sessions, and scaling.
- AgentCore handles the runtime, while the team still owns business rules, data, tools, and testing.
- AgentCore map: Runtime, Identity, Gateway, Memory, and Observability.

#### Session 3: From Prototype to Production – Case Studies (Trần Phương Huyền)

- Three challenges for agents in production: security & scalability, integration & context, observability & evaluation.
- Cox Automotive standardized on AgentCore (Runtime, Identity, Guardrails, Memory, Observability): 17 agent solutions in production from 57 ideas, and fleet repair estimates reduced from 8–48 hours to about 30 minutes.
- Mobileye used a hybrid design – on-premises tickets with a cloud support agent calling live data through MCP – and automated 66% of tickets with a 98% success rate.
- Agents do not throw errors, so every run must be traced and graded (code checks, LLM-as-a-judge, red teaming); set targets before building.

#### Session 4: The Core of Agent – AgentCore Components (Nguyễn Quốc Bảo & Huỳnh An Khương)

- **Identity:** inbound auth checks the user calling the agent, outbound auth checks the agent accessing resources on the user's behalf; the Workload Access Token carries both the agent and user identities.
- **Gateway:** turns APIs and tools into MCP tools, with tool search, fine-grained access control, and private connectivity, so agents do not need one integration per tool.
- **Memory:** short-term memory stores raw interactions; long-term memory extracts preferences, summaries, and episodes into a vector store, segmented by namespace and encrypted.
- **Observability:** OpenTelemetry-compatible traces of tokens, tool calls, and LLM calls, integrated with CloudWatch.
- Applied to a real application: multi-agent patterns with Strands (routing, sequential, parallel, evaluator–optimizer), the ReAct loop, RAG, human-in-the-loop approval, and Langfuse for tracing.

### Takeaways

- A working demo is only the start; security, scaling, reliability, and cost need to be planned from day one.
- Agents are only useful when they can reach real systems and data, with clear permissions for what they can touch.
- Log and evaluate every agent run, and set a target before building, because agents fail quietly instead of throwing errors.

### My Impressions

I felt happy and grateful that the speakers took the time and effort to share such useful knowledge, which will be important later on. When I get the chance to work at large corporations and enterprises and get hands-on with big projects, I will not feel as lost, because I have already learned and heard about these topics. I was impressed by the huge amount of new knowledge, which was also genuinely interesting and answered many of my questions as someone just taking my first steps with Cloud and AWS.

---

![Checked in at the event](/images/4-EventParticipated/4.5-Event5/check-in.webp)

_Checked in at the event_
