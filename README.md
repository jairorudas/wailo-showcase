# Wailo — AI-Curated Kids' Video Platform
Live product: https://wailo.site
SaaS platform that curates children's videos with LLM classification in production.
## Architecture
- Frontend: React, Next.js, TypeScript, PWA with cache-first strategy
- Backend: Node.js, NestJS, PostgreSQL, Supabase, Prisma ORM
- Async pipeline: RabbitMQ queues and workers, one video at a time to control concurrency, idempotency to prevent duplicate processing, automatic retries
- AI: Groq LLM API classifying videos as educational, music, and other categories
- Redis feed cache, multi-tenant architecture, JWT/OAuth 2.0, Stripe subscriptions and webhooks
Note: product code is private; this repo is a public showcase.
