# DiscoveryOne: AI Product Discovery and Planning Assistant

## 1. Introduction

Small technology consulting teams spend time turning interview notes and business problems into proposals. When teams use different methods to prioritize features, it can be difficult to explain why they chose one feature over another.

The goal was to turn the supplied business requirement into one product plan that a small team could understand, review and afford. The notebook produced **DiscoveryOne**, a proposed one-page workspace that connects problems, users, ideas, priorities and proposals. The working application is the AI planning assistant. DiscoveryOne itself is a product proposal.

**Result:** The assistant completed all four stages. The proposal passed its first AI review with 88/100. LangGraph and the Microsoft-style review workflow tied at 90/100. I recommend LangGraph to coordinate the planning process because it keeps the plan available across steps and decides when a revision is needed.

## 2. Implementation overview

### Discovery with LangChain

The agent selected two tools to identify time-consuming activities and extract decision criteria from the original brief. A prompt chain drafted the concept. A second chain used Pydantic to require a product name, two personas and five prioritized features. The notebook also checked for duplicate roles and features before starting the planning workflow.

### Planning with LangGraph

Eight nodes analyze requirements, prioritize features, assess feasibility, build the roadmap, write the proposal, review it, revise it when needed and finalize the plan. Each node reads or updates the same planning record. Feature IDs connect the priority, feasibility and roadmap tables.

A score of 80 or higher sends the proposal to finalization. A lower score triggers another draft and review, up to two revisions. If the score is still below 80, the workflow stops and flags the proposal for human review. The live run needed no revisions. Three separate routing tests checked approval, revision and the revision limit. All passed.

### Collaboration with Google ADK and a Microsoft-style handoff

Google ADK ran three specialists in parallel. The initial LiteLLM connection returned HTTP 404 through the lab gateway. A custom adapter allowed the ADK agents to reuse the Azure OpenAI connection that had worked for discovery and planning.

The product reviewer received the plan and all three specialist responses. The final strategist then received the plan and the review. This Microsoft-style sequential handoff used Azure chat chains rather than the Microsoft SDK.

### Comparison method

The notebook measured output availability, word count and keyword matches for users, pain points, features, priorities, cost, delivery, risk and metrics. Each implementation could earn 20 points for output, up to 40 for concept coverage and 10 each for structured validation, carried context, explicit review and multiple agent roles. Word count earned no points.

## 3. Results

### Product discovery

The **product lead or engagement manager** needs faster stakeholder agreement and a record of decisions. The **researcher or consultant** needs a consistent way to turn interview notes into evidence for feature choices. DiscoveryOne links that evidence to the proposal so both roles can explain what was prioritized and why.

### Product plan

| Phase and estimate | Features and priority | Main risk and response |
|---|---|---|
| 1. Core workflow, 4 to 6 weeks | Guided Problem Canvas and User Mapping + Interview Synthesis (high) | Rigid forms or inconsistent notes could discourage use. Offer editable templates and keep required fields short. |
| 2. Ideas and decisions, 2 to 3 weeks | Idea Bank with Evidence Links and Prioritization Engine + Decision Log (medium) | Teams may ignore complex scoring. Show the reasons behind each score and link ideas to evidence. |
| 3. Proposal export, 1 week | One-Click Proposal Export (low) | Exported proposals could lose the rationale. Provide a preview and editable templates. |

The original roadmap estimated **7 to 10 weeks** before contingency. The proposal estimated $45,000 to $80,000 for delivery across all phases and $3,000 to $8,000 for a smaller prototype. These are model estimates. The brief specifies affordability but gives no budget, so the full build still needs a cost check.

The AI reviewer awarded 18/20 for user fit, 17/20 for affordable scope, 17/20 for risk control, 18/20 for roadmap alignment and 18/20 for measurable outcomes. The review highlighted optimistic timelines and the need to establish baseline measures.

### What the five agents contributed

| Agent | Contribution |
|---|---|
| Product analyst | Proposed a short prototype and three pilot projects to test adoption assumptions. |
| Solution designer | Connected the one-page interface to stored interview evidence, decision history and export previews. |
| Product manager | Prioritized the canvas and user mapping. Deferred heavy automation and complex integrations. |
| Product reviewer | Flagged optimistic estimates, unclear evidence rules and missing measurement of time to first proposal. |
| Final strategist | Recommended baseline measurement, phase-specific acceptance criteria and a 20% to 30% contingency for time and cost. |

All five agents completed. One practical change was to make further development depend on pilot results. For example, the strategist proposed checking whether 80% of pilot users can complete the workflow during a 60-minute workshop before expanding the product.

### Framework comparison

| Rank | Implementation | Output produced | Words | Concept coverage | Score |
|---|---|---|---:|---:|---:|
| 1 | LangGraph | Yes | 1,413 | 100% | 90/100 |
| 1 | Microsoft-style serial review | Yes | 297 | 100% | 90/100 |
| 3 | Google ADK | Yes | 485 | 100% | 80/100 |
| 4 | LangChain | Yes | 176 | 37.5% | 55/100 |

LangGraph and the serial review tied on score and coverage. The notebook lists equal results alphabetically. My recommendation is based on the work each performed: LangGraph coordinated the full plan and its review decisions, while the serial workflow refined a plan that already existed. LangChain had the narrower discovery role, which helps explain its lower coverage.

### Best practices and internal score

Six of eight checks passed (75%): external configuration, tool execution, validated discovery, bounded review, agent status tracking and output evidence for all four implementations. The run did not include an independent human evaluation or repeated benchmarks.

The internal score was **85.25/100**: 50% of the proposal score (88), 25% of best-practice coverage (75) and 25% of the highest framework score (90). This is a project self-assessment.

## 4. Conclusion

I would use **LangGraph** to coordinate the process, LangChain for structured discovery, Google ADK for specialist opinions and the serial handoff for a final review. A useful lesson was that a proposal can pass an automated review and still need a human decision about cost and timing.

The comparison used one brief and one deployment. Each implementation handled a different task. Keyword matches can miss synonyms or count a mention without measuring the quality of the advice. The scores describe this run and cannot establish which framework is generally best.

I would start with the smaller prototype, agree on a budget and measure current proposal preparation time. A three-project pilot could then test whether the team saves time and records better evidence for decisions. An independent reviewer and repeated runs would help check whether the results are consistent.

Supporting evidence: [executed notebook](Studio.ipynb) and [task screenshots](screenshots/).
