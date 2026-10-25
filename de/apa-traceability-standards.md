---
layout: post
title: "OTLP, W3C Trace Context und XES/OCEL: Warum Agentic Process Automation alle drei braucht"
date: 2026-10-25
lang: de
permalink: /de/apa-traceability-standards.html
---

*[English version]({{ '/2026/10/25/apa-traceability-standards.html' | relative_url }})*

In meiner [Masterarbeit]({{ '/2026/05/01/Masterarbeit-Agentic-Process-Automation.html' | relative_url }}) vergleiche ich Plattformen für Agentic Process Automation (APA). Ein Kriterium ist die Nachvollziehbarkeit: Lässt sich rekonstruieren, was ein Lauf über Prozess-, Agenten-, Modell-, Tool- und menschliche Schritte hinweg getan hat? Ich bewerte das anhand einer Checkliste mit 32 Punkten, und drei davon betreffen offene Standards. Dieser Beitrag erklärt, was jeder dieser Standards leistet und warum eine APA-Plattform ihn braucht.

## Überblick

Die drei Standards sind keine Alternativen. Jeder deckt eine andere Ebene ab, und eine APA-Plattform braucht alle drei für vollständige Nachvollziehbarkeit.

- **W3C Trace Context** wirkt zur Laufzeit *zwischen* Diensten. Er reicht bei jedem Aufruf eine Trace-ID weiter, sodass Prozess-Engine, Agenten und Tools verbunden bleiben.
- **OpenTelemetry/OTLP** wirkt *nach* jedem Schritt. Es sendet die technische Aufzeichnung des Geschehens (Spans, Metriken, Logs) an ein Observability-Backend.
- **XES und OCEL 2.0** wirken auf *fachlicher* Ebene. Sie exportieren die Prozesshistorie als Event Log, das Process-Mining-Tools auswerten können.

Kurz gesagt: Trace Context hält den Faden zusammen, OTLP liefert den technischen Trace, und XES/OCEL liefern die fachliche Sicht auf denselben Lauf.

## Vergleich auf einen Blick

OTLP und Trace Context sind beide stabil und weit verbreitet; offen ist das GenAI-Vokabular auf OTLP, das sich noch im Status Development befindet.

| Aspekt | OpenTelemetry / OTLP | W3C Trace Context | XES / OCEL 2.0 |
|---|---|---|---|
| Beantwortete Frage | Was ist in jedem Schritt technisch passiert, und wie lange hat es gedauert? | Welche Aufrufe gehören zum selben Lauf? | Wie ist der Geschäftsprozess über viele Fälle hinweg gelaufen? |
| Ebene | Export technischer Telemetrie | Kontextweitergabe zwischen Diensten | Fachliches Event Log |
| Gepflegt von | OpenTelemetry-Projekt (CNCF) | W3C Distributed Tracing Working Group | XES: IEEE · OCEL: RWTH Aachen (PADS) |
| Status | OTLP stabil für Traces, Metriken und Logs; GenAI Semantic Conventions noch Development | W3C Recommendation seit 23. Nov. 2021 | XES: IEEE 1849-2023, aktiv · OCEL 2.0: Spezifikation von Okt. 2023 |
| Inhalt | Spans, Metriken und Logs mit Attributen (Modell, Tokens, Tool, Status, Dauer) | `traceparent` (Version, 16-Byte-Trace-ID, 8-Byte-Parent-ID, Flags) und `tracestate` (bis zu 32 Herstellereinträge) | Ereignisse mit Case-ID, Aktivität, Zeitstempel, Lifecycle; OCEL verknüpft ein Ereignis mit mehreren Objekten |
| Format / Transport | Protobuf über gRPC oder HTTP (auch JSON möglich) | HTTP-Header | XES: XML · OCEL 2.0: XML, JSON oder SQLite |
| Typische Abnehmer | Jaeger, Grafana Tempo, Datadog, meist über den OTel Collector | Jeder Dienst in der Aufrufkette | Process-Mining-Tools wie ProM oder PM4Py |
| Zeitpunkt | Laufend, sobald ein Schritt endet | Bei jedem Aufruf über eine Systemgrenze | Nach den Läufen, als Export für die Analyse |

## OpenTelemetry / OTLP

Mit OTLP kann eine APA-Plattform ihre Agenten-Traces in den Observability-Stack senden, den ein Unternehmen ohnehin betreibt, statt sie im eigenen Viewer des Anbieters zu belassen.

**Was es ist.** OpenTelemetry ist ein herstellerneutrales Observability-Framework. OTLP ist sein Protokoll, um Traces, Metriken und Logs an einen Collector oder ein Backend zu senden ([Status](https://opentelemetry.io/docs/specs/status/)). Die [GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) ergänzen darauf standardisierte Attributnamen für Modellaufrufe, Agentenaufrufe und Tool-Ausführungen; sie liegen inzwischen in einem eigenen Repository und befinden sich noch im Status Development.

**Warum eine APA-Plattform es braucht**

- **Ein Ort für den Betrieb.** Der IT-Betrieb überwacht ERP, Middleware und APIs bereits in eigenen Tools. Kommen Agentenläufe dort an, lassen sie sich neben der übrigen Systemlandschaft lesen, etwa ein langsamer Agentenschritt, der auf eine überlastete ERP-API zurückgeht.
- **Vergleichbare Traces.** Mit den GenAI-Konventionen trägt ein Modell- oder Tool-Aufruf dieselben Attributnamen, egal welche Plattform ihn erzeugt hat. Das ermöglicht Multi-Vendor-Umgebungen und Plattformvergleiche.
- **Aufbewahrung außerhalb des Anbieters.** Das Unternehmen entscheidet, wo Traces gespeichert werden und wie lange. Das unterstützt die Protokollierungspflicht aus Art. 12 AI Act unabhängig von den Aufbewahrungsgrenzen des Anbieters.
- **Zentrale Maskierung.** Regeln zum Maskieren von Geheimnissen und sensiblen Inhalten lassen sich einmal im OTel Collector für alle Quellen anwenden.

**Ohne OTLP** bleiben Traces in einem proprietären Viewer, und ihre Korrelation mit anderen Systemen erfordert eigene Exporte und Mappings.

## W3C Trace Context

Trace Context hält einen APA-Lauf als einen Trace zusammen, auch wenn er Prozess-Engine, Agenten-Runtime, Modell-Gateway und externe APIs verschiedener Anbieter durchläuft.

**Was es ist.** Ein [W3C-Standard](https://www.w3.org/TR/trace-context/) für zwei HTTP-Header. `traceparent` trägt die Trace-ID des gesamten Laufs und die ID des aufrufenden Schritts. `tracestate` trägt optionale herstellerspezifische Einträge. Jeder Dienst liest den Header, zeichnet seinen eigenen Schritt unter derselben Trace-ID auf und gibt ihn weiter. OpenTelemetry nutzt dieses Format für die Kontextweitergabe, und die OTel-Konventionen für MCP wenden es auf Aufrufe zwischen MCP-Client und -Server an.

**Warum eine APA-Plattform ihn braucht**

- **APA-Läufe sind von Natur aus verteilt.** Ein Fall durchläuft typischerweise eine Prozess-Engine, einen oder mehrere Agenten, Modell-APIs, Tool- oder MCP-Server und Backend-Systeme, oft von verschiedenen Anbietern.
- **Ohne gemeinsame ID reißt die Kette.** Jede Komponente erzeugt dann einen eigenen, isolierten Trace, und die End-to-End-Korrelation funktioniert nur innerhalb der Grenzen der Plattform.
- **Ursachenanalyse über Systeme hinweg.** War eine Agentenentscheidung falsch, zeigt der Trace, welches Tool-Ergebnis oder welche externe Antwort eingeflossen ist, auch wenn das Tool anderswo läuft.
- **Vom Geschäftsfall zum technischen Trace.** Speichert die Prozessinstanz die Trace-ID, kann man bei einer Prüfung von einem Fall im Prozess-Log direkt zum vollständigen technischen Trace springen.

**Grenzen.** Die Header dürfen keine personenbezogenen oder sensiblen Daten enthalten; sie dienen nur der Korrelation. Der Standard ist für HTTP definiert. Bei Queues und Human Tasks, die tagelang warten, muss die Plattform den Kontext daher ausdrücklich speichern und wiederherstellen.

## XES und OCEL 2.0

XES und OCEL machen aus Agentenläufen fachliche Event Logs. So sehen Prozessverantwortliche, wie sich der automatisierte Prozess über Tausende Fälle verhält, und nicht nur, was ein einzelner Lauf getan hat.

**Was sie sind.** [XES (IEEE 1849-2023)](https://xes-standard.org/) ist ein XML-Format für fallzentrierte Event Logs: Jedes Ereignis gehört zu genau einem Fall und hat eine Aktivität, einen Zeitstempel und einen Lifecycle-Status. [OCEL 2.0](https://arxiv.org/abs/2403.01975) ist objektzentriert: Ein Ereignis kann sich auf mehrere Geschäftsobjekte beziehen, Objekte können miteinander verknüpft sein, und ihre Attribute können sich im Zeitverlauf ändern. Ausgetauscht wird OCEL als XML, JSON oder SQLite.

**Warum eine APA-Plattform sie braucht**

- **Process Discovery.** Agenten wählen den Pfad zur Laufzeit, daher kann der tatsächliche Ablauf vom BPMN-Modell abweichen. Das Mining des Logs zeigt, welche Varianten wirklich auftreten und wie oft.
- **Conformance Checking.** Der Abgleich des Logs mit dem Modell deckt übersprungene Freigaben oder unerwartete Schleifen auf. Das ist eine Governance-Frage, keine technische.
- **Aufteilung zwischen Mensch und Agent.** Das Log zeigt, wie oft Agenten an einen Human Task eskalieren, wie lange Fälle dort warten und wie oft Menschen das Ergebnis des Agenten überschreiben.
- **Mehrere Objekte pro Schritt.** Agentische Prozesse berühren oft eine Rechnung, die zugehörige Bestellung und den Lieferanten in einem Schritt. OCEL bewahrt diese Verknüpfungen, statt alles auf eine künstliche Case-ID zu zwingen.
- **Tool-Unabhängigkeit.** Ein standardisierter Export funktioniert mit jedem Process-Mining-Tool, ohne herstellerspezifischen Konnektor.

**Nicht dasselbe wie ein Trace.** OTLP-Spans sind feingranular und technisch (ein Modellaufruf, ein HTTP-Request). Process Mining braucht fachliche Aktivitäten wie „Rechnung geprüft“ oder „Freigabe angefordert“. Die Plattform muss das eine auf das andere abbilden; ein roher Trace-Dump ist kein Event Log.

## Beispiel: ein APA-Lauf

![Ein APA-Lauf über Prozess-Engine, Rechnungsagent, Modell-API und ERP-Tool: Trace Context verknüpft jeden Aufruf, OTLP sendet Spans an das Observability-Backend, und die Prozess-Engine exportiert die Historie als XES oder OCEL ins Process Mining]({{ '/assets/img/apa-traceability/one-apa-run-de.png' | relative_url }})

Jeder Aufruf trägt dieselbe Trace-ID, daher sieht das Observability-Backend einen zusammenhängenden Trace. Die Prozess-Engine exportiert die fachliche Historie separat, und wird die Trace-ID am Fall gespeichert, sind beide Sichten miteinander verknüpft.

## Was das für den Plattformvergleich bedeutet

Beim Vergleich von Plattformen lautet die hilfreiche Frage nicht nur „unterstützt?“, sondern „nativ, und über welche Grenze hinweg?“. Die Tabelle trennt eine klare Erfüllung von den Teilfällen, denen man wahrscheinlich begegnet.

| Standard | Klar erfüllt | Typischer Teilfall |
|---|---|---|
| OTLP | Traces werden nativ per OTLP an jeden vom Kunden konfigurierten Endpunkt exportiert | Export nur in die Cloud des Anbieters oder nur über ein Drittanbieter-Plugin |
| W3C Trace Context | Ein eingehender `traceparent` wird übernommen und bei ausgehenden Tool- und API-Aufrufen weitergegeben | Die Trace-ID existiert nur innerhalb der Plattform; ausgehende Aufrufe starten einen neuen Trace |
| Prozess-Event-Export | Die Prozesshistorie wird direkt als XES oder OCEL exportiert | Nur CSV- oder JSON-Export, der von Hand konvertiert werden muss |

Meine Checkliste bewertet jeden Punkt als erfüllt oder nicht erfüllt, deshalb brauchen diese Teilfälle eine ausdrückliche Regel. Eine Plattform kann zudem bei OTLP und Trace Context stark, beim Prozess-Event-Export aber schwach sein, oder umgekehrt: Technische und fachliche Nachvollziehbarkeit sind getrennte Fähigkeiten.

## Quellen

- [OpenTelemetry Specification Status Summary](https://opentelemetry.io/docs/specs/status/): OTLP-Status für Traces, Metriken und Logs
- [Repository der OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai): neuer Ort der GenAI-Konventionen
- [OpenTelemetry-Doku: GenAI-Konventionen umgezogen](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans): Hinweis auf den Umzug aus den Kernkonventionen
- [TrueFoundry: OpenTelemetry GenAI Conventions](https://www.truefoundry.com/blog/opentelemetry-genai-semantic-conventions): Status Development, Konventionen für Agenten und MCP (Anbieter-Blog, Aug. 2026)
- [W3C Trace Context Recommendation](https://www.w3.org/TR/trace-context/): Header-Format, Datenschutzregeln, Geltung für HTTP
- [IEEE 1849-2023 XES Standard](https://xes-standard.org/): XML-Schema, Veröffentlichung und Ablösung von 1849-2016
- [OCEL 2.0 Specification (arXiv)](https://arxiv.org/abs/2403.01975): objektzentriertes Modell und Austauschformate
