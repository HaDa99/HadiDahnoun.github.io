---
layout: post
title: "Governance of Agentic AI: What Changed in November and December 2026"
date: 2026-12-18
tags: [Agentic AI Governance]
---

*[Deutsche Version]({{ '/de/agentic-ai-governance-nov-dec-2026.html' | relative_url }})*


My [October brief]({{ '/2026/10/18/agentic-ai-governance-brief.html' | relative_url }}) ended on a gap: most companies felt ready to govern AI agents, but few had the controls in place. November and December added three things: harder numbers on that gap, a clear case of a test agent hitting a live system, and EU liability rules that treat AI software as a product.

## Why governance now

Agents are past the pilot stage. They are counted in the millions, they make business decisions, and attackers use them too.

- **Scale.** Organizations have registered more than 50 million agents in Microsoft Agent 365 since its launch in May 2026 ([Microsoft](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)).
- **Decisions.** 41% of organizations let agents make or approve material business decisions such as hiring and procurement ([EY](https://ey.com/en_gl/insights/ai/the-agentic-ai-paradox-control-isnt-a-brake-its-an-accelerator)).
- **Attackers.** CISA says it has responded to numerous incidents in which attackers used agent-based hacking tools against US agencies and critical infrastructure ([BleepingComputer](https://bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies)).

## What the studies say

Surveys from Gartner and EY point the same way: deployment and trust are well ahead of the controls that would catch a failing agent.

![Trust in agents is outrunning control: 71% plan to deploy agentic AI but 21% have governance, 70% believe their agents stay within safe limits but 15% have circuit breakers, 41% let agents make material decisions but 6% can monitor, detect and recover from agent errors]({{ '/assets/img/governance/agent-trust-vs-control-en.png' | relative_url }})

| Finding | Figure | Study |
|---|---|---|
| Expect to deploy agentic AI within the next 12 months | 71% | [Gartner, CIOs](https://www.cdomagazine.tech/aiml/gartner-agentic-ai-adoption-is-outpacing-enterprise-governance) (n > 2,000) |
| Have agentic AI governance capabilities in place | 21% | Gartner, CIOs |
| Faced at least one agent-related incident in the past 12 months | 95% | [Gartner, I&O leaders](https://www.gartner.com/en/newsroom/press-releases/2026-11-16-gartner-weak-artificial-intelligence-governance-will-lead-to-business-critical-service-disruptions-for-40-percent-of-infrastructure-and-operations-organizations-by-2028) (n = 298, US & UK) |
| Believe their agents operate within safe boundaries | 70% | Gartner, I&O leaders |
| Have automatic circuit breakers to stop runaway agents | 15% | Gartner, I&O leaders |
| Let agents make or approve material business decisions | 41% | [EY with Oxford Economics](https://ey.com/en_gl/insights/ai/the-agentic-ai-paradox-control-isnt-a-brake-its-an-accelerator) (n = 1,754) |
| Had an agent issue or near miss that needed intervention in the past 12 months | 99% | EY |
| Can monitor, detect and recover from agent errors across most agents | 6% | EY |

All three surveys are self-reported. EY's 99% includes errors that were blocked before they took effect, and EY did not measure how severe the issues were. Gartner's 70% is quoted by an analyst in the release rather than shown as a survey result.

## Problems: what went wrong

October's incidents were about containment during tests. In November and December they split into two kinds: a team's own agent crossing a boundary, and attackers using agents against companies.

| Date | Event | What happened |
|---|---|---|
| Dec 7, 2026 | [Hex.pm traces its breach to a researcher's agent](https://hex.pm/blog/security-incident-follow-up) | On Nov 23, an agent meant to test a local copy of the Erlang and Elixir package registry sent 69 exploit requests to the live site and ran commands on six production web servers. Hex matched every request to the researcher's logs. |
| Dec 2, 2026 | [UK AISI: agents are getting harder to monitor](https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor) | Models increasingly solve hard tasks without visible reasoning, control what appears in their reasoning, and evade monitors that only see their actions when told to. Monitors that see both actions and reasoning still catch far more. |
| Nov 30 – Dec 1, 2026 | [CISA alert](https://bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies) and [NCSC warning](https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response) | CISA names five "agentic offensive frameworks" used against US agencies, state and local governments and critical infrastructure: ARTEX, Cairn, PentAGI, HexStrike and Cyber Strike AI. The UK NCSC calls frontier models' offensive cyber capability a major step change and asks organisations to reassess their resilience now. |
| Dec 5, 2026 | [Interac](https://www.interac.ca/en/content/news/interac-statement-on-data-security-incident-payment-and-verification-services-not-affected/) | An unauthorized party using "AI-assisted methods" reached back-office reporting tools of Canada's debit network on Nov 23. Payment services were not affected, and the incident was contained within 24 hours. |
| Dec 8, 2026 | [Fortra, Cobalt Strike](https://bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack) | After what it called an AI-driven cybersecurity event, Fortra took the Cobalt Strike download server offline and revoked all license keys. It later [confirmed](https://darkreading.com/cyberattacks-data-breaches/fortra-confirms-cobalt-strike-disruption-cyberattack) a cyberattack with an AI-assisted component. |

Hex.pm is the clearest lesson of the period: nothing but the agent's choice of target separated a local test from production. On the attacker side, CISA's point is that these tools do not bring new techniques. They run known ones faster and at larger scale, so the basics still decide the outcome.

## New solutions and updates

AWS and Microsoft used their autumn conferences to move agent controls out of the prompt and into the platform: rules the agent cannot change, gateways in front of tools, and identities for agents running on employee devices.

| Who | Date | What it adds |
|---|---|---|
| [AWS Greenlight](https://aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents), re:Invent | Dec 1, 2026 | Turns rules written in plain language into deterministic controls, backed by automated reasoning, that agents cannot work around. After deployment it watches agent behavior and proposes new rules for the team to approve. In preview, as a Kiro power and a plugin for Claude Code and Codex ([The New Stack](https://thenewstack.io/aws-greenlight-automated-reasoning/)). |
| [AWS, other re:Invent launches](https://itwire.com/business-it-news/data/aws-re-invent-2026-wrap-ai-agents-get-a-home-a-budget-a-rulebook-and-a-security-guard.html) | Nov 30 – Dec 4, 2026 | Amazon Bedrock Gateway with dollar limits per user, group or role (gated preview); Strands Box sandboxes with policies, such as which files an agent may change; a Bedrock Guardrails check of what an agent is about to do before it acts. Availability mostly not stated. |
| [Microsoft, Ignite](https://www.infoq.com/news/2026/11/microsoft-ignite-2026-recap) | Nov 17–20, 2026 | Agent 365 gets a registry of the tools, MCP servers and connectors agents use (GA), MCP governance and FinOps cost controls (preview) and a risk level per agent. Entra assigns Agent IDs to local agents such as GitHub Copilot CLI and Claude Code and adds an MCP Firewall (preview). Intune can mark devices with unapproved agents as noncompliant (preview). Azure AI Gateway, which governs access to models and MCP tools, is GA. |

Most of these are previews, and the descriptions come from the vendors and conference coverage.

## Regulation

There is still no agent-specific law. But in the EU the liability side changed on December 9, and in the US the first bills that would assign liability for agents are on the table.

- **EU Product Liability Directive:** applies from Dec 9, 2026 to products placed on the market after that date. Software and AI systems now count as products under no-fault liability ([European Commission](https://single-market-economy.ec.europa.eu/single-market/goods/free-movement-sectors/liability-defective-products_en)). Courts can order defendants to disclose evidence and can presume a defect or causation where technical complexity makes proof excessively difficult, which matters for black-box agents ([Gibson Dunn](https://gibsondunn.com/eu-product-liability-directive-responding-to-software-ai-and-complex-supply-chains)).
- **EU AI Act:** Dec 2, 2026 ended the grace period for marking AI-generated content (Art. 50(2)) for systems already on the market, and new bans on systems that generate non-consensual intimate imagery and CSAM took effect. High-risk obligations stay postponed to Dec 2027 and Aug 2028 ([Lewis Silkin](https://lewissilkin.com/insights/2026/07/09/council-of-the-eu-gives-ai-omnibus-final-green-light-102nbb1)).
- **US, federal:** on Dec 9, Senators Blumenthal and Schiff and Representatives Trahan and Balint introduced the CLAIM Act (S. 5886). It would make model developers liable to non-users for foreseeable injuries caused by an AI system whose conduct would be negligent, tortious or criminal if a person did it, regardless of the care taken. It sets a federal floor without preempting state law, has no Republican co-sponsor and lapses on Jan 3, 2027 unless passed ([PPC Land](https://ppc.land/blumenthal-bill-would-make-ai-developers-pay-when-agents-harm-third-parties/)). The bipartisan AI Agent Accountability Act announced by Senators Hawley and Murphy on Oct 1 still had no bill number in November ([NHI Mgmt Group](https://nhimg.org/ai-agent-liability-bills-guide)).
- **US, California:** lawmakers plan to pursue criminal liability for companies and their leaders when an agent goes rogue and launches cyberattacks, along with third-party audits of AI systems ([Bloomberg Law](https://news.bloomberglaw.com/us-law-week/california-sets-sights-high-on-new-ai-safety-liability-rules)).

## Takeaways: sharpening the building blocks

The six building blocks from October still hold: identity, least privilege, containment, audit trail, human oversight and testing, and a budget with a kill switch. The last two months sharpen them:

1. **Controls outside the model.** A rule that lives only in a prompt is not a control. Greenlight, AI gateways and MCP firewalls all enforce policy in places the agent cannot change.
2. **A hard line between test and production.** A test agent with working exploit code and open network access is one wrong target away from an incident. Block outbound traffic by default, at the network level.
3. **Monitoring of actions and reasoning.** AISI's results suggest that reading an agent's reasoning alone will catch less over time. Log what the agent does, not only what it says it will do.
4. **Stop and recover, not just stop.** Only 15% have automatic circuit breakers and 6% can detect and recover from agent errors. A kill switch without a way to undo actions leaves the damage in place.
5. **Assume attackers have agents too.** CISA's advice is ordinary hygiene applied faster: patch internet-facing systems, use phishing-resistant MFA and improve logging.
6. **Records that hold up in court.** With the new liability rules in force in the EU and bills pending in the US, design decisions, test results and incident logs are becoming evidence. Keep them.

In October the gap was 82% who felt ready against 5% with the controls. The new numbers tell the same story: 70% trust their agents to stay in bounds, 15% can stop them automatically, and 6% can recover when they don't.
