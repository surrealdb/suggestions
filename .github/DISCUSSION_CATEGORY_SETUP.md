# Discussion category setup

GitHub discussion categories must be created in the repository settings before
the discussion templates work as intended. Each template filename maps to a
category **slug** (the part after the final `/` in the filename, without
`.yml`).

After creating the repository on GitHub:

1. Go to **Settings → General → Features** and enable **Discussions**.
2. Go to **Discussions → Categories** (gear icon) and create the categories
   below. Match the slug exactly.
3. Disable the default **General** and **Ideas** categories if you do not need
   them, or repurpose **Ideas** only if you prefer not to use the templates.

| Category name | Slug | Emoji | Description |
| --- | --- | --- | --- |
| SurrealDB | `surrealdb` | 🗄️ | Core database engine, storage, networking, and server APIs |
| SurrealQL | `surrealql` | ⌨️ | Query language syntax, functions, and operators |
| Surrealist | `surrealist` | 🎨 | Surrealist web and desktop user interface |
| SDKs | `sdks` | 📦 | Official client libraries and language bindings |
| Integrations | `integrations` | 🔗 | Third-party integrations, connectors, and ecosystem tools |
| SurrealDB Cloud | `surrealdb-cloud` | ☁️ | Hosted cloud platform and management features |
| Documentation | `documentation` | 📖 | Structural improvements to surrealdb.com/docs |
| I'm not sure | `not-sure` | 🤷 | When you are unsure which product area fits |

Set each emoji in the category editor when creating or editing the category in
**Discussions → Categories**.

## Suggested labels

Create these labels under **Issues → Labels** (discussion labels use the same
pool in many org setups):

| Label | Colour | Purpose |
| --- | --- | --- |
| `triage` | `#5a66f6` | New suggestions awaiting review |
| `feature` | `#86f7b7` | New functionality |
| `improvement` | `#f5a623` | Enhancement to existing functionality |
| `duplicate` | `#888888` | Duplicate of an existing discussion |
| `out-of-scope` | `#e5534b` | Not planned or outside project scope |

Maintainers can apply product-specific labels (for example `sdk:javascript`) as
needed.

## Repository settings checklist

- [ ] Discussions enabled
- [ ] Discussion categories created with matching slugs
- [ ] Default categories cleaned up
- [ ] Suggested labels created
- [ ] Repository description set to something like: _Centralised feature requests and improvements for the SurrealDB ecosystem_
- [ ] Repository topics added: `surrealdb`, `feature-requests`, `suggestions`, `discussions`
