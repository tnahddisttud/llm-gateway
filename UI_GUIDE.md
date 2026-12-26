# LiteLLM Admin UI — Beginner's Walkthrough Guide

A hands-on, **~10-minute** guide to the LiteLLM Proxy Admin UI for this `llm-gateway` project. Follow it step by step during the session (or on your own) to understand what each part of the UI does and connect your Python client end to end.

> **Version note:** UI labels below are verified against the **LiteLLM `v1.93.0`** bundle installed in this repo's `.venv`. Because `docker-compose.yml` uses the `:latest` image tag, minor button names or positions may shift slightly if Docker pulls a newer release.

---

## What You'll Do

- [ ] Start the gateway and sign in to the Admin UI
- [ ] Learn the difference between the **3 types of keys**
- [ ] Tour the sidebar (and know what to focus on vs. skip for now)
- [ ] Add a model through the UI (**Models + Endpoints**)
- [ ] Generate a scoped **Virtual Key** with a budget and rate limit
- [ ] Test your model directly in the **Playground**
- [ ] Call the gateway from [`main.py`](./main.py) using your Virtual Key
- [ ] Inspect cost, tokens, and requests in **Usage** and **Logs**

---

## 1. Core Mental Model (30-Second Overview)

The Admin UI is a **web control panel** for your LiteLLM Proxy. Because `docker-compose.yml` sets `STORE_MODEL_IN_DB: "True"`, models, keys, budgets, and usage logs are saved in PostgreSQL — so you can add models and issue keys right from the browser **without editing YAML or restarting the container**.

```mermaid
flowchart LR
    You([You in Browser]) -->|Master Key / Admin Login| UI[Admin UI<br/>localhost:4000/ui]
    App([Your App / main.py]) -->|Virtual Key| Proxy[LiteLLM Proxy<br/>localhost:4000]
    UI --> Proxy
    Proxy <-->|Models, Keys, Budgets, Logs| DB[(PostgreSQL)]
    Proxy -->|Provider API Key| Provider[Upstream Provider<br/>Groq, OpenAI, Anthropic, etc.]
```

### The 3 Keys (Don't Mix These Up!)

| Key | Who holds it? | What it does | Example in this repo |
| :--- | :--- | :--- | :--- |
| **Master Key** (`LITELLM_MASTER_KEY`) | Gateway admin only | Full admin control over the proxy and UI bootstrap login | `sk-1234` in `docker-compose.yml` *(local learning only)* |
| **Provider API Key** | Stored encrypted inside PostgreSQL | Pays and authenticates directly with Groq, OpenAI, Anthropic, etc. | Your own `GROQ_API_KEY` / `OPENAI_API_KEY` |
| **Virtual Key** (`VIRTUAL_KEY`) | Apps, scripts, teammates | Calls the proxy with **scoped models, budgets, and rate limits** | Copied into `.env` and used by `main.py` |

> **Why this matters:** Apps and teammates never receive your real provider key or master key. If a virtual key leaks or hits its spend limit, you revoke or cap just that key.

---

## 2. Before You Start

1. Start Docker Desktop, then launch PostgreSQL and LiteLLM from the project root:

   ```bash
   docker compose up -d
   ```

2. Confirm both containers are up and `db` is healthy:

   ```bash
   docker compose ps
   ```

   *(First startup can take 15–30 seconds while LiteLLM initializes database tables.)*

3. Open **`http://localhost:4000/ui`** in your browser.

---

## 3. Sign In to the Admin UI

Out of the box, the UI accepts bootstrap credentials from environment variables (`UI_USERNAME` defaults to `admin`; when `UI_PASSWORD` is unset, `LITELLM_MASTER_KEY` acts as the password).

For this repo's `docker-compose.yml`:

| Field | Value |
| :--- | :--- |
| **URL** | `http://localhost:4000/ui` |
| **Username** | `admin` |
| **Password** | `sk-1234` |

> [!WARNING]
> You'll notice a warning banner in the UI because `docker-compose.yml` sets `LITELLM_MASTER_KEY: sk-1234` and `LITELLM_DANGEROUSLY_PERMIT_WEAK_OR_UNSET_MASTER_KEY: "true"`. That flag exists **strictly for local bootcamp demos** — never use weak keys or shared env logins in production (see [Section 12](#12-moving-beyond-local-learning-security-checklist)).

---

## 4. Quick Tour of the Sidebar

The sidebar has 5 groups. For the basics, **focus on the 5 highlighted items** and treat the rest as "explore later."

| Sidebar Group | Menu Items | Focus |
| :--- | :--- | :--- |
| **AI GATEWAY** | **Virtual Keys**, **Playground**, **Models + Endpoints** | **Start here** |
| | Chat, Agentic *(Agents, Workflow Runs, Memory)*, MCP Servers, Skills, Guardrails, Policies, Tools *(Search Tools, Vector Stores, Tool Policies)* | Later |
| **OBSERVABILITY** | **Usage**, **Logs** | **Start here** |
| | Guardrails Monitor | Later |
| **ACCESS CONTROL** | Teams, Projects, Internal Users, Organizations, Access Groups, Budgets | Later |
| **DEVELOPER TOOLS** | API Reference, AI Hub, Learning Resources, Experimental *(Caching, Prompts, API Playground, Tag Management, Old Usage)* | Later |
| **SETTINGS** *(admin only)* | Router Settings, Logging & Alerts, Admin Settings, Cost Tracking, UI Theme | Later *(except optional prompt logging in [Section 9](#9-watch-traffic--spend-usage--logs))* |

---

## 5. Add Your First Model (`Models + Endpoints`)

Before anyone can chat or run `main.py`, the gateway needs at least one upstream model configured.

1. Click **Models + Endpoints** in the sidebar.
   - Other tabs you'll see here: **All Models** (active list), **Add Model** (form), **Pass-Through Endpoints**, **LLM Credentials**, **Model Access Groups**, and **Health Status**.
2. Open the **Add Model** tab.
3. Fill in the core fields (example below matches [`main.py`](./main.py) out of the box):
   - **Provider:** Select **Groq** *(or another provider if you don't have a Groq API key — e.g., OpenAI, Anthropic, Gemini)*.
   - **Public Model Name:** `groq/openai/gpt-oss-120b`
     > **Tip (why aliasing is powerful):** The *Public Model Name* is the name your app calls. Matching `groq/openai/gpt-oss-120b` makes `main.py` work unchanged. In real apps, teams often use a friendly alias like `fast-chat` so they can swap the backend model later without touching app code.
   - **LiteLLM Model Name(s):** `groq/openai/gpt-oss-120b` *(the real upstream provider/model identifier)*.
   - **API Key:** Paste your provider API key (e.g., your Groq key). LiteLLM encrypts it in PostgreSQL using `LITELLM_SALT_KEY`.
4. Click **Test Connect** (or **Test Connection**) to verify the gateway can reach the provider with your key.
5. Submit to add the model.
6. Switch to **All Models** and confirm it appears labeled as a **DB Model**.

> [!CAUTION]
> Don't change `LITELLM_SALT_KEY` in `docker-compose.yml` after saving provider API keys in the UI — existing encrypted credentials in PostgreSQL will become unreadable.

---

## 6. Create a Virtual Key (`Virtual Keys`)

Now create a controlled key for your Python client instead of using the master key.

1. Click **Virtual Keys** in the sidebar.
2. Click **+ Create New Key**.
3. Under **Key Details**, fill in:
   - **Key Name:** A descriptive alias (e.g., `bootcamp-local-dev`).
   - **Models:** Select only the model you added in Section 5 *(good habit: least privilege!)*.
   - **Team / Owned By:** Leave default for solo local use *(later, teams let you group keys under a shared budget)*.
4. Expand **Optional Settings** to see gateway controls in action:
   - **Max Budget (USD):** e.g., `1.00` — requests are blocked once this spend cap is reached.
   - **Reset Budget:** e.g., `Daily`, `Weekly`, or `Monthly` (or leave unset for a lifetime cap).
   - **Requests per minute Limit (RPM):** e.g., `10` (protects against accidental loops).
   - **Tokens per minute Limit (TPM):** optional token cap per minute.
5. Create the key and **copy the generated `sk-...` value immediately** — LiteLLM only displays the full secret once.

---

## 7. Test the Model in the UI (`Playground`)

Verify everything works **before** running any code.

1. Click **Playground** in the sidebar.
2. Pick the model you added from the model selector.
3. Type a test prompt (e.g., `Hi! Reply in one sentence.`) and send it.
4. Optional: adjust the **system prompt** or **temperature**, or compare responses across models once you add a second provider.

*(Note: **Chat** in the sidebar is a simpler end-user chat interface; **Playground** is built for quick testing and tweaking parameters.)*

---

## 8. Connect Your Python Client (`main.py`)

Now route a real Python script through the gateway using the Virtual Key you just created.

1. If you haven't created `.env` yet, copy `.env.example`:

   ```powershell
   # Windows PowerShell
   Copy-Item .env.example .env
   ```

   ```bash
   # macOS / Linux
   cp .env.example .env
   ```

2. Open `.env` and replace `VIRTUAL_KEY` with the `sk-...` key you copied in Section 6:

   ```env
   VIRTUAL_KEY=sk-your-generated-virtual-key
   ```

3. Run the client script (after syncing dependencies with `uv sync` if needed):

   ```bash
   uv run python main.py
   ```

Here's what [`main.py`](./main.py) is doing:

```python
litellm.api_base = "http://localhost:4000"   # Your local gateway, not Groq directly
litellm.api_key = os.getenv("VIRTUAL_KEY")   # Scoped virtual key, NOT master or provider key

response = litellm.completion(
    messages=[{"role": "user", "content": "Hi!"}],
    model="groq/openai/gpt-oss-120b",        # Matches Public Model Name in the UI
    custom_llm_provider="openai",            # Gateway speaks the OpenAI-compatible API
)
```

> **If you added a different model** (e.g., `openai/gpt-4o-mini` or an alias like `fast-chat`), update the `model="..."` line in `main.py` to match your **Public Model Name**.

---

## 9. Watch Traffic & Spend (`Usage` & `Logs`)

Go back to the Admin UI after running `main.py`:

- **Usage** *(OBSERVABILITY → Usage)* — High-level dashboard showing total spend, token counts, request volume, and breakdowns by model, virtual key, or team.
- **Logs** *(OBSERVABILITY → Logs)* — Request-by-request ledger showing timestamp, model, key alias, tokens, latency, status, and cost per call.

### Seeing Prompt & Response Text in Logs

For privacy, LiteLLM hides prompt/response bodies in logs by default (only metadata and cost are recorded). To inspect full prompts during local learning:

1. Go to **Settings → Admin Settings**.
2. In the **Logging Settings** card, toggle **Store Prompts in Spend Logs** on.
3. Send another request from `Playground` or `main.py`, then inspect it in **Logs**.

*(In production, keep this off for sensitive data or configure a short retention period.)*

---

## 10. What Else Is in the UI? (Explore Later)

Once everyone is comfortable with Sections 5–9, here's a one-line map of the other features:

| Feature | Where to find it | Why teams use it |
| :--- | :--- | :--- |
| **Teams & Budgets** | ACCESS CONTROL → `Teams` / `Budgets` | Give each project or department shared model access and spend limits |
| **Internal Users** | ACCESS CONTROL → `Internal Users` | Create personal UI logins with roles (`proxy_admin`, internal user, viewer) |
| **AI Hub** | DEVELOPER TOOLS → `AI Hub` | Shareable catalog (`/ui/model_hub_table`) so devs can discover available models |
| **API Reference** | DEVELOPER TOOLS → `API Reference` | Interactive Swagger/OpenAPI docs for every gateway endpoint |
| **Guardrails & Policies** | AI GATEWAY → `Guardrails` / `Policies` | Filter PII, block unsafe prompts, or enforce rules before/after LLM calls |
| **Router Settings** | SETTINGS → `Router Settings` | Retries, load balancing, and automatic fallbacks when a provider fails |
| **Caching** | DEVELOPER TOOLS → Experimental → `Caching` | Cache repeated responses to save latency and cost |
| **MCP Servers** | AI GATEWAY → `MCP Servers` | Register and govern Model Context Protocol tool servers centrally |

---

## 11. Common Gotchas & Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `http://localhost:4000/ui` won't load | Containers still starting or not running | Run `docker compose ps` and `docker compose logs litellm`; wait until `db` is healthy |
| `401 Invalid credentials` on login | Wrong username or password | Use username `admin` and password `sk-1234` (or whatever `LITELLM_MASTER_KEY` is set to) |
| Weak master key warning banner in UI | Local demo config in `docker-compose.yml` | Expected for local bootcamp use; fix before any shared/prod deployment |
| `main.py` says model not found | `model=` doesn't match **Public Model Name** | Match `model` in `main.py` to the exact Public Model Name in **All Models** |
| `main.py` gets `401` / invalid key | `.env` still has the placeholder key from `.env.example`, or wrong key pasted | Create a key in **Virtual Keys**, copy it to `.env` as `VIRTUAL_KEY=sk-...`, and re-run |
| Lost your Virtual Key | Full keys are shown only once at creation | Create a new key in **Virtual Keys** (and delete the old unused one) |
| Saved provider keys stopped working | `LITELLM_SALT_KEY` changed in `docker-compose.yml` | Restore the original `LITELLM_SALT_KEY` or re-enter provider API keys in the UI |
| Prompts are blank inside **Logs** | Prompt logging is off by default | Enable **Store Prompts in Spend Logs** under **Settings → Admin Settings** |
| Requests blocked with budget/rate error | Hit `Max Budget (USD)`, `RPM`, or `TPM` cap | Inspect and adjust the limit on that key inside **Virtual Keys** |

---

## 12. Moving Beyond Local Learning (Security Checklist)

If you deploy this gateway for a real team or project:

1. **Replace `sk-1234`** with a strong random `LITELLM_MASTER_KEY` (starting with `sk-`), and **remove** `LITELLM_DANGEROUSLY_PERMIT_WEAK_OR_UNSET_MASTER_KEY`.
2. **Generate and back up a strong `LITELLM_SALT_KEY`** before storing provider credentials in PostgreSQL.
3. **Stop sharing env login credentials:** go to **Internal Users → + Invite User**, create personal `proxy_admin` accounts, verify login, then set `disable_env_credential_login: true` in a `config.yaml` (or configure SSO).
4. **Scope every Virtual Key** to only the required models, a realistic `Max Budget (USD)`, and RPM/TPM limits.
5. **Keep `.env` out of Git** and never paste real provider keys or active virtual keys into code, screenshots, or chat.

---

### Further Reading

- [Project Setup & Architecture (`README.md`)](./README.md)
- [LiteLLM Admin UI Docs](https://docs.litellm.ai/docs/proxy/ui)
- [LiteLLM Model Management](https://docs.litellm.ai/docs/proxy/model_management)
- [LiteLLM Virtual Key Budgets](https://docs.litellm.ai/docs/proxy/key_budgets)
- [LiteLLM Security Best Practices](https://docs.litellm.ai/docs/proxy/security_best_practices)
