[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Norsk**

# Offisielt juridisk søk for din AI-assistent — Norge (`no-legal-mcp`)

Denne gratis, skrivebeskyttede Model Context Protocol (MCP)-serveren kobler AI-applikasjonen din (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) direkte til Lovdata (`lovdata.no`) og rettsavgjørelser fra tingrettene, de 6 lagmannsrettene og Norges Høyesterett.

**Gratis & Åpen kildekode (MIT) · Kun lesetilgang til offisielle portaler · Ingen API-nøkler · Rører ikke personlige filer · Avinstallering med 1 klikk**

---

## Enkel installasjon (Uten koding, uten ZIP)

> [!TIP]
> **1-fils installasjonsprogram (Ingen ZIP nødvendig):** Last bare ned den ene filen nedenfor og dobbeltklikk — den laster automatisk ned alle nødvendige filer fra GitHub i bakgrunnen og åpner oppsettvinduet. Full ZIP (`<> Code` → `Download ZIP`) er også tilgjengelig som alternativ.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/no-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/no-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Trenger du flere land? Bruk **[Samlet flerlands-installasjonsprogram (jurisatlas/cli)](https://github.com/jurisatlas/cli)** eller **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Last ned 1 fil:** Klikk på Windows- (`.bat`) eller macOS-lenken (`.command`) ovenfor (eller valgfri full ZIP).
2. **Dobbeltklikk for å starte:** Oppstartsfilen henter automatisk alle oppdaterte filer fra GitHub i bakgrunnen og åpner veiviseren.
3. **Koble til AI-apper:** Kontroller automatisk oppdagede AI-programmer (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), klikk **Install to Selected AI Clients** og start AI-appen på nytt.

**Merk for ChatGPT Desktop / Web & Claude Web:** Disse appene kobles til via en ekstern HTTPS MCP-URL (`--transport streamable-http`, se nedenfor).

### Koble til via MCP-lenke eller JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `no-legal-mcp` via `https://github.com/jurisatlas/no-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `no-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Ser du en advarsel fra Windows SmartScreen eller macOS Gatekeeper? (Normalt & Trygt)</b></summary>

- **Windows (SmartScreen):** Klikk **Mer informasjon** → **Kjør likevel**.
- **macOS (Gatekeeper / Sequoia):** Åpne **Systeminnstillinger → Personvern og sikkerhet** og klikk **Åpne likevel**.

</details>

**Sikkerhet & 1-klikks avinstallering:** Fungerer kun i lesemodus mot offentlige rettskilder og rører ingen personlige filer. Åpne veiviseren på nytt og klikk **Uninstall / Remove** for full fjerning.

---

## Prøv med én gang: 3 eksempelspørsmål

1. > Verifiser henvisningen `HR-2024-123-A or LOV-2005-06-17-62` i offisielle registre for Norge, angi om den er offisielt bekreftet og oppsummer hovedregelen.
2. > Finn gjeldende lover og rettspraksis i Norge om et konkret juridisk spørsmål med offisielle lenker.
3. > Vis domstolshierarkiet i tre instanser for Norge og søk etter nyere lagmannsrettsavgjørelser.

---

## Domstolsnivåer og offisielle kilder

| Instans | Domstoler som dekkes |
|:---|:---|
| **1. instans (Tingrettene og Forliksråd)** | 23 Tingretter (District Courts), Jordskifteretter (Land Consolidation Courts) & Forliksråd |
| **2. instans (De 6 Lagmannsrettene)** | 6 Lagmannsretter (Borgarting, Eidsivating, Agder, Gulating, Frostating, Hålogaland) |
| **3. instans (Norges Høyesterett & EFTA-domstolen)** | Norges Høyesterett (Supreme Court of Norway) & EFTA Court |

- **Lovdata API (api.lovdata.no) & Lovdata Open Legal Data (lovdata.no):** [https://api.lovdata.no/om-api-tjenesten/](https://api.lovdata.no/om-api-tjenesten/) (`lovdata.no`, `api.lovdata.no`, `stortinget.no`, `regjeringen.no`)
- **Lovdata Rettsavgjørelser (Høyesterett, Lagmannsrettene & Tingrettene — lovdata.no):** [https://lovdata.no](https://lovdata.no) (`lovdata.no`, `domstol.no`)

---

<details>
<summary><b>Teknisk referanse for utviklere (6 MCP-verktøy, 3 prompter, uvx, manuell JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Norway. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Norway, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Courts of Appeal (Lagmannsretter), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Norway. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Norway citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/no-legal-mcp/archive/refs/heads/main.zip no-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/no-legal-mcp/archive/refs/heads/main.zip no-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "no-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/no-legal-mcp/archive/refs/heads/main.zip",
        "no-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "no-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/no-legal-mcp/archive/refs/heads/main.zip",
        "no-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Ikke juridisk rådgivning:** JurisAtlas er et hjelpemiddel for rettskildesøk. Kontroller alltid mot Lovdata og offisielle kilder. Kun `VERIFIED_OFFICIAL_RECORD` kommer fra offisielt API. ([MIT License](../LICENSE))
