# Moslhey AI Chatbot

An AI chatbot project maintained under the **Moslhey** brand, built on the open-source Chat SDK / Next.js AI SDK foundation.

> This repository contains an adapted project based on an upstream open-source template. Review the upstream license and retain required notices when modifying or redistributing the code.

**Owner:** Mahmoud Mohammed Moslhey · **GitHub:** [@Moslhi](https://github.com/Moslhi)

---

<a href="https://chat.vercel.ai/">
  <img alt="Next.js and AI SDK chatbot foundation" src="app/(chat)/opengraph-image.png">
  <h2 align="center">Chat SDK foundation</h2>
</a>

<p align="center">
    An open-source template built with Next.js and the AI SDK for building chatbot applications.
</p>

<p align="center">
  <a href="https://chat-sdk.dev"><strong>Read Docs</strong></a> ·
  <a href="#features"><strong>Features</strong></a> ·
  <a href="#model-providers"><strong>Model Providers</strong></a> ·
  <a href="#deploy-your-own"><strong>Deploy Your Own</strong></a> ·
  <a href="#running-locally"><strong>Running locally</strong></a>
</p>

## Features

- [Next.js](https://nextjs.org) App Router, React Server Components, and Server Actions.
- [AI SDK](https://ai-sdk.dev/docs/introduction) for text generation, structured outputs, and tool calls.
- [shadcn/ui](https://ui.shadcn.com), Tailwind CSS, and Radix UI.
- Data persistence with Neon Serverless Postgres and Vercel Blob.
- Authentication with Auth.js.

## Model providers

The template foundation uses the [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) to access multiple model providers. The default configuration includes xAI models routed through the gateway. Providers can be changed according to the project's configuration.

### AI Gateway authentication

For Vercel deployments, authentication can be handled through OIDC. For non-Vercel deployments, configure `AI_GATEWAY_API_KEY` in your local environment. Never commit `.env` or `.env.local` files.

## Deploy your own

Use the Vercel deployment flow after configuring the required environment variables and reviewing the project settings.

## Running locally

1. Install the required package manager (pnpm is specified in `package.json`).
2. Configure the variables listed in `.env.example`.
3. Install dependencies and start the development server:

```bash
pnpm install
pnpm dev
```

The development server runs at [http://localhost:3000](http://localhost:3000).

---

**Moslhey** · Mahmoud Mohammed Moslhey · [GitHub](https://github.com/Moslhi)
