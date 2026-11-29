---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report: MEET UP

### Event Information

| Item     | Details                                             |
| -------- | --------------------------------------------------- |
| Date     | October 24, 2026                                    |
| Time     | 09:00–12:00 (UTC+7)                                 |
| Location | Floor 26, Bitexco Financial Tower, Ho Chi Minh City |
| Role     | Attendee                                            |

### Purpose

Learn about AI agents, resource sharing, and security checks on AWS.

### Featured Speakers

- **Kiệt Trần** – AI Engineer, Revve AI.
- **Long Huỳnh** – DevSecOps, Styl Solution.
- **Thịnh Nguyễn** – Styl Solution.
- **Xuân An** – Leader, AWS Student Builder Group HCMUTE.
- **Khoa Kiều** – Tech Lead, ACB.
- **Nghi Danh** – AWS Community Builder.

### Sessions

#### Session 1: Hear, Think, Speak – Vietnamese Voice AI

- The demo AI called a Cloud Engineer candidate for a three-minute Vietnamese interview, then produced a transcript, summary, and score.
- Flow: greeting → experience → two technical questions → candidate questions → goodbye.
- The STT → LLM → TTS pipeline needs good Vietnamese handling, interruption support, low latency, and content checks before speech output.

#### Session 2: AWS Resource Access Manager

- Share subnets, Transit Gateways, and Resolver rules across accounts to reuse infrastructure.
- The owner manages the resources; RAM permissions, IAM, and SCPs control access.
- Useful for enterprises with multiple teams/accounts and centralized network management.

#### Session 3: AWS Continuum / Security Agent

- Review designs, Terraform/code, and GitHub/GitLab PRs/MRs; comment on affected lines and suggest patches.
- Pentest SIT/UAT with test credentials, check exploit chains, and return attack graphs and evidence. Retest after fixing issues.
- Account for login flows, business context, and task-hour usage.

#### Session 4: Amazon Bedrock AgentCore

- Runtime supports session-isolated MicroVMs, runtime versions, and DEV/PROD endpoints.
- Memory stores interaction history (STM) and extracts long-term information (LTM) in the background for reuse across sessions.
- Strategies include Summary, User Preferences, Semantic facts, and Episodic records of how tasks were handled.

#### Session 5: Kiro Crew

- Agents support code reviews and system checks around the clock. The demo collected job-market data and created charts as Artifacts in chat.
- Auto Compact condenses context; Break down context shows token usage by component. Old memories need cleanup to control usage.
- Limit permissions to prevent unauthorized infrastructure deletion or exposure of secrets/credentials.

### Takeaways

- **Voice AI needs more than a good model:** the STT → LLM → TTS pipeline must handle Vietnamese, interruptions, and latency well, and check content before it is spoken.
- **Share infrastructure with control:** AWS RAM lets multiple accounts reuse subnets and Transit Gateways without recreating them, but access still has to be governed through RAM permissions, IAM, and SCPs.
- **Security belongs in the development process:** review code and PRs and run pentests early in SIT/UAT; after a fix, retest instead of assuming it is done.
- **Manage context and memory:** separate short-term and long-term memory, condense context, and clean up old memories so the agent keeps the right information without wasting tokens.
- **Limit agent permissions:** grant only the permissions needed, check outputs, and never let an agent delete infrastructure or expose secrets and credentials on its own.

### My Impressions

I found this MEET UP very interesting because the content ranged from AI to networking and security, which showed me many different areas of AWS. The Vietnamese AI interview demo impressed me the most, since I did not expect AI to hold such a natural conversation and score a candidate like that. My favourite part was the Kiro Crew Q&A, because the speakers went straight to practical issues such as tokens, memory, and agent permissions — exactly the questions I ran into while building AI features for our team project. After this session I understand better that building an agent is not just about making it work, but also about keeping cost and safety under control. I am grateful to the speakers for taking the time to share such useful knowledge.

---

![Checked in at the event](/images/4-EventParticipated/4.3-Event3/check-in.png)

_Checked in at the event_
