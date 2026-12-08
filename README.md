![Agentic Football Banner](img/banner.png)

# Agentic Football

A 5v5 interactive AI soccer simulator and hands-on workshop built with Google ADK, the Agent2Agent (A2A) protocol, FastMCP, and Phaser 2D. Type tactical shouts from the touchline and watch a Head Coach agent delegate over A2A to a Team Captain, who coordinates four specialist player agents updating live tactical JSON profiles and reporting match fitness over MCP.

## Architecture

```mermaid
flowchart LR
    UI["Phaser 2D Game Client<br/>(Vite :5173)"] -->|"Coach shouts (/run_sse)"| Coach["Head Coach Agent<br/>(ADK Web :8000)"]
    Coach -->|"A2A protocol"| Captain["Team Captain Agent<br/>(A2A Server :8001)"]
    Captain --> Def["Defender Agent"]
    Captain --> Mid["Midfielder Agent"]
    Captain --> Fwd["Forward Agent"]
    Captain --> GK["Goalkeeper Agent"]
    Def & Mid & Fwd & GK -->|"update_profile"| State["player_state/*.json<br/>(27+ tactical attributes)"]
    Def & Mid & Fwd & GK -->|"MCP over stdio"| MCP["FastMCP Condition Server<br/>(report_injury / request_substitution)"]
    State -->|"live poll"| UI
    MCP -->|"substitutions.json"| UI
```

## Two-lab structure

- **LAB01 (Avatar Creator and Tactical Tuning):** FastAPI portal (`LAB01/app.py`) that generates custom red/blue team spritesheets with Gemini image generation and tunes 27+ player attributes per role.
- **LAB02 (Live Multi-Agent Simulation):** Phaser 2D pitch wired to `ManagerAgent` (Coach), `TeamCaptain` (remote A2A agent), four specialist player agents (Defender, Midfielder, Forward, Goalkeeper), and `football_mcp_server.py` (FastMCP stdio tool server).

## Quick start

If you are following the guided hands-on workshop (building each agent step by step from the task templates on `main`), start with **[LAB_INSTRUCTIONS.md](LAB_INSTRUCTIONS.md)**.

To run the completed reference simulation locally:

```bash
git clone https://github.com/salomonerobert/agent-football.git
cd agent-football
git checkout completed-labs
cp .env.example .env
# Fill in GOOGLE_CLOUD_PROJECT and GOOGLE_CLOUD_LOCATION in .env
source venv/bin/activate
cd LAB02
bash run_lab02.sh
```

Open `http://localhost:5173/`, click **Kick Off!**, and enter tactical shouts in the Coach Bar (for example, `"everyone attack"` or `"park the bus"`).

## Repository layout

```text
agent-football/
├── LAB_INSTRUCTIONS.md          # Participant workshop guide
├── mask.sh                      # Masks solved files into workshop templates
├── LAB01/                       # FastAPI spritesheet generator and tuning UI
│   ├── app.py
│   ├── prompts.py
│   ├── utils.py
│   └── static/
└── LAB02/                       # Phaser 2D pitch + ADK / A2A / MCP agents
    ├── run_lab02.sh             # Starts Vite frontend, Captain A2A, and Coach ADK Web
    ├── football_agents/
    │   ├── agent.py             # Head Coach (ManagerAgent)
    │   ├── captain.py           # Team Captain orchestrator
    │   ├── captain_server.py    # Captain A2A server launcher (:8001)
    │   ├── football_mcp_server.py # FastMCP server (injury & substitution tools)
    │   └── specialist_agents/   # Defender, Midfielder, Forward, Goalkeeper + tools
    └── frontend/                # Vite + Phaser 2D client (:5173)
```

<details>
<summary><b>Maintainer guide: prerequisites, two-branch SOP, and local verification</b></summary>

### Prerequisites

Enable Vertex AI in your Google Cloud project and ensure your account has `roles/aiplatform.user`:

```bash
gcloud auth login
gcloud config set project your-google-cloud-project-id
gcloud services enable aiplatform.googleapis.com
```

Copy `.env.example` to `.env`:

```ini
GOOGLE_GENAI_USE_VERTEXAI=true
GOOGLE_CLOUD_PROJECT=your-google-cloud-project-id
GOOGLE_CLOUD_LOCATION=us-central1
```

### Two-branch workflow (`completed-labs` and `main`)

`completed-labs` holds the solved reference implementation alongside `task_*.py` templates; `main` holds the masked participant workspace.

```mermaid
graph TD
    A["1. Branch from completed-labs"] --> B["2. Edit both solution and task files"]
    B --> C["3. PR and merge into completed-labs"]
    C --> D["4. Run bash mask.sh locally"]
    D --> E["5. Commit masked state and PR into main"]
```

1. Branch off `completed-labs`:
   ```bash
   git checkout completed-labs
   git pull origin completed-labs
   git checkout -b feature/my-feature-name
   ```
2. Update both the solved file (e.g. `defender.py`) and its paired template (`task_defender.py`).
3. Merge your PR into `completed-labs`.
4. Pull updates on your feature branch, run `bash mask.sh` to overwrite solved files with templates, and open a second PR targeting `main`.

### Local testing and E2E verification

**LAB01 (Avatar Creator):**
```bash
cd LAB01
uvicorn app:app --host 127.0.0.1 --port 8002 --reload
```
Open `http://127.0.0.1:8002`, generate spritesheets (verified in `LAB02/frontend/public/assets/sprites/`), and save player profiles (verified in `LAB02/frontend/public/player_state/*.json`).

**LAB02 (Consolidated runner):**
```bash
cd LAB02
bash run_lab02.sh        # Completed reference solution
bash run_lab02.sh task   # Participant task templates
```

**LAB02 (Manual three-terminal launch):**
1. Frontend (`:5173`): `cd LAB02/frontend && npm run dev`
2. Captain A2A (`:8001`): `cd LAB02 && python3 -m football_agents.captain_server`
3. Coach ADK Web (`:8000`): `cd LAB02 && ../venv/bin/adk web football_agents/agent.py`

Verify on `http://localhost:5173/` that a Coach Bar shout flows from Coach to Captain over A2A, triggers specialist `update_profile` calls, and returns the assembled huddle quotes.

</details>

## License

Licensed under the Apache License 2.0. See [LICENSE.md](LICENSE.md).
