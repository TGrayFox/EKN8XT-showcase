# System architecture

The browser presents the portfolio while Next.js routes handle server-side requests. Content services distinguish drafts from published material. Administrative operations need server-side authorization; hiding an editing control in the interface is not an access boundary.

```mermaid
flowchart LR
  UI["Browser / React"] --> API["Next.js routes"]
  API --> CMS["Content and publishing services"]
  CMS --> DATA["Draft and published content"]
  OWNER["Authorized editor"] --> API
```

Solid arrows show conceptual application relationships. Dashed arrows identify optional or not independently accepted integrations. Arrows are not network-security guarantees.

## Boundaries

The local review is separate from the deployed website. Publishing access, production configuration and the final hosting path require their own acceptance. Existing lint warnings remain. The screenshot is a local preview, not evidence that the production site has received every local correction.

The documentation package is not a production security approval. Hosting and publishing configuration remain separate review items.

The full application source and configuration remain private. This documentation contains no endpoints, credentials or deployment bindings.
