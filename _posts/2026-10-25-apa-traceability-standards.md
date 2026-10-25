---
layout: post
title: "OTLP, W3C Trace Context and XES/OCEL: Why Agentic Process Automation Needs All Three"
date: 2026-10-25
tags: [Agentic Process Automation]
---

*[Deutsche Version]({{ '/de/apa-traceability-standards.html' | relative_url }})*

In my [master's thesis]({{ '/2026/05/01/Masterarbeit-Agentic-Process-Automation.html' | relative_url }}) I compare Agentic Process Automation (APA) platforms. One criterion is traceability: can you reconstruct what a run did across process, agent, model, tool and human steps? I assess it with a checklist of 32 items, and three of them are about open standards. This post explains what each standard does and why an APA platform needs it.

## Overview

The three standards are not alternatives. Each covers a different layer, and an APA platform needs all three for complete traceability.

- **W3C Trace Context** works *between* services at runtime. It passes one trace ID along every call, so process engine, agents and tools stay connected.
- **OpenTelemetry/OTLP** works *after* each step. It sends the technical record of what happened (spans, metrics, logs) to an observability backend.
- **XES and OCEL 2.0** work at the *business* level. They export the process history as an event log that process mining tools can analyse.

In short: Trace Context keeps the thread intact, OTLP delivers the technical trace, and XES/OCEL deliver the business view of the same run.

## Comparison at a glance

OTLP and Trace Context are both stable and widely implemented; the open point is the GenAI vocabulary on top of OTLP, which is still in Development.

| Aspect | OpenTelemetry / OTLP | W3C Trace Context | XES / OCEL 2.0 |
|---|---|---|---|
| Question it answers | What happened technically in each step, and how long did it take? | Which calls belong to the same run? | How did the business process run across many cases? |
| Layer | Technical telemetry export | Context propagation between services | Business event log |
| Maintained by | OpenTelemetry project (CNCF) | W3C Distributed Tracing Working Group | XES: IEEE · OCEL: RWTH Aachen (PADS) |
| Status | OTLP stable for traces, metrics and logs; GenAI semantic conventions still Development | W3C Recommendation since 23 Nov 2021 | XES: IEEE 1849-2023, active · OCEL 2.0: specification of Oct 2023 |
| What it carries | Spans, metrics and logs with attributes (model, tokens, tool, status, duration) | `traceparent` (version, 16-byte trace-id, 8-byte parent-id, flags) and `tracestate` (up to 32 vendor entries) | Events with case ID, activity, timestamp, lifecycle; OCEL links one event to several objects |
| Format / transport | Protobuf over gRPC or HTTP (JSON also possible) | HTTP headers | XES: XML · OCEL 2.0: XML, JSON or SQLite |
| Typical consumer | Jaeger, Grafana Tempo, Datadog, usually via the OTel Collector | Every service in the call chain | Process mining tools such as ProM or PM4Py |
| When it acts | Continuously, as each step finishes | At every call across a system boundary | After runs, as an export for analysis |

## OpenTelemetry / OTLP

OTLP lets an APA platform send its agent traces into the observability stack a company already runs, instead of keeping them inside the vendor's own viewer.

**What it is.** OpenTelemetry is a vendor-neutral observability framework. OTLP is its protocol for sending traces, metrics and logs to a collector or backend ([status](https://opentelemetry.io/docs/specs/status/)). The [GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai) add standard attribute names for model calls, agent invocations and tool executions on top; they now live in their own repository and are still in Development.

**Why an APA platform needs it**

- **One place for operations.** IT operations already monitor ERP, middleware and APIs in their own tools. Agent runs arriving there can be read next to the rest of the landscape, e.g. a slow agent step caused by an overloaded ERP API.
- **Comparable traces.** With the GenAI conventions, a model or tool call carries the same attribute names whichever platform produced it. That makes multi-vendor setups and platform comparisons possible.
- **Retention outside the vendor.** The company decides where traces are stored and for how long, which supports the logging duty of Art. 12 AI Act independently of the vendor's retention limits.
- **Central masking.** Redaction rules for secrets and sensitive content can be applied once in the OTel Collector for every source.

**Without it,** traces stay in a proprietary viewer, and correlating them with other systems needs custom exports and mapping.

## W3C Trace Context

Trace Context keeps one APA run as one trace even when it crosses process engine, agent runtime, model gateway and external APIs from different vendors.

**What it is.** A [W3C standard](https://www.w3.org/TR/trace-context/) for two HTTP headers. `traceparent` carries the trace ID shared by the whole run and the ID of the calling step. `tracestate` carries optional vendor-specific entries. Each service reads the header, records its own step under the same trace ID and passes it on. OpenTelemetry uses this format for propagation, and the OTel MCP conventions apply it across MCP client and server calls.

**Why an APA platform needs it**

- **APA runs are distributed by nature.** One case typically passes through a process engine, one or more agents, model APIs, tool or MCP servers and back-end systems, often from different vendors.
- **Without a shared ID the chain breaks.** Each component then produces its own isolated trace, and end-to-end correlation only works inside the platform's own boundary.
- **Root cause across systems.** When an agent decision was wrong, the trace shows which tool result or external response fed into it, even if that tool runs elsewhere.
- **Link from business case to technical trace.** If the process instance stores the trace ID, an auditor can jump from a case in the process log to its full technical trace.

**Limits.** The headers must not carry personal or sensitive data; they exist only for correlation. The standard is defined for HTTP, so queues and human tasks that wait for days need the context stored and restored explicitly by the platform.

## XES and OCEL 2.0

XES and OCEL turn agent runs into business event logs, so process owners can see how the automated process behaves across thousands of cases, not just what one run did.

**What they are.** [XES (IEEE 1849-2023)](https://xes-standard.org/) is an XML format for case-centric event logs: every event belongs to exactly one case and has an activity, a timestamp and a lifecycle state. [OCEL 2.0](https://arxiv.org/abs/2403.01975) is object-centric: one event can relate to several business objects, objects can relate to each other, and their attributes can change over time. It is exchanged as XML, JSON or SQLite.

**Why an APA platform needs them**

- **Process discovery.** Agents choose the path at runtime, so the real flow can differ from the BPMN model. Mining the log shows which variants actually occur and how often.
- **Conformance checking.** Comparing the log with the model reveals skipped approvals or unexpected loops. That is a governance question, not a technical one.
- **Human–agent split.** The log shows how often agents escalate to a human task, how long cases wait there and how often people override the agent.
- **Several objects per step.** Agentic processes often touch an invoice, its purchase order and the supplier in one step. OCEL keeps these links instead of forcing everything onto one artificial case ID.
- **Tool independence.** A standard export works with any process mining tool, without a vendor-specific connector.

**Not the same as a trace.** OTLP spans are fine-grained and technical (a model call, an HTTP request). Process mining needs business activities such as "Invoice checked" or "Approval requested". The platform has to map one to the other; a raw trace dump is not an event log.

## Worked example: one APA run

![One APA run across process engine, invoice agent, model API and ERP tool: Trace Context links every call, OTLP sends spans to the observability backend and the process engine exports the history as XES or OCEL to process mining]({{ '/assets/img/apa-traceability/one-apa-run-en.png' | relative_url }})

Every call carries the same trace ID, so the observability backend sees one connected trace. The process engine separately exports the business history, and storing the trace ID on the case links the two views.

## What this means when comparing platforms

When comparing platforms, the useful test is not just "supported?" but "native, and across which boundary?". The table separates a clear fulfilment from the partial cases you are likely to meet.

| Standard | Clearly met | Typical partial case |
|---|---|---|
| OTLP | Traces are exported natively via OTLP to any endpoint the customer configures | Export only to the vendor's own cloud, or only through a third-party plugin |
| W3C Trace Context | An incoming `traceparent` is honoured and forwarded on outgoing tool and API calls | Trace ID exists only inside the platform; outgoing calls start a new trace |
| Process event export | Process history is exported directly as XES or OCEL | Only CSV or JSON export that has to be converted by hand |

My checklist scores each item as met or not met, so these partial cases need an explicit rule. A platform can also be strong on OTLP and Trace Context but weak on process event export, or the reverse: technical and business traceability are separate capabilities.

## Sources

- [OpenTelemetry Specification Status Summary](https://opentelemetry.io/docs/specs/status/): OTLP status for traces, metrics and logs
- [OpenTelemetry GenAI semantic conventions repository](https://github.com/open-telemetry/semantic-conventions-genai): new home of the GenAI conventions
- [OpenTelemetry docs: GenAI conventions moved](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans): notice of the move out of the core conventions
- [TrueFoundry: OpenTelemetry GenAI Conventions](https://www.truefoundry.com/blog/opentelemetry-genai-semantic-conventions): Development status, agent and MCP conventions (vendor blog, Aug 2026)
- [W3C Trace Context Recommendation](https://www.w3.org/TR/trace-context/): header format, privacy rules, HTTP scope
- [IEEE 1849-2023 XES Standard](https://xes-standard.org/): XML schema, publication and supersession of 1849-2016
- [OCEL 2.0 Specification (arXiv)](https://arxiv.org/abs/2403.01975): object-centric model and exchange formats
