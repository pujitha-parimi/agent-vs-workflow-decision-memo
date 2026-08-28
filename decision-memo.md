# Decision Memo: Employee Help Desk Automation

**Author:** Pujitha
**Date:** August 2026
**Topic:** Workflow vs. AI Agent Architecture Decision

---

## 1. Problem Description

Internal IT and HR help desks at mid-to-large companies handle a high volume of repetitive employee requests — password resets, software access requests, leave policy questions, VPN issues, and onboarding checklists. Human agents spend most of their time on tickets that follow predictable patterns, which drives up response time (often 24–48 hrs) and headcount cost. This matters because slow resolution directly hurts employee productivity, and the ticket categories are well-understood enough to automate — making this a strong candidate for either a workflow or an agent, and a good test of when to use which.

## 2. Recommended Solution

**Workflow**, with a narrow routing layer to an AI Agent for the minority of ambiguous or escalated cases.

## 3. Justification

| Dimension | Analysis |
|---|---|
| **Complexity** | Ticket types are finite, categorizable, and rule-based (reset password, request access, answer policy FAQ). This doesn't require autonomous multi-step reasoning — a fixed decision tree covers 80%+ of volume. |
| **Cost** | A workflow makes 1 (or zero) LLM calls per ticket for classification. An agent re-plans and re-evaluates at each step, multiplying token spend and cost-per-ticket for cases that don't need it. |
| **Reliability** | Workflows are deterministic: same input → same output, easy to test and audit. Agents can loop, hallucinate steps, or take unintended actions — unacceptable for something touching employee access. |
| **Latency** | Fixed-step workflows execute faster than an agent's dynamic planning loop. Employees expect near-instant resolution for routine requests like password resets. |
| **Scalability** | Workflow cost and latency scale linearly and predictably with ticket volume. Agent-based scaling is less predictable — more tickets can mean disproportionately more reasoning steps and cost. |
| **Operational Risk** | Autonomous agents making decisions on access provisioning or account changes introduce real security and compliance risk (e.g., an agent incorrectly granting elevated access). A workflow constrains what actions are even possible, which is the safer default for anything touching credentials or permissions. |

**Conclusion:** Use a workflow for routine, well-defined requests. Reserve agent autonomy only for the ambiguous tail of tickets that don't fit a known category — where flexibility outweighs the added cost/risk.

## 4. Architecture Pattern

**Routing.**

The system classifies each incoming ticket and routes it down one of two paths:
- **Known category** (password reset, access request, FAQ) → deterministic workflow, no agent involved.
- **Unclassifiable / escalated / multi-step** (e.g., "my access was revoked and I don't know why, and I also need my manager's approval re-triggered") → routed to an AI agent with tool access (ticketing system, HR database) to reason through the resolution.

Routing is the right pattern here because it lets the system get the cost/speed/reliability benefits of a workflow for the bulk of traffic, while still handling edge cases that a rigid workflow can't cover — without giving every ticket agent-level autonomy by default.

## 5. Success Metrics

- **Auto-resolution rate**: % of tickets closed without human intervention
- **Average resolution time**: routine tickets vs. escalated tickets
- **Cost per ticket**: workflow-handled vs. agent-handled
- **Escalation accuracy**: % of tickets correctly routed to the agent path (not mis-routed either direction)
- **Employee satisfaction score**: post-resolution survey rating
- **Error/incident rate**: number of incorrect actions taken (e.g., wrong access granted) — target: zero for security-sensitive actions
