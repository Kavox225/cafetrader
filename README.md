# CaféTrader — OSS scaffold pour négoce & import de café vert (FOB / spot)

Objectif
- Scaffolding open‑source pour lancer une plateforme de négoce/import distribution de café vert en Europe (spot + prébooking FOB en container).
- Contrainte forte : tout doit rester gratuit / open‑source (pas d’APIs ou services payants obligatoires).

Contenu du dépôt
- services/backend/ : backend API (FastAPI) — modèles métiers fournis dans docs
- services/web/ : frontend (Next.js) — templates et routes proposées
- infrastructure/docker-compose.yml : pile locale (Postgres, Redis, MinIO, backend, worker)
- docs/architecture.md : architecture et modèles métiers
- .github/workflows/ci.yml : CI basique
- cursor_agent_prompt.txt : prompt prêt à injecter dans Cursor IA pour générer le code

Quickstart local (Docker)
1. Installer Docker & Docker Compose.
2. À la racine du repo : docker compose up --build
3. Services exposés (par défaut)
   - Backend API : http://localhost:8000
   - MinIO (S3) : http://localhost:9000 (access/secret dans docker-compose)
   - PgAdmin / Admin (optionnel) : voir docker-compose

Principes techniques (tout gratuit)
- Base de données : PostgreSQL
- Backend : Python (FastAPI)
- API : REST (OpenAPI via FastAPI)
- Queue / cache : Redis (Celery optionnel)
- Stockage fichiers : MinIO (S3-compatible, open source)
- CI : GitHub Actions (free tier)
- Auth : JWT + email verification (ou Django admin pour début)
- Paiements : workflow manuel (virement SEPA) + génération de factures PDF ; intégrations payantes (Stripe, Adyen) laissées optionnelles et désactivées par défaut

Sources de données gratuites (conseillées)
- Taux FX : European Central Bank (ECB) API (gratuit)
- Statistiques café : ICO (public)
- Codes pays / ports : data publiques (UN/UNLOCODE datasets) ou listes CSV

Pour la suite (instructions pour Cursor IA)
- Voir `cursor_agent_prompt.txt` : prompt détaillé pas à pas (modèles, endpoints, tests unitaires, seed data).
- Priorité MVP : product catalog, supplier onboarding (KYC manuel), RFQ → order → booking container → proforma invoice PDF.

Licence
- MIT (fichier LICENSE fourni)