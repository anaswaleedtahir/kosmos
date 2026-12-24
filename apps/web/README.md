# Kosmos storefront

Customer-facing Next.js app (App Router). It also acts as the backend-for-frontend: the browser talks only to this app, which calls the backend services.

Checkout is mocked in the browser until `order-service` is built.

## Run it

From the repo root:

```bash
pnpm install
cp apps/web/.env.local.example apps/web/.env.local
pnpm --filter @kosmos/web dev
```

The app expects `iam-service` and `catalog-service` to be running (see the root README).

More detail: [CONTEXT.md](./CONTEXT.md)
