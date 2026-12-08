# InQL

| Attribute | Details |
| :--- | :--- |
| **Edition Compatibility** | Community + Pro |
| **Install Source** | BApp Store |
| **Runtime / Dependencies** | Jython 2.7 |
| **Category** | Modern API, GraphQL & File Upload Surfaces |

## What It Does
InQL (by Doyensec) is a GraphQL security testing extension that queries GraphQL introspection (or loads a schema file), maps out every Query, Mutation, and Subscription, and generates ready-to-send request templates directly in Burp Repeater.

## Where to Use (Attack Surface)
- **GraphQL APIs** (`/graphql`, `/api/graphql`, `/v1/gql`) in modern SaaS, mobile, and React/Apollo apps.
- **Authorization & BOLA testing** across hidden GraphQL mutations and nested object queries.

## Why Use It
Reading a raw GraphQL introspection JSON response manually is painful, and writing valid nested queries with all required arguments takes time. InQL turns introspection into a clean tree of pre-populated GraphQL templates you can send to Repeater or Autorize in one click.

## How to Configure & Use
1. Configure **Jython 2.7** and install **InQL** from the **BApp Store**.
2. Open the **InQL Scanner** tab, enter the target GraphQL endpoint URL (or right-click a GraphQL request in Proxy and send it to **InQL**).
3. If the endpoint requires authentication, configure your `Authorization` or `Cookie` header inside InQL's request settings.
4. Click **Load** to fetch the schema, then browse **Queries** and **Mutations** in the left panel.
5. Right-click any generated query/mutation and select **Send to Repeater** (or test with **Autorize**).

## Real-World Bug Bounty / Pentest Scenario
While testing a GraphQL-backed app, the frontend only uses 12 queries. Loading `/graphql` into InQL reveals an undocumented mutation `updateOrganizationBilling(orgId: ID!, plan: String!)` in the introspection schema. Sending the InQL-generated template to Repeater with a standard user's token allows upgrading any organization's subscription plan without authorization.
