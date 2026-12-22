# Glow & Grace — Architecture

**Project:** Premium fine-jewellery e-commerce  
**Stack:** Next.js App Router, TypeScript, Tailwind CSS, PostgreSQL, Prisma  
**Status:** Initial architecture proposal. Items marked “Decision required” need owner confirmation.

## 1. Overview

Glow & Grace is a premium online store for gold, diamond and silver jewellery. It should provide an elegant editorial storefront and reliable commerce operations.

Product families include rings, necklaces and pendants, earrings, bracelets and bangles. Customer features include product discovery, search, filters, variant selection, cart, wishlist, checkout, payments, order history and post-purchase support. Admin features include catalogue, variants, pricing, inventory, orders, customers, coupons and reviews.

This is a production-oriented application, not merely a static UI demo.

## 2. Architecture principles

1. Start with a **modular monolith**, not microservices.
2. The server is authoritative for price, discount, stock, permissions and payment state.
3. Separate parent products from purchasable variants/SKUs.
4. Preserve order-time snapshots of product details, prices and addresses.
5. Use database constraints and transactions for important business rules.
6. Validate untrusted input at server boundaries.
7. Enforce authorization on the server for every protected operation.
8. Keep business logic testable and separate from UI components.
9. Build responsive and accessible experiences from the beginning.

## 3. Proposed technology

| Area | Proposal | Purpose |
|---|---|---|
| Framework | Next.js App Router | Full-stack React framework |
| Language | TypeScript | Static typing |
| Styling | Tailwind CSS | Styling system |
| UI | shadcn/ui where useful | Accessible primitives |
| Database | PostgreSQL | Relational data |
| ORM | Prisma | Schema, queries, migrations |
| Validation | Zod | Runtime validation |
| Authentication | Auth.js or approved alternative | Sessions and sign-in |
| Payments | Razorpay (possible India-first choice) | Payment processing |
| Media | Cloudinary (possible choice) | Product images |
| Email | Resend (possible choice) | Transactional email |
| Tests | Vitest and Playwright | Unit and browser tests |
| Hosting | Vercel (possible choice) | Next.js hosting |
| Monitoring | Sentry or approved alternative | Errors and performance |

**Decision required:** Confirm providers before integration. Do not assume accounts, credentials or paid plans exist.

## 4. High-level architecture

```text
Customer / Admin browser
          |
          v
       Next.js
  Storefront / Account / Admin
          |
          v
    Server-side modules
  - Identity and access
  - Catalog and collections
  - Jewellery specifications
  - Pricing
  - Inventory
  - Cart and wishlist
  - Checkout and orders
  - Payments and refunds
  - Shipping and notifications
          |
          v
      Prisma layer
          |
          v
       PostgreSQL

External services: payment gateway, media storage,
email, shipping and monitoring.
```

Typical flow: browser request → Server Component/Route Handler/Server Action → Zod validation → authentication and authorization → service/business rules → Prisma/database transaction → safe result to UI.

Use Server Components for most reads. Use Client Components only when browser interaction or local state is needed. Never expose secrets or privileged business logic to the browser.

## 5. Suggested folder structure

```text
src/
  app/
    (store)/        # home, collections, products, cart, checkout
    (account)/      # customer account
    admin/          # admin pages
    api/            # route handlers and webhooks
  components/
    ui/ layout/ home/ products/ cart/ admin/
  modules/
    auth/ users/ catalog/ jewellery/ pricing/ inventory/
    cart/ wishlist/ checkout/ orders/ payments/
    shipping/ reviews/ coupons/ notifications/
  lib/
    db/ auth/ env/ validations/ integrations/ observability/
  hooks/
  types/
  utils/
prisma/
  schema.prisma
  migrations/
tests/
```

Keep route files and Server Actions thin. Place business logic in the relevant module service.

## 6. Domain and database model

This is a conceptual model; add appropriate indexes, constraints, foreign keys and deletion rules when implementing Prisma schema.

### Identity
- **User:** id, name, unique email, password hash if credentials are used, role, email verification and timestamps.
- **Address:** user, recipient/contact, address lines, city, state, postal code, country, type/default and timestamps.
- Store address snapshots on orders so later edits do not rewrite order history.

### Catalog
- **Category:** name, slug, description, image, active status.
- **Collection:** name, slug, description, image, active status.
- **Product:** name, slug, short/long description, category, publication status, SEO fields and timestamps.
- **ProductCollection:** join table if products can appear in multiple collections.
- **ProductImage:** product, URL, alt text, display position and primary flag.

### Jewellery and variants
- **Metal:** name, colour and active status.
- **Purity:** metal, label, fineness and karat where applicable.
- **ProductVariant:** product, unique SKU, metal, purity, finish, size/length, gross weight, net metal weight and active status.
- **Gemstone:** name and type.
- **VariantGemstone:** variant, gemstone, carat/grading attributes, quantity and setting.
- **Certificate:** product/variant, certificate number, issuer/type, issue date, secure document reference and verification metadata.

Gold may use 14K, 18K or 22K. Do not assign gold-karat values to silver. Only show diamond attributes (carat, cut, colour, clarity) when verified. Uploading a certificate is not proof of authenticity. Never invent hallmark, grading or certification claims.

### Pricing
- **MetalRate:** metal/purity, rate per gram, currency, source, effective time, recorded time and status.
- **PricingRule:** pricing method, making-charge method/value, stone charges, tax reference and effective dates.
- Possible models: fixed retail price, weight-based price or hybrid pricing.

**Decision required:** Choose the actual pricing model per product category. Do not assume all jewellery is weight-priced or hardcode a universal formula.

### Inventory
- **Inventory:** variant/SKU, on-hand quantity, reserved quantity, available quantity or a consistent derived equivalent, low-stock threshold.
- **StockMovement:** variant, quantity delta, reason/reference, actor and timestamp.
- Inventory belongs to variants. Updates must be atomic and concurrency-safe. Prevent overselling unless a backorder policy is approved.

### Cart and wishlist
- **Cart:** user for signed-in carts, or guest/session identifier, timestamps.
- **CartItem:** cart, variant and quantity.
- **Wishlist/WishlistItem:** user and product/variant references.

**Decision required:** Define guest cart persistence and merge-on-sign-in behaviour. A cart should not reserve stock unless an explicit reservation policy is implemented.

### Orders and payments
- **Order:** unique order number, user, status, currency, subtotal, discount, shipping, tax, total, address snapshots and timestamps.
- **OrderItem:** order, product/variant references, snapshot name/SKU/variant label/jewellery specs, unit price, discount and line total.
- **Payment:** order, provider, provider IDs, amount, currency, status and verification details.
- **PaymentWebhookEvent:** unique provider event ID, event type, processing status and timestamps.
- **Refund:** order/payment, amount, reason, provider reference and status.

Potential later models: Shipment, ReturnRequest, Review, Coupon, CouponRedemption, Notification and AuditLog.

## 7. Jewellery pricing

The server calculates authoritative prices. The browser may display an estimate, but checkout must revalidate it.

Illustrative breakdown:

```text
Metal value
+ Making charges
+ Stone / gemstone charges
+ Other approved charges
- Discount
+ Applicable taxes
= Final payable amount
```

This is illustrative, not a universal or legally approved formula. Confirm the real formula and tax treatment for the store's market.

Rules:
- Use decimal-safe money handling, not ordinary JavaScript floating-point arithmetic.
- Store explicit currency and consistent rounding rules.
- Record the rate and pricing-rule version used for an order.
- Revalidate at checkout and explain price changes.
- Preserve final prices in order snapshots.
- Current metal rates must not alter historical orders.
- Audit manual price overrides.

**Decisions required:** pricing model, metal-rate source/frequency, quote expiry, currency, tax and invoice rules.

## 8. Inventory and order lifecycle

Recheck stock at checkout. Use atomic updates and stock movement records. Define when stock is reserved, deducted and released. Do not reserve stock simply because an item is in a cart unless the owner approves it.

Suggested statuses:

```text
PENDING_PAYMENT
PAYMENT_FAILED
CONFIRMED
PROCESSING
SHIPPED
OUT_FOR_DELIVERY
DELIVERED
CANCELLED
RETURN_REQUESTED
RETURN_APPROVED
RETURNED
REFUND_PENDING
REFUNDED
```

Treat these as a proposal. Implement allowed transitions and verify which actor can perform each transition.

Checkout sequence:
1. Validate cart, variants, quantities and address.
2. Recalculate price and discounts on the server.
3. Recheck inventory.
4. Create a pending order/payment attempt safely.
5. Create payment request with provider.
6. Verify provider response server-side.
7. Process signed webhooks idempotently.
8. Update payment, order and inventory according to policy.
9. Send notifications after database changes commit.

Do not hold a database transaction open during an external payment request. Handle duplicate, delayed and out-of-order webhooks.

## 9. Payments

Razorpay is a possible India-first provider, subject to confirmation.

- Create payment orders on the server.
- Verify signatures and webhook authenticity server-side.
- Verify order association, amount and currency.
- Use idempotency/unique event records to prevent duplicate processing.
- A browser redirect or success screen is not proof of payment.
- Keep provider secrets server-only.
- Test with sandbox credentials first.
- Define failure, cancellation, refund and reconciliation flows.
- Never store raw card details.

## 10. Authentication and authorization

Initial roles may be `CUSTOMER` and `ADMIN`. Add other roles only when needed.

Use secure sessions/cookies. Check ownership for customer addresses, carts and orders. Check admin permission on every server-side admin operation. Add email verification and secure password reset if credentials are used. Apply least privilege and audit sensitive admin changes. Hiding a link in the UI is not authorization.

## 11. API conventions

Possible endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/products` | List and filter products |
| GET | `/api/products/[slug]` | Product details |
| GET | `/api/collections` | Collections |
| POST | `/api/cart/items` | Add cart item |
| PATCH | `/api/cart/items/[id]` | Update quantity |
| DELETE | `/api/cart/items/[id]` | Remove item |
| POST | `/api/checkout` | Start checkout |
| POST | `/api/payments/webhook` | Provider webhook |
| GET | `/api/orders` | Current user's orders |
| GET | `/api/orders/[orderNumber]` | Authorized order details |

Use Route Handlers for public endpoints and webhooks. Server Actions are suitable for first-party mutations where appropriate. Every mutation must validate input, authenticate/authorize, apply service rules, use transactions when needed and return safe errors. Do not leak raw database errors.

## 12. Media and certificates

Cloudinary is a possible provider, subject to confirmation. Authorize uploads on the server; validate file size, MIME type and content; use controlled storage keys; store metadata in the database; optimize responsive images and provide alt text. Keep private documents private. A file upload does not establish authenticity.

## 13. Route map

**Storefront:** `/`, `/collections`, `/collections/[slug]`, `/products`, `/products/[slug]`, `/search`, `/about`, `/journal`, `/size-guide`, `/care-guide`, `/contact`, `/cart`, `/checkout`

**Account:** `/account`, `/account/profile`, `/account/addresses`, `/account/orders`, `/account/orders/[orderNumber]`, `/account/wishlist`

**Admin:** `/admin`, `/admin/products`, `/admin/products/new`, `/admin/products/[id]`, `/admin/categories`, `/admin/collections`, `/admin/inventory`, `/admin/pricing`, `/admin/orders`, `/admin/orders/[id]`, `/admin/customers`, `/admin/coupons`, `/admin/reviews`, `/admin/settings`

## 14. UI and design direction

`design.md` is the single source for visual design. The brand is **Glow & Grace**; the "Gémma" name and content in the reference are not used.

Tokens (define once in `globals.css`, expose to Tailwind):

```css
:root {
  --color-surface: #F4F0F1;
  --color-tile: #EDE7E7;
  --color-ink: #090506;
  --color-action: #181212;
  --color-text-secondary: #575354;
  --color-text-muted: #6F6A6B;
  --color-divider: #DDD6D7;
  --color-wine: #4F1D26;
  --color-wine-deep: #370003;
  --color-hero-dark: #100708;
  --font-display: "Noto Serif Display", Georgia, serif;
  --font-body: "Inter", system-ui, sans-serif;
  --page-padding: 40px; /* 16px below 768px */
  --grid-gap: 32px;
  --radius-pill: 999px;
}
```

Load fonts with `next/font`.

### Screens and components

| Design screen | Route | Components |
|---|---|---|
| Hero | `/` | `Header`, `Hero` |
| Catalogue grid | `/products`, `/collections/[slug]` | `FeatureCarousel`, `ProductCard`, `ProductGrid` |
| Product detail | `/products/[slug]` | `Breadcrumb`, `ProductGallery`, `SizeSelector`, `SpecList`, `WishlistButton`, `AddToCartButton` |

Screens not in the design (cart, checkout, account, admin) reuse the same tokens, buttons and type. Show the owner a plan before building them.

### Data the product page needs
- Product name, description, collection and category
- Images with display order and alt text
- Variants: size, price, stock
- Specifications: material, finish, plating, silhouette, set contents, style. Show a row only when real data exists.

The schema in section 6 does not yet cover plating, silhouette, set contents or style. Propose fields for them when designing the schema.

### Header links

| Label | Route |
|---|---|
| Catalog | `/products` |
| Collections | `/collections` |
| Contacts | `/contact` |
| Special Offers, Bestsellers, Stores, Delivery | **Decision required:** keep each link or remove it |
| Account icon | `/account` |
| Bag icon | `/cart` |

Bestsellers must come from real sales data.

## 15. Non-functional requirements

**Security:** server authorization and ownership checks, Zod validation, secure sessions, rate limiting, upload validation, secret management, verified payment webhooks and audit logs.

**Reliability:** transactions, idempotency, explicit order state machine, retry-safe webhooks, safe errors, backups and recovery plan.

**Performance:** optimized images, server rendering for catalogue content, pagination, query indexes, avoid N+1 queries, deliberate caching/invalidation and Core Web Vitals monitoring.

**Accessibility:** semantic HTML, keyboard support, visible focus, accessible forms, contrast, alt text and reduced-motion support.

**SEO:** unique metadata, canonical URLs, sitemap/robots, clean slugs, accurate product structured data and social metadata.

## 16. Testing

- Unit: pricing, discounts, validation and state transitions.
- Integration: catalog, inventory and order services.
- Payment: signature verification, duplicate and failed webhooks.
- End-to-end: browse → select variant → cart → checkout → order.
- Admin: product creation, stock and order operations.
- Security: authorization, ownership, upload validation and rate limits.

Use test data and sandbox payment credentials. Never use production customer/payment data in automated tests.

## 17. Deployment and operations

Possible approach: Vercel, managed PostgreSQL, approved payment/media/email providers and GitHub CI. Keep local, preview and production credentials separate. Review migrations, configure backups, test recovery, verify webhook URLs, monitor errors and document rollback.

Deployment alone does not make the project production-ready.

## 18. Decisions to confirm

1. Target market/countries and currency
2. Fixed, weight-based or hybrid pricing
3. Metal-rate source and update frequency
4. Hallmark and certificate requirements
5. Payment gateway and COD policy
6. Shipping, insurance and tracking
7. Cancellation, return, exchange and refund policies
8. Tax and invoice rules
9. Authentication method
10. Media and email providers
11. Logo and product assets (fonts follow `design.md`)
12. Header links: Special Offers, Bestsellers, Stores, Delivery

## 19. Milestones

1. Inspect repository and confirm foundation.
2. Add design tokens, fonts and storefront shell.
3. Build responsive homepage and navigation.
4. Configure PostgreSQL and Prisma.
5. Implement catalog and jewellery schema.
6. Build listing, filtering and product details.
7. Add authentication and account.
8. Implement pricing and inventory.
9. Build cart and wishlist.
10. Implement checkout and orders.
11. Integrate payment and webhooks.
12. Build admin tools.
13. Add shipping, returns, refunds and notifications.
14. Complete tests, security, SEO and monitoring.
15. Deploy with backups and operational checks.
