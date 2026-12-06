---
paths:
  - "**/api/**"
  - "**/actions/**"
  - "**/app/**/route.ts"
---

## AI SDK

- When the project uses the Vercel AI SDK (`ai` package), use it for all AI features: `streamText`/`generateText`/`generateObject`, `useChat`/`useCompletion` in React.
- Never call provider APIs directly unless the SDK lacks the feature.
- Keep AI logic in server actions or API routes, never client components.
