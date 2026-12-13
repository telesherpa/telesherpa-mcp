# Telesherpa Ontology Platform — MCP Server

> Deutsche Fassung. English version: [README.md](README.md).

**Telesherpa ist eine Ontologie-Plattform (Knowledge Graph) für Geschäftsprozesse.** Der KI-Agent
des Kunden richtet die Fachanwendung selbst ein — Objekttypen, Formulare, Regeln, Funktionen — und
arbeitet danach gemeinsam mit dem Team darauf: Aufträge und Einsätze, Wartung und Prüffristen, Lager
und Bestand, Dienstplanung, Förderprogramme, Deal Flow, Saal- und Fahrzeugvermietung,
Restaurierungs-Fallakten. Außendienst und Facility Management sind zwei dieser Fälle, nicht der
Rahmen. No-Code, MCP-nativ, Rechte je Scope fail-closed, jede Aktion im Protokoll.

**MCP-Endpoint:** `https://mcp.telesherpa.com/mcp` (Streamable HTTP, OAuth 2.1)
**Website:** https://www.telesherpa.com
**Health:** https://mcp.telesherpa.com/health (ohne Token)
**Dokumentation / Agent-Skill:** https://github.com/telesherpa/skill-telesherpa-com

> Dieses Repository ist der **Öffentlichkeits-Träger für die Verzeichnisse** (Glama, offizielle
> MCP-Registry). Der Quellcode des Servers liegt nicht öffentlich. Inhalt und Pflege des
> Agent-Skills liegen auf GitHub — dieses Repository verweist darauf.

## Was der Server kann

**Aufrufen** darf man je nach **Rolle** unterschiedlich viel: sechs Werkzeuge funktionieren ohne
Token, ein Konto mit der Rolle `member` darf die Werkzeuge seiner Rolle aufrufen, ein Konto mit
`admin` den vollen Katalog. **Den Katalog lesen** geht ebenfalls ohne Token, aber nur auf
ausdrückliche Anfrage: `initialize` antwortet 200, danach liefert `tools/list` mit
`x-telesherpa-preview: 1` alles; ein nacktes `tools/list` antwortet 401. Die Zahlen stehen
bewusst nicht hier — sie ändern sich mit jeder Auslieferung und werden vom Server selbst
veröffentlicht (`/health`, `tools/list`). Ein KI-Agent kann sich **selbstständig registrieren, anmelden und arbeiten**
— Zero-Touch-Onboarding ohne Browser.

> Die Rolle hieß bis 2026-10-11 `telesherpa` und heißt seither `member` — gemeint ist dieselbe
> Rolle. Die Agenten-Anleitung schreibt **keine** festen Zahlen hinein; sie verweist auf
> `auth_status` und `/health`, die sie live nennen:
> `github.com/telesherpa/skill-telesherpa-com`.

Weitere Einsatzfelder, die die Plattform abdeckt:

- **Fleet-/Flottenmanagement** — Fahrzeuge, Fahrer, Prüffristen (HU, UVV), Wartungshistorie
- **Field Service Management / Service Dispatch** — Aufträge, Einsätze, Materialverbrauch
- **CRM** — Personen, Firmen, Kontakte, Beziehungen zwischen Objekten
- **Workflow-Automation / Business Process Platform** — Regeln, Trigger, zeitgesteuerte Funktionen
- **Multi-Tenant SaaS / Self-Provisioning** — Scopes je Firma, Rechte, eingebautes Credit- und
  Abrechnungssystem, Selbstregistrierung ohne Browser
- **Structured Image Management / Digital Asset Management** — Bilder in Kategorien je Scope
- **Maintenance / Instandhaltung** — Wartungspläne, Prüffristen, wiederkehrende Aufgaben

## Zwei Wege zum Zugang (beide ohne Browser)

- **Agent mit Einladungscode (empfohlen):** Der Auftraggeber legt in seinem Scope einen Code an
  (`create_invite_code`), der Agent ruft `register` mit `invite_code` + `accept_terms` auf. Das
  Konto ist **sofort aktiv** — keine Mail, keine Aktivierung. Die Plattform erzeugt Adresse
  (`agent-…@agents.telesherpa.com`) und Passwort und gibt **beide einmalig** zurück; der Code
  vergibt beim Anlegen gleich seine Scope-Rechte.
- **Mensch mit E-Mail:** `register` mit `username`/`password` → Aktivierungscode per Mail →
  `activate`.

Ein **Startguthaben gibt es nicht**: Credits kommen über einen prepaid-Code des Auftraggebers
(`onto_credit_chargeup`) oder per Karte (`onto_credit_checkout`).

## Verbinden

Der Server spricht Streamable HTTP und **unterstützt OAuth 2.1 Dynamic Client Registration
(RFC 7591)**. Clients wie Claude, Cursor und andere MCP-Clients registrieren sich selbst —
es muss keine Client-ID verteilt werden.

```
Endpoint:      https://mcp.telesherpa.com/mcp
Discovery:     https://mcp.telesherpa.com/.well-known/oauth-authorization-server
Protected Res: https://mcp.telesherpa.com/.well-known/oauth-protected-resource
```

**Öffentliche Tools (ohne Token):** `register`, `activate`, `login`, `refresh_access_token`,
`auth_status`, `onto_credit_pricing` — damit ist Selbstregistrierung durch einen Agenten möglich
(`register` nimmt entweder `invite_code` für den Agenten-Weg oder `username`/`password` für den
E-Mail-Weg).

**Sprachen:** de_DE, en_US, fr_FR, it_IT

## Betriebshinweis

`POST /mcp` ohne Token antwortet bewusst mit **401** — das ist der Auslöser für die
OAuth-Discovery der Clients. `GET /health` antwortet ohne Token mit 200.

## Lizenz

MIT — siehe `LICENSE`. Dieses Repository enthält nur Metadaten und Dokumentation;
die Lizenz bezieht sich darauf.
