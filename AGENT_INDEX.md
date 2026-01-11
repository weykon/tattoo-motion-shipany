# ShipAny Template Two - Agent Integration Index

Purpose: keep ShipAny "fixed code" ready for Create-Together skills. This index
maps reusable modules to file paths so agents can copy the right bundles into
target projects. Keep the code private per ShipAny license.

## High-level map
- App routes: `src/app` (admin + user settings)
- Integrations: `src/extensions` (payment, analytics, email, ai, etc.)
- Shared core: `src/shared` (services, models, UI blocks)
- Platform core: `src/core` (auth, db, i18n, rbac, theme)
- Config + schema: `src/config`
- Ops scripts: `scripts` (RBAC helpers)

## Payments (Stripe/Creem/PayPal)
Core providers:
- `src/extensions/payment/stripe.ts`
- `src/extensions/payment/creem.ts`
- `src/extensions/payment/paypal.ts`
- `src/extensions/payment/types.ts`
- `src/extensions/payment/index.ts`

Service orchestration:
- `src/shared/services/payment.ts`

API routes:
- `src/app/api/payment/checkout/route.ts`
- `src/app/api/payment/callback/route.ts`
- `src/app/api/payment/notify/[provider]/route.ts`

Models + DB:
- `src/shared/models/order.ts`
- `src/shared/models/subscription.ts`
- `src/config/db/schema.ts`

User billing UI:
- `src/shared/blocks/payment/payment-providers.tsx`
- `src/themes/default/blocks/pricing.tsx`
- `src/app/[locale]/(landing)/settings/billing/*`
- `src/app/[locale]/(landing)/settings/payments/*`
- `src/app/[locale]/(landing)/settings/invoices/*`
- `src/config/locale/messages/*/settings/billing.json`
- `src/config/locale/messages/*/settings/payments.json`
- `src/config/locale/messages/*/pages/pricing.json`

Admin payment UI:
- `src/app/[locale]/(admin)/admin/payments/*`
- `src/app/[locale]/(admin)/admin/subscriptions/*`
- `src/config/locale/messages/*/admin/payments.json`
- `src/config/locale/messages/*/admin/subscriptions.json`

Payment settings schema (keys + defaults):
- `src/shared/services/settings.ts`

## Admin dashboard + RBAC
Admin routes:
- `src/app/[locale]/(admin)/layout.tsx`
- `src/app/[locale]/(admin)/admin/*`

Dashboard UI blocks:
- `src/shared/blocks/dashboard/*`

RBAC logic:
- `src/shared/services/rbac.ts`
- `src/core/rbac/index.ts`
- `src/core/rbac/permission.ts`

RBAC scripts:
- `scripts/init-rbac.ts`
- `scripts/assign-role.ts`

Admin settings definition:
- `src/shared/services/settings.ts`

## Auth (Better Auth)
Auth core:
- `src/core/auth/config.ts`
- `src/core/auth/index.ts`
- `src/core/auth/client.ts`

Auth API:
- `src/app/api/auth/[...all]/route.ts`

Access checks:
- `src/proxy.ts`
- `src/shared/models/user.ts`

## Database + schema
Database config + connection:
- `src/core/db/config.ts`
- `src/core/db/index.ts`

Schema:
- `src/config/db/schema.ts`

## Settings, i18n, and config
Env + app config:
- `src/config/index.ts`

Settings definitions:
- `src/shared/services/settings.ts`

i18n + locale:
- `src/core/i18n/*`
- `src/config/locale/*`

## Other extension bundles
If needed, copy from these integration folders:
- `src/extensions/ads`
- `src/extensions/affiliate`
- `src/extensions/ai`
- `src/extensions/analytics`
- `src/extensions/customer-service`
- `src/extensions/email`
- `src/extensions/storage`

## Suggested copy bundles (agent-friendly)
Stripe/Creem payments:
- Payment providers + service + API routes + models + settings + billing UI

Admin console:
- Admin routes + dashboard blocks + RBAC + settings schema + locale messages

Auth baseline:
- Core auth + auth API + proxy guard + user model

## Dependency reminder
When copying code into a target project, also check `package.json` in this
template for required dependencies (e.g., `stripe`, `creem`, `better-auth`,
`drizzle-orm`, UI libs).
