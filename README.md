# Nexus-ultra-hub
A multi-module SaaS platform combining an AI prompt marketplace, social content creator, embeddable chatbot widget builder, referral/affiliate engine, AI website generator, and social media management tooling.
Nexus Ultra
A multi-module SaaS platform combining an AI prompt marketplace, social content creator, embeddable chatbot widget builder, referral/affiliate engine, AI website generator, and social media management tooling.
Status: Active development. Core commerce, content, and automation modules are built; a few integration surfaces (listed below) are still in progress.
Tech Stack
Layer
Technology
Frontend
Next.js 15, React 19
Database
Supabase (Postgres + pgvector)
Auth
Firebase Auth
Payments
Stripe (Connect Express, 20% platform fee splits)
AI
Claude API, with OpenAI GPT-4o as fallback
Hosting
Vercel
Modules
Shipped
Referral commission engine — ledger-based commission tracking
Affiliate tracking dashboard — click/conversion attribution
Viral sharing system — shareable links with reward triggers
AI prompt marketplace — pgvector-backed semantic search over listed prompts
AI social content creator — generates platform-specific post drafts
Embeddable chatbot widget — RAG pipeline via pgvector + Claude
Social media OAuth connect/scheduler — connect accounts, schedule posts
OAuth token refresh — AES-256-GCM encrypted token storage and rotation
AI website generator — generates deployable static sites from a prompt
Chatbot owner dashboard — widget configuration and conversation logs
AI app builder — Firebase/Firestore-backed app scaffolding
Realtime revenue monitoring — Supabase transactions table (Realtime enabled) + Stripe webhook handler + live MRR/revenue dashboard
In progress
Wildcard subdomain routing for the AI website generator
Post analytics sync (scheduled posts → engagement metrics)
Facebook/Instagram OAuth token refresh
Creator dashboard UI
Signup credit grants
Architecture Notes
Row-Level Security (RLS): enforced throughout Supabase for row-level ownership on all user-scoped tables.
Rate limiting: in-memory, applied per API endpoint (suitable for single-instance deployments; swap for Redis/Upstash before scaling horizontally).
Credits ledger: a shared user_credits table meters usage across AI-driven features (prompt generation, chatbot messages, website builds).
Idempotency: Stripe webhook events are deduplicated on stripe_event_id to safely handle retries.
Environment Variables
Bash
Local Development
Bash
Deployment
Bash
Stripe webhooks must be pointed at /api/webhooks/stripe in the Stripe dashboard for the deployed URL.
Contributing
This is a private, actively developed project. Open an issue or reach out directly before submitting a PR.
License
Proprietary — all rights reserved.