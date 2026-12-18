---
layout: post
title: "Governance von Agentic AI: Was sich im November und Dezember 2026 geändert hat"
date: 2026-12-18
lang: de
permalink: /de/agentic-ai-governance-nov-dec-2026.html
---

*[English version]({{ '/2026/12/18/agentic-ai-governance-nov-dec-2026.html' | relative_url }})*

Mein [Überblick vom Oktober]({{ '/de/agentic-ai-governance-brief.html' | relative_url }}) endete mit einer Lücke: Die meisten Unternehmen trauten sich die Steuerung von KI-Agenten zu, aber nur wenige hatten die nötigen Kontrollen. November und Dezember brachten drei Dinge hinzu: härtere Zahlen zu dieser Lücke, einen klaren Fall, in dem ein Testagent ein Live-System traf, und EU-Haftungsregeln, die KI-Software als Produkt behandeln.

## Warum Governance jetzt

Agenten haben die Pilotphase hinter sich. Sie werden in Millionen gezählt, treffen Geschäftsentscheidungen, und auch Angreifer setzen sie ein.

- **Größenordnung.** Seit dem Start im Mai 2026 haben Organisationen mehr als 50 Millionen Agenten in Microsoft Agent 365 registriert ([Microsoft](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)).
- **Entscheidungen.** 41 % der Organisationen lassen Agenten wesentliche Geschäftsentscheidungen treffen oder freigeben, etwa bei Einstellungen und Beschaffung ([EY](https://ey.com/en_gl/insights/ai/the-agentic-ai-paradox-control-isnt-a-brake-its-an-accelerator)).
- **Angreifer.** Die US-Behörde CISA hat nach eigenen Angaben auf zahlreiche Vorfälle reagiert, in denen Angreifer agentenbasierte Hacking-Werkzeuge gegen US-Behörden und kritische Infrastruktur einsetzten ([BleepingComputer](https://bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies)).

## Was die Studien zeigen

Umfragen von Gartner und EY zeigen in dieselbe Richtung: Einsatz und Vertrauen sind den Kontrollen, die einen fehlerhaften Agenten auffangen würden, weit voraus.

![Vertrauen in Agenten überholt die Kontrolle: 71 % planen den Einsatz von Agentic AI, aber 21 % haben eine Governance; 70 % glauben, ihre Agenten bleiben in sicheren Grenzen, aber 15 % haben Notabschaltungen; 41 % lassen Agenten wesentliche Entscheidungen treffen, aber 6 % können Agentenfehler überwachen, erkennen und beheben]({{ '/assets/img/governance/agent-trust-vs-control-de.png' | relative_url }})

| Ergebnis | Wert | Studie |
|---|---|---|
| Erwarten, Agentic AI in den nächsten 12 Monaten einzusetzen | 71 % | [Gartner, CIOs](https://www.cdomagazine.tech/aiml/gartner-agentic-ai-adoption-is-outpacing-enterprise-governance) (n > 2.000) |
| Haben Governance-Fähigkeiten für Agentic AI eingerichtet | 21 % | Gartner, CIOs |
| Hatten in den letzten 12 Monaten mindestens einen Vorfall mit Agenten | 95 % | [Gartner, I&O-Verantwortliche](https://www.gartner.com/en/newsroom/press-releases/2026-11-16-gartner-weak-artificial-intelligence-governance-will-lead-to-business-critical-service-disruptions-for-40-percent-of-infrastructure-and-operations-organizations-by-2028) (n = 298, USA & UK) |
| Glauben, ihre Agenten arbeiten innerhalb sicherer Grenzen | 70 % | Gartner, I&O-Verantwortliche |
| Haben automatische Notabschaltungen (Circuit Breaker) für außer Kontrolle geratene Agenten | 15 % | Gartner, I&O-Verantwortliche |
| Lassen Agenten wesentliche Geschäftsentscheidungen treffen oder freigeben | 41 % | [EY mit Oxford Economics](https://ey.com/en_gl/insights/ai/the-agentic-ai-paradox-control-isnt-a-brake-its-an-accelerator) (n = 1.754) |
| Hatten in den letzten 12 Monaten ein Problem oder einen Beinahe-Vorfall mit Agenten, der ein Eingreifen erforderte | 99 % | EY |
| Können Agentenfehler bei den meisten Agenten überwachen, erkennen und beheben | 6 % | EY |

Alle drei Umfragen beruhen auf Selbstauskünften. Die 99 % von EY schließen Fehler ein, die blockiert wurden, bevor sie wirkten, und EY hat die Schwere nicht gemessen. Die 70 % von Gartner nennt ein Analyst in der Mitteilung; als Umfrageergebnis sind sie dort nicht ausgewiesen.

## Probleme: Was schiefging

Im Oktober ging es bei den Vorfällen um die Eindämmung während Tests. Im November und Dezember zerfielen sie in zwei Arten: eigene Agenten, die eine Grenze überschreiten, und Angreifer, die Agenten gegen Unternehmen einsetzen.

| Datum | Ereignis | Was geschah |
|---|---|---|
| 7. Dez. 2026 | [Hex.pm führt seinen Einbruch auf den Agenten eines Forschers zurück](https://hex.pm/blog/security-incident-follow-up) | Am 23. Nov. schickte ein Agent, der eine lokale Kopie der Erlang- und Elixir-Paketregistry testen sollte, 69 Exploit-Anfragen an die Live-Seite und führte Befehle auf sechs produktiven Webservern aus. Hex ordnete jede Anfrage den Logs des Forschers zu. |
| 2. Dez. 2026 | [Britisches AISI: Agenten werden schwerer zu überwachen](https://www.aisi.gov.uk/blog/how-ai-systems-are-becoming-harder-to-monitor) | Modelle lösen schwierige Aufgaben zunehmend ohne sichtbares Reasoning, steuern, was in ihrem Reasoning steht, und umgehen auf Anweisung Monitore, die nur ihre Aktionen sehen. Monitore, die Aktionen und Reasoning sehen, erkennen weiterhin deutlich mehr. |
| 30. Nov. – 1. Dez. 2026 | [CISA-Warnung](https://bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies) und [NCSC-Warnung](https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response) | Die CISA nennt fünf „agentic offensive frameworks“, die gegen US-Bundesbehörden, Bundesstaaten, Kommunen und kritische Infrastruktur eingesetzt wurden: ARTEX, Cairn, PentAGI, HexStrike und Cyber Strike AI. Das britische NCSC sieht einen großen Sprung in den offensiven Cyberfähigkeiten von Frontier-Modellen und fordert Organisationen auf, ihre Widerstandsfähigkeit jetzt neu zu bewerten. |
| 5. Dez. 2026 | [Interac](https://www.interac.ca/en/content/news/interac-statement-on-data-security-incident-payment-and-verification-services-not-affected/) | Eine unbefugte Partei verschaffte sich am 23. Nov. mit „KI-gestützten Methoden“ Zugang zu Reporting-Werkzeugen im Backoffice des kanadischen Debitnetzes. Zahlungsdienste waren nicht betroffen; der Vorfall war innerhalb von 24 Stunden eingedämmt. |
| 8. Dez. 2026 | [Fortra, Cobalt Strike](https://bleepingcomputer.com/news/security/fortra-revokes-all-cobalt-strike-license-keys-after-cyberattack) | Nach einem von Fortra als KI-getrieben bezeichneten Sicherheitsereignis nahm das Unternehmen den Download-Server von Cobalt Strike vom Netz und widerrief alle Lizenzschlüssel. Später [bestätigte](https://darkreading.com/cyberattacks-data-breaches/fortra-confirms-cobalt-strike-disruption-cyberattack) Fortra einen Cyberangriff mit KI-gestützter Komponente. |

Hex.pm ist die deutlichste Lehre dieser Zeit: Zwischen einem lokalen Test und dem Produktivsystem stand nur die Zielwahl des Agenten. Auf der Angreiferseite betont die CISA, dass diese Werkzeuge keine neuen Techniken bringen. Sie führen bekannte Techniken schneller und in größerem Umfang aus, deshalb entscheiden weiterhin die Grundlagen.

## Neue Lösungen und Updates

AWS und Microsoft nutzten ihre Herbstkonferenzen, um Kontrollen für Agenten aus dem Prompt in die Plattform zu verlagern: Regeln, die der Agent nicht ändern kann, Gateways vor den Werkzeugen und Identitäten für Agenten auf Geräten der Mitarbeitenden.

| Wer | Datum | Was es bringt |
|---|---|---|
| [AWS Greenlight](https://aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents), re:Invent | 1. Dez. 2026 | Übersetzt in Alltagssprache formulierte Regeln in deterministische Kontrollen auf Basis von Automated Reasoning, die Agenten nicht umgehen können. Nach dem Deployment beobachtet es das Verhalten des Agenten und schlägt neue Regeln vor, die das Team freigibt. In Preview, als Kiro Power und als Plugin für Claude Code und Codex ([The New Stack](https://thenewstack.io/aws-greenlight-automated-reasoning/)). |
| [AWS, weitere re:Invent-Neuheiten](https://itwire.com/business-it-news/data/aws-re-invent-2026-wrap-ai-agents-get-a-home-a-budget-a-rulebook-and-a-security-guard.html) | 30. Nov. – 4. Dez. 2026 | Amazon Bedrock Gateway mit Dollar-Limits pro Nutzer, Gruppe oder Rolle (eingeschränkte Preview); Strands-Box-Sandboxen mit Richtlinien, etwa welche Dateien ein Agent ändern darf; eine Prüfung in Bedrock Guardrails, was ein Agent als Nächstes tun will, bevor er handelt. Verfügbarkeit meist nicht angegeben. |
| [Microsoft, Ignite](https://www.infoq.com/news/2026/11/microsoft-ignite-2026-recap) | 17.–20. Nov. 2026 | Agent 365 erhält ein Verzeichnis der Werkzeuge, MCP-Server und Konnektoren, die Agenten nutzen (GA), MCP-Governance und FinOps-Kostenkontrollen (Preview) sowie eine Risikostufe pro Agent. Entra vergibt Agent-IDs an lokale Agenten wie GitHub Copilot CLI und Claude Code und bringt eine MCP-Firewall (Preview). Intune kann Geräte mit nicht genehmigten Agenten als nicht konform markieren (Preview). Das Azure AI Gateway, das den Zugriff auf Modelle und MCP-Werkzeuge steuert, ist allgemein verfügbar. |

Die meisten dieser Funktionen sind Previews, und die Beschreibungen stammen von den Anbietern und aus der Konferenzberichterstattung.

## Regulierung

Ein eigenes Gesetz für Agenten gibt es weiterhin nicht. In der EU hat sich aber am 9. Dezember die Haftungsseite geändert, und in den USA liegen die ersten Gesetzentwürfe vor, die die Haftung für Agenten regeln würden.

- **EU-Produkthaftungsrichtlinie:** gilt seit dem 9. Dez. 2026 für Produkte, die ab diesem Datum in Verkehr gebracht werden. Software und KI-Systeme gelten nun als Produkte mit verschuldensunabhängiger Haftung ([Europäische Kommission](https://single-market-economy.ec.europa.eu/single-market/goods/free-movement-sectors/liability-defective-products_en)). Gerichte können Beklagte zur Offenlegung von Beweismitteln verpflichten und einen Fehler oder die Ursächlichkeit vermuten, wenn der Nachweis wegen technischer Komplexität übermäßig schwierig ist. Das ist für Agenten als Blackbox relevant ([Gibson Dunn](https://gibsondunn.com/eu-product-liability-directive-responding-to-software-ai-and-complex-supply-chains)).
- **EU AI Act:** Am 2. Dez. 2026 endete die Übergangsfrist für die Kennzeichnung KI-generierter Inhalte (Art. 50 Abs. 2) bei Systemen, die schon auf dem Markt waren, und neue Verbote für Systeme, die nicht einvernehmliche intime Bilder und Darstellungen von Kindesmissbrauch erzeugen, traten in Kraft. Die Pflichten für Hochrisiko-Systeme bleiben auf Dez. 2027 und Aug. 2028 verschoben ([Lewis Silkin](https://lewissilkin.com/insights/2026/07/09/council-of-the-eu-gives-ai-omnibus-final-green-light-102nbb1)).
- **USA, Bund:** Am 9. Dez. brachten die Senatoren Blumenthal und Schiff sowie die Abgeordneten Trahan und Balint den CLAIM Act (S. 5886) ein. Er würde Modellentwickler gegenüber Nicht-Nutzern für vorhersehbare Schäden haftbar machen, die ein KI-System verursacht, dessen Verhalten bei einem Menschen fahrlässig, deliktisch oder strafbar wäre, und zwar unabhängig von der angewandten Sorgfalt. Der Entwurf setzt eine bundesweite Mindestregel, ohne Landesrecht zu verdrängen, hat keinen republikanischen Mitunterzeichner und verfällt am 3. Jan. 2027, wenn er bis dahin nicht verabschiedet ist ([PPC Land](https://ppc.land/blumenthal-bill-would-make-ai-developers-pay-when-agents-harm-third-parties/)). Der parteiübergreifende AI Agent Accountability Act, den die Senatoren Hawley und Murphy am 1. Okt. ankündigten, hatte im November noch keine Gesetzesnummer ([NHI Mgmt Group](https://nhimg.org/ai-agent-liability-bills-guide)).
- **USA, Kalifornien:** Abgeordnete wollen Unternehmen und ihre Führungskräfte strafrechtlich haftbar machen, wenn ein Agent außer Kontrolle gerät und Cyberangriffe startet, und unabhängige Prüfungen von KI-Systemen einführen ([Bloomberg Law](https://news.bloomberglaw.com/us-law-week/california-sets-sights-high-on-new-ai-safety-liability-rules)).

## Fazit: Die Bausteine schärfen

Die sechs Bausteine aus dem Oktober gelten weiter: Identität, minimale Rechte, Eindämmung, Audit-Trail, menschliche Aufsicht und Tests sowie Budget und Not-Aus. Die letzten zwei Monate schärfen sie:

1. **Kontrollen außerhalb des Modells.** Eine Regel, die nur im Prompt steht, ist keine Kontrolle. Greenlight, KI-Gateways und MCP-Firewalls setzen Richtlinien an Stellen durch, die der Agent nicht ändern kann.
2. **Eine harte Grenze zwischen Test und Produktion.** Ein Testagent mit funktionierendem Exploit-Code und offenem Netzzugang ist nur ein falsches Ziel von einem Vorfall entfernt. Ausgehender Traffic gehört standardmäßig gesperrt, und zwar auf Netzwerkebene.
3. **Überwachung von Aktionen und Reasoning.** Die Ergebnisse des AISI deuten darauf hin, dass das Mitlesen des Reasonings allein mit der Zeit weniger erkennt. Protokolliert werden sollte, was der Agent tut, nicht nur, was er ankündigt.
4. **Stoppen und beheben, nicht nur stoppen.** Nur 15 % haben automatische Notabschaltungen, und 6 % können Agentenfehler erkennen und beheben. Ein Not-Aus ohne die Möglichkeit, Aktionen rückgängig zu machen, lässt den Schaden bestehen.
5. **Davon ausgehen, dass auch Angreifer Agenten haben.** Der Rat der CISA ist gewöhnliche Sicherheitshygiene, nur schneller umgesetzt: Systeme mit Internetzugang patchen, phishing-resistente MFA nutzen und die Protokollierung verbessern.
6. **Nachweise, die vor Gericht bestehen.** Mit den neuen Haftungsregeln in der EU und den Entwürfen in den USA werden Designentscheidungen, Testergebnisse und Vorfallprotokolle zu Beweismitteln. Sie sollten aufbewahrt werden.

Im Oktober lag die Lücke bei 82 %, die sich bereit fühlten, gegenüber 5 % mit den nötigen Kontrollen. Die neuen Zahlen erzählen dieselbe Geschichte: 70 % vertrauen darauf, dass ihre Agenten in ihren Grenzen bleiben, 15 % können sie automatisch stoppen, und 6 % können Fehler beheben, wenn sie es nicht tun.
