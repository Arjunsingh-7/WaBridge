# WaBridge

A self-hosted, multi-workspace WhatsApp platform with a shared team inbox, CRM contacts, safe campaigns, keyword automations, a multi-provider AI assistant (**Google Gemini**, **Groq**, and **Anthropic Claude**), a REST API, and a **Super Admin portal** (`/platform`).

Numbers connect by QR code or 8-character pairing code using the built-in **Baileys** engine by default (**no Docker or Meta App verification required**), with optional support for an external WhatsApp engine (`ENGINE_URL`) and the official **Meta Cloud API**.

> ⚠️ Linking a personal/business SIM via QR is **unofficial** automation and carries ban risk. Use a dedicated number, warm it up gradually, and only message opted-in contacts. Use the official Meta Cloud API for large-scale marketing broadcasts.

---

## Architecture Workflow

```mermaid
flowchart TB
    subgraph Clients["Clients & Integrations"]
        Browser["Web App (React 19 SPA + Landing Site)"]
        ExtAPI["External Apps (CRM, n8n, Zapier)"]
        WAPhones["WhatsApp Users & Meta Cloud"]
    end

    subgraph Security["Express Gateway, Auth & Isolation (server/index.js)"]
        CookieAuth["Signed Cookie Session (wb_session)\nHMAC + wid + Password Fingerprint\nCache-Control: no-store"]
        APIKeyAuth["API Key Auth (X-WaBridge-Key)\nWorkspace Key Index"]
        RBAC["Role & Scope Guards (access.js)\nSuper Admin / Owner / Admin / Agent"]
        Ctx["Workspace Context Isolation (context.js)\nPer-Request AsyncLocalStorage Routing"]
    end

    subgraph Core["WaBridge Core Services"]
        Signup["Auth & Self-Signup (/api/auth)\nInstant Active Workspace Creation"]
        SuperAdmin["Super Admin Portal (/platform)\nLogin/Logout Audit + LLM Usage\nWorkspace Suspend / Privacy View"]
        InboxSSE["Team Inbox + Live SSE Hub (events.js)\nPer-User ACL + Privacy Blur Redaction"]
        PubAPI["Public REST API (/api/v1)\nLive Session Check + Safe Media Fetch"]
        AutoAI["Automation Engine (automation.js + ai.js)\nSTOP/START -> Handoff -> Rules -> AI Drafts"]
        Camp["Campaign Runner (campaigns.js)\nPacing, Daily Caps & Quiet Hours"]
        OutHooks["Outbound Webhooks (outbound.js)\nSSRF Guard + HMAC-SHA256 Signed"]
    end

    subgraph Channels["WhatsApp Transport Layer"]
        Adapter["Unified Engine Adapter (engine.js)"]
        Baileys["Embedded Baileys (baileys.js)\nSession Lock, QR/Pairing, @lid Resolve\nMedia URL Fetch + MIME Inference"]
        Meta["Meta Cloud API (meta.js)\nHMAC Webhook + Cloud Send"]
        ExtEngine["Optional External Engine (ENGINE_URL)"]
    end

    subgraph Storage["Isolated Storage"]
        PlatformDB["Platform SQLite (platform.sqlite)\nWorkspaces, Accounts, Audit Log"]
        TenantDB["Per-Workspace SQLite (ws-*.sqlite)\nChats, Messages, Contacts, Rules"]
        MediaStore["Workspace Media Folders (media.js)\nCSP Sandbox + Safe Extensions"]
        LLM["AI Providers\nGemini / Groq / Claude"]
    end

    Browser --> CookieAuth
    ExtAPI --> APIKeyAuth
    CookieAuth --> RBAC --> Ctx
    APIKeyAuth --> Ctx

    Ctx --> Signup
    Ctx --> SuperAdmin
    Ctx --> InboxSSE
    Ctx --> PubAPI
    Ctx --> AutoAI
    Ctx --> Camp
    Ctx --> OutHooks

    PubAPI --> Adapter
    InboxSSE --> Adapter
    Camp --> Adapter
    AutoAI --> Adapter
    AutoAI --> LLM

    Adapter --> Baileys
    Adapter --> Meta
    Adapter --> ExtEngine

    Baileys <--> WAPhones
    Meta <--> WAPhones
    ExtEngine <--> WAPhones

    Signup --> PlatformDB
    SuperAdmin --> PlatformDB
    SuperAdmin -->|"Read-only + Redacted"| InboxSSE
    Ctx --> TenantDB
    Ctx --> MediaStore
    InboxSSE -->|"Real-time SSE"| Browser
    OutHooks --> ExtAPI
```

### Real-Time Message, AI & Privacy Flow

```mermaid
sequenceDiagram
    participant Cust as WhatsApp Customer
    participant WA as Baileys / Meta Channel
    participant Srv as Express + Workspace Context
    participant DB as Workspace SQLite
    participant AI as Automation & LLM (Gemini/Groq/Claude)
    participant Team as Owner / Shared Agent UI
    participant SA as Super Admin (Privacy View)

    Cust->>WA: Sends WhatsApp message
    WA->>Srv: Inbound event -> resolve workspace DB
    Srv->>DB: Save conversation & message

    par Real-time Dashboard Updates (events.js)
        Srv-->>Team: SSE message (plaintext for Owner / Shared Member only)
        Srv-->>SA: SSE message (redacted text & masked media + UI blur)
    end

    Srv->>AI: Run STOP/START consent -> Handoff -> Rules -> AI
    alt Opt-out keyword ("STOP")
        AI->>DB: Mark opted_out = 1, drop pending drafts
        AI->>WA: Send final confirmation (all future sends blocked 409)
    else Matching rule or confident Auto-AI
        AI->>WA: Send reply via Baileys / Meta
    else Approve mode or Low confidence
        AI->>DB: Save pending AI draft
        AI-->>Team: Notify Inbox for human review/send
    end

    WA-->>Srv: Delivery / read tick (messages.update)
    Srv->>DB: Update message status
    Srv-->>Team: Push live status update
```

---

## 1. What you need (credentials and keys)

| What | Required? | Where it comes from | Where it goes |
|---|---|---|---|
| Dedicated phone with WhatsApp / WhatsApp Business | ✅ | Your SIM | Scan QR in **WhatsApp numbers** |
| Node.js `>=22.5.0` (built-in `node:sqlite`) | ✅ | nodejs.org | Local server / Docker / Render |
| `WABRIDGE_SECRET` | ✅ (auto-generated if omitted locally) | Random 32+ char string | `.env` or Render Environment |
| `SUPER_ADMIN_EMAIL`, `SUPER_ADMIN_PASSWORD` (8+ chars), `SUPER_ADMIN_NAME` | Recommended | Your chosen credentials | `.env` or Render Environment (`/platform`) |
| `GEMINI_API_KEY` / `GROQ_API_KEY` / `ANTHROPIC_API_KEY` | Optional (for AI) | Google AI Studio / Groq / Anthropic Console | Workspace **Settings → AI** (or env for primary workspace only) |
| `META_PHONE_NUMBER_ID`, `META_WABA_ID`, `META_ACCESS_TOKEN`, `META_APP_SECRET`, `META_VERIFY_TOKEN` | Optional (official channel) | Meta WhatsApp Manager / App Settings | **Integrations → Official API** or env |
| `ENGINE_URL` & `ENGINE_API_KEY` | Optional (external engine only) | External engine host | `.env` (leave unset for embedded Baileys) |

---

## 2. Run Locally or Deploy on Render

### Option A: Local (Node.js 22.5+, Embedded Baileys — No Docker Needed)

```powershell
git clone https://github.com/dex3938-arch/Wabridge.git
cd Wabridge
copy .env.example .env      # fill WABRIDGE_SECRET, SUPER_ADMIN_EMAIL, SUPER_ADMIN_PASSWORD
npm ci
npm run build
npm start                   # http://localhost:8080
```

1. Open `/signup` to create a new business workspace (activates immediately — no manual approval required) or sign in at `/login` with your Super Admin credentials.
2. Go to **WhatsApp numbers → Add number** and scan the QR code (**WhatsApp → ⋮ → Linked devices → Link a device**), or click **Use phone number** for a pairing code.

### Option B: Render Deployment (`render.yaml`)

1. Connect this repo on **Render** (`buildCommand: npm install && npm run build`, `startCommand: npm start`).
2. Set `SUPER_ADMIN_EMAIL`, `SUPER_ADMIN_PASSWORD` (8+ chars), `SUPER_ADMIN_NAME`, `WABRIDGE_SECRET`, `COOKIE_SECURE=true`, and `TZ=Asia/Kolkata`.
3. **Important for production:** Attach a **Render persistent disk** mounted at `/app/data` on paid plans so SQLite databases and linked WhatsApp credentials (`data/sessions`) survive deploys and restarts.

---

## 3. Roles, Multi-Workspace Isolation & Privacy

| Role | Access Scope |
|---|---|
| **Super Admin** (`/platform`) | Views all workspaces, active numbers, today/week metrics, login/logout audit events, and each workspace's chosen LLM provider/model. Can suspend/reactivate workspaces, reset locked-out owner passwords, close/open sign-ups, and open a **read-only Privacy View** where customer chat previews, message bodies, notes, attachments, and live SSE payloads are **blurred and redacted** server-side. |
| **Owner** | Full control of their isolated workspace (`data/workspaces/ws-*.sqlite`), WhatsApp numbers, API keys, webhooks, campaigns, billing/settings, and sharing specific chats with team members. |
| **Admin (`all` chats)** | Manages numbers, contacts, campaigns, automations, templates, integrations (API keys & webhooks), and sees all workspace chats. |
| **Admin (`selected` chats)** | Manages numbers, contacts, campaigns, and automations, but **only sees Inbox chats explicitly shared by the Owner** (no `/api/activity`, `/groups`, API keys, or webhooks). |
| **Agent** | Only sees and replies inside Inbox conversations shared with them by the Owner (real-time SSE updates, notes, and contacts are filtered strictly to shared chats). |

---

## 4. Key Features

- **Team Inbox & WhatsApp Web Privacy Blur:** Real-time SSE updates, assign chats to teammates, `Open` / `Pending` / `Closed` queues, internal notes, slash quick replies (`/shortcut`), attachments (`CSP: sandbox` protected), clear/delete history, optional client-side privacy blur toggle (`Eye / EyeOff`), and locked server-redacted blur for Super Admin viewing.
- **Multi-Provider AI Automation:**
  - **Google Gemini** (`gemini-3.8-flash`, `gemini-4-hydrogen`, `gemini-3.6-flash`, `gemini-3.5-flash-lite`, `gemini-4-neon`)
  - **Groq** (`llama-3.3-70b-versatile`, `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `llama-3.1-8b-instant`)
  - **Anthropic Claude** (`claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`)
  - Auto-reply vs human draft-approval queue, confidence gating, automatic lead extraction, human hand-off keywords, and takeover pause.
- **Compliance & Consent Guardrails:** Automatic `STOP` / `START` handling enforced across Inbox, Automations, AI, Campaigns, and Public API v1 (`409 OPTED_OUT`), plus quiet hours, daily limits, random send delays, and SSRF URL checks (`assertSafeHttpUrl`).
- **Contacts CRM & Safe Campaigns:** CSV import with custom fields (`{{city}}`), tags, WhatsApp registration check, 5-step campaign builder, spintax `{Hi|Hello}`, test send, scheduling, and reply-rate tracking.

---

## 5. Public REST API (`/api/v1`)

Authenticate with `X-WaBridge-Key: wb_live_…` (created by the Owner or an All-Chats Admin in **Integrations → API keys**):

| Method | Path | Body / Description |
|---|---|---|
| `GET` | `/api/v1/numbers` | Live linked numbers and connection status |
| `POST` | `/api/v1/messages` | `{ "to": "919876543210", "text?": "Invoice", "numberId?": "...", "channel?": "auto\|whatsapp\|meta", "media?": { "type": "image\|video\|audio\|document", "url" or "base64", "filename?", "mimetype?" } }` |
| `POST` | `/api/v1/messages/template` | `{ "to": "...", "templateName" or "templateId": "...", "variables?": { ... } }` |
| `GET` | `/api/v1/messages/:id` | Check delivery/read status (`pending`, `sent`, `delivered`, `read`, `failed`) |
| `POST` | `/api/v1/contacts` | `{ "phone": "...", "name?": "...", "email?": "...", "tags?": [], "optedIn?": true }` |
| `GET` | `/api/v1/conversations?phone=` | List workspace conversations |
| `ANY` | `/api/v1/engine/sessions/<ownId>/...` | Scoped passthrough for your own session actions |

Outbound webhooks deliver **HMAC-SHA256** signed JSON payloads (`X-WaBridge-Signature: sha256=...`) with SSRF protection against private/local targets.

---

## 6. Verification & Tests

```powershell
npm test               # Unit tests (consent keywords, AI JSON parsing, provider detection)
npm run check          # Smoke tests
npm run test:features  # End-to-end suite (multi-workspace RBAC, SSE, AI, campaigns, opt-out)
```

---

## 7. Troubleshooting

| Problem | Cause & Fix |
|---|---|
| Linked QR session resets after Render deploy | Free tier containers reset ephemeral storage on sleep/redeploy — attach a persistent disk at `/app/data` on paid plans. |
| `401 Invalid or revoked API key` | Create a new key under **Integrations → API keys** in your workspace (`X-WaBridge-Key`). |
| `409 Conflict` when calling `/api/v1/messages` | Either the number is disconnected/logging in (check `/api/v1/numbers`) or the recipient sent `STOP` (`OPTED_OUT`). |
| Vercel deployment returns `500` on `/api/*` | WaBridge requires persistent SQLite + long-lived Baileys WebSockets; host the backend on Render/Docker/Node rather than Vercel serverless. |
| Messages not appearing in Inbox | Check **WhatsApp numbers** shows `Connected` and **Live** badge is green in the top bar; use **Sync chats** to pull recent history. |

---

Independent software. Not affiliated with WhatsApp or Meta. You are responsible for complying with WhatsApp's terms of service and applicable laws.
