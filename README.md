# AI Study & Competitive Programming Assistant

This is a self-hosted Open WebUI setup connected to OpenRouter (primarily using `deepseek/deepseek-v4.1-flash-1017`). It is configured with custom tutor system prompts and tiered reasoning presets for mathematics exam prep and C++ competitive programming.

## Preview

![Open WebUI Demo](assets/demo-screenshot.png)

DeepSeek explaining and solving a hard national informatics competition problem from MENDO using the custom `C++ / MENDO` preset after a 2-minute chain-of-thought reasoning pass.

## System Architecture

Message flow from the browser to the model and back:

```text
Browser (localhost:3000) ──▶ Docker (Open WebUI) ──▶ OpenRouter API ──▶ DeepSeek V4.1 Flash
```

* **Docker & Persistent Storage (`docker-compose.yml`):** Open WebUI runs inside an isolated container mapped to `localhost:3000`. The `open-webui-data` volume maps `/app/backend/data` to permanent host storage so chat history, user accounts, and imported presets survive container restarts and updates.
* **OpenRouter API Gateway:** Open WebUI uses the OpenAI-compatible API format (`OPENAI_API_BASE_URL`). Pointing that endpoint to OpenRouter routes requests to DeepSeek V4.1 Flash (or any other supported model) on a pay-as-you-go basis.

## Custom Model Presets & Prompt Engineering

These presets are built to improve problem-solving skills rather than act as an answer generator.

### `C++ / MENDO`
In competitive programming, reading a full solution too early tricks your brain into thinking the logic makes sense without building real problem-solving ability. Until you write the code yourself and hit roadblocks, that skill does not develop. Because of that, `C++ / MENDO` is prompted to block full code immediately—forcing you to work through the problem first and only ask for code when you need small hints or want to compare implementations.

A solution that works on small sample inputs can also fail with Time Limit Exceeded (TLE) or wrong answers under tight constraints and edge cases. Checking time/space complexity and boundary conditions first shows whether an approach will survive full test suites. Additionally, standard 32-bit `int` in C++ overflows around $2 \times 10^9$, which silently breaks path counting, products, or prefix sums even when the algorithm itself is right. The model explicitly checks where `long long` is required along with common C++ bugs like off-by-one indexing and uninitialized variables.

### `Matematika / Ucenje`
`Matematika / Ucenje` is prompted to show full step-by-step derivations. Jumping straight to a final answer skips the exact reasoning required on tests and Matura exams, whereas seeing every intermediate step makes it easy to catch sign flips and algebraic mistakes.

The model is also instructed to ground answers strictly in attached PDFs and lecture notes first. Teachers often require specific methods or notation, so feeding the exact lesson material keeps the explanations aligned with what is expected in class.

## Cost & Latency Optimization

A major advantage of this setup is cost control. Using `deepseek/deepseek-v4.1-flash-1017` through OpenRouter's pay-as-you-go system replaces a flat $20/month subscription with prepaid credits—meaning $5 can easily last a month of daily studying while still allowing you to switch to heavier frontier models for a few cents when needed.

Models like DeepSeek V4.1 Flash bill both their hidden internal thinking tokens and final visible output at the output token rate. Tuning reasoning effort keeps costs predictable:
* **`low` reasoning effort:** Used for quick questions, syntax checks, and definitions—fast responses with minimal extra token burn.
* **`medium` reasoning effort:** Used for multi-step math proofs and competitive programming problems—gives the model enough thinking budget to verify edge cases and algebra while keeping average queries around `$0.001–$0.002` each.

## Security & Privacy Hardening

* **Local Data Storage:** Open WebUI runs locally on port `3000` and stores chat history on disk in an SQLite database (`webui.db`) rather than third-party consumer interfaces.
* **Zero-Data-Retention Routing & Account Security:** OpenRouter privacy settings restrict routing to providers that do not log or train on prompts, protected by 2FA and prepaid Stripe credit caps (no auto-recharge).
* **Secret Hygiene:** `.gitignore` excludes `.env` and local `.db`/`.sqlite` files from Git, while `.env.example` provides a safe configuration template without exposing API keys.

## Repository Structure

```text
ai-study-assistant/
├── docker-compose.yml      # Container orchestration & persistent volume
├── .env.example            # Template for API base URL and key
├── assets/                 # UI demonstration screenshot
├── models/                 # Exported Open WebUI model presets (JSON)
└── prompts/                # Standalone system prompts (Markdown)
```

## Quickstart (Run It Locally)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/andrej0207/ai-study-assistant.git
   cd ai-study-assistant
   ```

2. **Create your `.env` file from the template:**
   ```bash
   cp .env.example .env
   ```
   *(On Windows PowerShell, use `Copy-Item .env.example .env`.)* Open `.env` and replace `your_openrouter_api_key_here` with your actual OpenRouter API key.

3. **Start Open WebUI with Docker:**
   ```bash
   docker compose up -d
   ```
   Once the container is running, open `http://localhost:3000` in your browser and create your local account.

4. **Import the model presets:**
   Go to **Workspace → Models** in Open WebUI, click **Import**, and select `models/deepseek-presets.json`. The `C++ / MENDO` and `Matematika / Ucenje` models will appear ready to use.