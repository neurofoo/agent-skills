# Wardley Mapping Examples

## Example 1: E-Commerce Platform

**User**: Online shopper
**User Need**: Buy products conveniently

### Value Chain

| Component | Depends On | Evolution Stage |
|-----------|------------|-----------------|
| Convenient Purchase | Product Discovery, Checkout | Visible - User Need |
| Product Discovery | Search, Recommendations | Product (III) |
| Checkout | Payment Processing, Cart | Product (III) |
| Recommendations | ML Models, User Data | Custom (II) |
| Search | Search Index, NLP | Product (III) |
| Payment Processing | Payment Gateway | Commodity (IV) |
| User Data | Database, Analytics | Product (III) |
| ML Models | Compute, Data Science | Custom (II) |
| Compute | Cloud Infrastructure | Commodity (IV) |
| Database | Cloud Infrastructure | Commodity (IV) |

### Map Visualization

```
VISIBLE   │ [Convenient Purchase]
          │      │
          │  ┌───┴───┐
          │ [Discovery] [Checkout]
          │      │         │
          │  ┌───┴───┐     │
          │[Search][Recs]  │
          │    │     │     │
          │    │  [ML]     │
          │    │     │     │
INVISIBLE │[Index] [Data] [Payment]
          │         │
          │    [Database]
          │         │
          │    [Compute]
          └────┬─────┬─────┬─────┬────►
            GENESIS CUSTOM PROD COMMODITY
```

### Strategic Insights

**Differentiators** (left side):
- Recommendations/ML models — Custom, competitive advantage
- User data and how we use it — Our edge

**Commodities** (right side):
- Payment processing — Buy (Stripe, etc.)
- Compute and database — Buy (AWS, etc.)
- Search — Mostly commodity, buy (Elasticsearch/Algolia)

**Evolving**:
- Recommendations moving toward Product as tools commoditize
- Search is commodity; NLP for search is still Custom

**Recommendations**:
1. Invest in recommendations/personalization (differentiator)
2. Don't build payment processing (commodity)
3. Watch for when ML tools become commodity (may change strategy)

---

## Example 2: SaaS Startup Stack

**User**: Business user
**User Need**: Solve [business problem] efficiently

### Value Chain

| Component | Evolution Stage | Build vs Buy |
|-----------|-----------------|--------------|
| Business Solution | Product (III) | BUILD - this is the product |
| User Interface | Product (III) | BUILD - part of product |
| Business Logic | Custom (II) | BUILD - core differentiator |
| API | Product (III) | BUILD - product interface |
| Authentication | Commodity (IV) | BUY (Auth0, Cognito) |
| Database | Commodity (IV) | BUY (Postgres, managed) |
| Hosting | Commodity (IV) | BUY (AWS, GCP, etc.) |
| Monitoring | Product (III) | BUY (Datadog, etc.) |
| Analytics | Product (III) | BUY (Segment, Amplitude) |

### Strategic Insights

**Build** (Custom/Genesis):
- Core business logic — Your differentiator
- User experience — Your product

**Buy** (Commodity):
- Authentication — Auth0, Firebase Auth
- Database — Managed Postgres/MySQL
- Hosting — Cloud providers
- Monitoring — Datadog, New Relic

**Build or Buy** (Product stage):
- Analytics — Consider building if data is core to value prop
- API gateway — Usually buy at startup scale

**Inertia Warning**:
- Don't build auth "because we want control"
- Don't build monitoring "because it's simple"
- Focus engineering on what differentiates

---

## Example 3: Mapping a Market Shift

**Context**: Traditional taxi company seeing Uber/Lyft

### Before (Traditional Taxi)

| Component | Evolution | Status |
|-----------|-----------|--------|
| Get a ride | User need | |
| Hail/call dispatch | Custom (II) | Phone calls, street hails |
| Dispatch | Custom (II) | Human dispatchers |
| Driver management | Custom (II) | Employee/license model |
| Vehicles | Product (III) | Owned or leased fleet |
| Payment | Custom (II) | Cash, in-car credit |

### After (Rideshare)

| Component | Evolution | Shift |
|-----------|-----------|-------|
| Get a ride | User need | Same |
| Request via app | Commodity (IV) | Mobile app |
| Dispatch | Commodity (IV) | Algorithmic, instant |
| Driver management | Product (III) | Gig economy platform |
| Vehicles | Commodity (IV) | Driver-owned |
| Payment | Commodity (IV) | In-app, automated |

### What Happened

**Commoditization** across the stack:
- Dispatch: Human → Algorithm (massive cost reduction)
- Vehicles: Fleet ownership → Driver-owned (asset-light)
- Payment: Per-ride handling → Integrated (seamless)

**Inertia** that killed traditional taxis:
- "Dispatchers are our competitive advantage"
- "We need to own vehicles for quality"
- "Regulation protects us"

**Strategic Lesson**:
When multiple components commoditize simultaneously, the entire value chain can be disrupted. Taxi companies couldn't adapt because their whole model assumed Custom-stage components.

---

## Example 4: Build vs Buy Decision

**Context**: Team debating whether to build internal analytics or buy

### Map the Components

| Component | Evolution Stage | Evidence |
|-----------|-----------------|----------|
| Product analytics | Product (III) | Multiple vendors exist (Amplitude, Mixpanel) |
| Custom metrics | Custom (II) | Our specific KPIs, unique to our business |
| Data pipeline | Product (III) | Tools available (Fivetran, Stitch) |
| Data warehouse | Commodity (IV) | Snowflake, BigQuery, etc. |
| Visualization | Product (III) | Tableau, Metabase, Looker |

### Analysis

**What to build**:
- Custom metrics and dashboards for your specific use cases
- Integration layer that connects tools to your specific needs

**What to buy**:
- Data warehouse — Always buy (commodity)
- Basic product analytics — Buy (Amplitude/Mixpanel)
- Data pipeline — Buy (Fivetran/Stitch)

**What to evaluate**:
- Visualization — Depends on how custom needs are
- If your analytics ARE the product, build more

### Decision Framework

| If Analytics Is... | Then... |
|-------------------|---------|
| Supporting the business | Buy standard tools |
| Part of the product | Build custom layer on bought infrastructure |
| The product itself | Build more, but still buy commodity layers |

**Recommendation**: Buy analytics tool (Amplitude), buy data warehouse (Snowflake), build only the custom dashboards and metrics unique to your business.

---

## Mapping Tips

1. **Start with user need** — Top of the map
2. **Work backward** — What does the user need require?
3. **Be honest about evolution** — Don't claim Custom when it's Commodity
4. **Look for movement** — What's evolving right now?
5. **Identify inertia** — Where would the org resist change?
6. **Make decisions visible** — Use the map to communicate strategy
