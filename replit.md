# SellMySkill — AI Side-Hustle Launcher

An AI-powered business kit generator. Users describe their skill, and 8 specialized AI agents produce a complete business kit: landing page copy, pricing tiers, social calendar, pitch deck, storefront guide, sales tracking, business setup checklist, and email templates.

## Architecture

- **Frontend**: Vue 3 + Vite (port 5000) — `frontend/`
- **Backend**: FastAPI + Uvicorn (port 8000) — `server/`, `server_main.py`
- **Orchestration Engine**: `workflow/`, `runtime/`, `entity/`
- **Database**: PostgreSQL (Replit built-in, via `DATABASE_URL` env var)

## Key Files

- `server_main.py` — Backend entry point
- `frontend/vite.config.js` — Vite config (proxies `/api` and `/ws` to backend on port 8000)
- `pyproject.toml` — Python dependencies (managed with uv and pip)
- `frontend/package.json` — Node dependencies
- `server/services/db.py` — PostgreSQL connection + schema (psycopg2)
- `server/services/mission_service.py` — 8-agent mission logic, kit generation
- `server/routes/missions.py` — Mission + Kit API endpoints

## Frontend Pages

- `HomeView.vue` — Landing page with hero, YouTube product overview embed, tabs (Team / Headquarters), active + recent missions
- `MissionsView.vue` — All hustles list + create hustle flow; "View Kit" button on cards
- `MissionChatView.vue` — Chat with agents during a mission; "View Kit" button in header
- `KitView.vue` — **Kit Delivery View** — 8-tab business kit display with:
  - Landing Page, Pricing Tiers, Social Calendar, Pitch Deck, Storefront Guide, Sales Tracking, Email Templates
  - Interactive Setup Checklist (progress saved per user per mission)
  - Copy-to-clipboard for each section
  - Download full kit as .txt
  - Regenerate button (calls LLM or uses rich templates as fallback)
- `AgentOffice3D.vue` — Split-pane 3D office scene (scene + activity feed) with:
  - 8 department rooms with gradient backgrounds, glass front panels, enhanced shadow/depth effects, glowing active states
  - Cute cartoon-style full-body SVG avatars with cheek blush, colored irises, highlight dots, distinct clothing (suits, hoodies, blazers, etc.) and accessories (glasses, headphones, earrings, shield badges)
  - State-aware positioning: agents sit at conference table during planning/briefing, move to desks during execution
  - Doorway-based pathfinding: agents walk through doorways and hallways, routing via side corridors for cross-row travel
  - Presentation room with large screen and podium — clickable to open presentation panel showing agent deliverables/options
  - Whiteboard with scribbles, colored bullets, diagrams, and phase label — mounted near conference table
  - Conference table with "LIVE SESSION" indicator during planning phases
  - `current_task` badge on each agent room, progress bars
  - Filterable auto-scroll activity log panel (right side)
  - 30s tick polling (`POST /api/missions/{id}/tick`) for autonomous agent activity
  - Phase label in header (Briefing/Planning/Review/Executing/Done)
  - LLM-personalized agent messages referencing the user's actual skill/business
- `MissionOffice3DView.vue` — Thin wrapper for office scene with header/nav
- `Sidebar.vue` — Navigation with SellMySkill orange branding

## Workflows

- **Backend**: `python3 server_main.py --host 0.0.0.0 --port 8000` (console output)
- **Start application**: `cd frontend && npm run dev` (webview on port 5000)

## Database Tables

- `users`, `user_sessions` — Authentication
- `missions` — Mission/hustle state (gathering_info → planning → awaiting_approval → executing)
- `mission_messages` — Agent chat messages and collaboration chatter
- `mission_votes` — Team decision voting
- `mission_kits` — Generated business kit content (8 sections per mission, UNIQUE per mission)
- `mission_checklist_items` — Per-user checklist completion state

## API Endpoints (Kit & Activity)

- `GET /api/missions/{id}/kit` — Get existing kit (404 if not generated)
- `POST /api/missions/{id}/kit/generate?force=false` — Generate or regenerate kit
- `GET /api/missions/{id}/kit/checklist` — Get checklist state for user
- `POST /api/missions/{id}/kit/checklist` — Toggle checklist item (item_key, completed)
- `POST /api/missions/{id}/tick` — Generate autonomous agent activity (rate-limited 25s, returns new messages)

## Agent Activity System

- `AGENT_DELIVERABLES` map in `mission_service.py` — maps each agent to their SellMySkill kit deliverable
- `_try_personalized_interaction()` — single LLM call generates multi-agent conversation referencing the user's specific skill/business; falls back to `_generate_template_interaction()` on failure
- `tick_mission()` — generates 1-2 agent interactions per tick, returns only new messages
- Frontend polls tick every 30s during executing status, appends new messages with dedup by ID

## Environment Variables

- `DATABASE_URL` — PostgreSQL connection string (auto-set by Replit)
- `OPENAI_API_KEY` — OpenAI API key (optional; kit falls back to rich templates if missing)
- `JWT_SECRET` — JWT signing secret (set in .replit userenv)

## Branding

- Accent color: **orange (#f0883e / #ffa657)**
- All `PowerSymphony` references replaced with `SellMySkill`
- Auth pages (Login, Signup), Sidebar, and all views use orange gradient

## Notes

- `cartopy` removed from pyproject.toml — causes pycairo compilation timeout in Replit
- `runtime/__init__.py` uses lazy imports to prevent circular imports
- The MCP server mount emits a non-fatal warning about `FastMCP.mount()` API change
- Kit generation uses LLM (gpt-4o-mini via `OPENAI_API_KEY`) with rich template fallback
- `buildGoal(skill)` in MissionsView wraps skill description into an 8-deliverable prompt
- Agent IDs: `team_leader`, `market_researcher`, `product_strategist`, `core_engineer`, `integration_engineer`, `tester_compliance`, `sales_marketing`, `fundraising_ops`
