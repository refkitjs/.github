# refkit

**Reference retrieval for creative work — every result arrives license-tagged.**

Search images, video, audio, and text as creative references across 18+ sources (The Met, Rijksmuseum, Openverse, Unsplash, Flickr, Internet Archive, Freesound, …) through one neutral API. Every result carries `source + license + attribution + canonicalUrl`, normalized per-result — so you can gate usage (`commercial-product`? `ai-generation-input`?) before an asset ever enters your pipeline.

```ts
import { createRefkit } from '@refkit/core'
import { openverse } from '@refkit/provider-openverse'
import { met } from '@refkit/provider-met'

const refkit = createRefkit({ providers: [openverse(), met()] })

// Fan out, RRF-merge, dedup — only return commercially-usable results:
const refs = await refkit.search({
  query: 'cyberpunk alley at night',
  modalities: ['image'],
  gateFor: 'commercial-product',
})
```

## Why refkit

Multi-source search is a commodity. The hard part is **rights**: license normalization across wildly inconsistent source metadata, a strict-deny use-gate (`allowed` / `allowed-with-attribution` / `denied` / `needs-review`), and ready-to-paste attribution strings. refkit does that per-result, for visual *and* text references, in an embeddable BYOK SDK that agents can call directly (MCP server included).

## Packages

| | |
|---|---|
| [`@refkit/core`](https://github.com/refkitjs/refkit/tree/main/packages/core) | The brain: contracts, license normalization, use-gate, RRF merge/dedup. Zero-network, only `zod`. |
| [`@refkit/mcp`](https://github.com/refkitjs/refkit/tree/main/packages/mcp) | MCP server — plug refkit into Claude and other agents. |
| `@refkit/provider-*` | Thin per-source satellites: [openverse](https://github.com/refkitjs/refkit/tree/main/packages/provider-openverse), [met](https://github.com/refkitjs/refkit/tree/main/packages/provider-met), [rijksmuseum](https://github.com/refkitjs/refkit/tree/main/packages/provider-rijksmuseum), [artic](https://github.com/refkitjs/refkit/tree/main/packages/provider-artic), [smithsonian](https://github.com/refkitjs/refkit/tree/main/packages/provider-smithsonian), [europeana](https://github.com/refkitjs/refkit/tree/main/packages/provider-europeana), [wikimedia-commons](https://github.com/refkitjs/refkit/tree/main/packages/provider-wikimedia-commons), [unsplash](https://github.com/refkitjs/refkit/tree/main/packages/provider-unsplash), [pexels](https://github.com/refkitjs/refkit/tree/main/packages/provider-pexels), [pixabay](https://github.com/refkitjs/refkit/tree/main/packages/provider-pixabay), [flickr](https://github.com/refkitjs/refkit/tree/main/packages/provider-flickr), [internet-archive](https://github.com/refkitjs/refkit/tree/main/packages/provider-internet-archive), [freesound](https://github.com/refkitjs/refkit/tree/main/packages/provider-freesound), [jamendo](https://github.com/refkitjs/refkit/tree/main/packages/provider-jamendo), [polyhaven](https://github.com/refkitjs/refkit/tree/main/packages/provider-polyhaven), [gutendex](https://github.com/refkitjs/refkit/tree/main/packages/provider-gutendex), [poetrydb](https://github.com/refkitjs/refkit/tree/main/packages/provider-poetrydb), [brave](https://github.com/refkitjs/refkit/tree/main/packages/provider-brave) |

Keyless providers work out of the box; API-key providers are BYOK.

## Get started

```bash
pnpm add @refkit/core @refkit/provider-openverse @refkit/provider-met
```

📖 Full docs & examples: [refkitjs/refkit](https://github.com/refkitjs/refkit) · 📦 npm: [`@refkit/*`](https://www.npmjs.com/search?q=%40refkit)

Apache-2.0. Contributions welcome — especially new providers: the [provider testkit](https://github.com/refkitjs/refkit/tree/main/packages/provider-testkit) makes a new source a small, well-tested package.
