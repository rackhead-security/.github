# RackHead Security

**Open-source research & tooling for AI-agent security.**

RackHead Security tracks real-world risks in AI systems and agentic workflows, explains them clearly, and builds defensive tools in public.

We focus on practical security problems around LLMs, AI agents, tool use, memory, retrieval, multi-agent systems, prompt injection, data boundaries, monitoring, and secure deployment patterns.

## Mission

Help builders understand where agentic AI systems fail, document the risks with clear sources, and publish small defensive tools that make secure design easier to practice.

## What we track

- Prompt injection and indirect prompt injection
- Tool-use and agent workflow vulnerabilities
- Data exfiltration risks in LLM applications
- Agent memory and context poisoning
- Multi-agent trust and coordination failures
- AI supply-chain and dependency risks
- Privacy and governance issues in AI systems
- Defensive evaluation and monitoring methods

## What we build

- Security checklists and threat modeling templates
- Safe prompt injection playgrounds
- Agent workflow evaluators
- Policy-as-code examples
- Incident tracking and research notes
- Defensive prototypes for AI-agent security

## Current focus areas

1. Practical threat modeling for tool-using agents
2. Safe examples of prompt injection and tool-output poisoning
3. Checklists for RAG, memory, and MCP-like tool integrations
4. Lightweight evaluation and monitoring patterns
5. Public research notes mapped to OWASP, MITRE ATLAS, and NIST guidance

## Repositories

- [agent-security-checklist](https://github.com/rackhead-security/agent-security-checklist) - practical checklists and review templates for AI agent workflows.
- [prompt-injection-playground](https://github.com/rackhead-security/prompt-injection-playground) - safe toy examples for understanding prompt injection in controlled settings.
- [agent-threat-models](https://github.com/rackhead-security/agent-threat-models) - reusable threat models for LLM apps, RAG systems, memory-enabled agents, and multi-agent workflows.
- [ai-security-research-notes](https://github.com/rackhead-security/ai-security-research-notes) - public notes on papers, incidents, frameworks, and practical lessons.
- [agent-workflow-evaluator](https://github.com/rackhead-security/agent-workflow-evaluator) - early design skeleton for evaluating risky patterns in agent workflows.

## Responsible security note

This project is defensive and educational. We do not publish exploit code against real systems, credential theft techniques, malware, stealth tooling, or instructions for unauthorized access.

Examples are synthetic by default. When discussing real incidents, we prioritize public sources, clear limitations, and practical defensive lessons.

## Contributing

Contributions are welcome, especially:

- documentation improvements;
- safe examples;
- research notes;
- checklists;
- toy benchmarks;
- defensive tooling;
- issue triage.

Please keep contributions defensive, reproducible, and respectful of responsible disclosure norms.

## Project status

RackHead Security is an early-stage open-source project. We are building in public, starting small, and focusing on useful defensive tools and clear technical writing.

## Contact

Project contact channels are not finalized yet. For now, use GitHub issues for repository-specific discussion.
