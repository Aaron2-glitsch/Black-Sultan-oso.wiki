real_loaded/
├── backend/
│   ├── app.py                      # FastAPI main
│   ├── api/
│   │   ├── routes_bots.py
│   │   ├── routes_wallet.py
│   │   └── routes_events.py
│   ├── core/
│   │   ├── event_bus.py
│   │   ├── state_engine.py
│   │   └── damage_control.py
│   ├── bots/
│   │   ├── base_bot.py
│   │   ├── clicker_bot.py
│   │   ├── runner_bot.py
│   │   └── wallet_bot.py
│   ├── db/
│   │   ├── models.sql
│   │   └── prisma_schema.sql (or alembic)
│   └── Dockerfile
├── frontend/
│   ├── package.json
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/BotManager.jsx
│   │   ├── components/Wallet.jsx
│   │   └── ws-client.js
│   └── Dockerfile
├── infra/
│   ├── docker-compose.yml
│   ├── k8s/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── ci/
│       └── github-actions.yml
├── docs/
│   ├── ARCHITECTURE.md
│   ├── API.md
│   └── LEGAL_README.md# 
├── manifest.json
└── README.md