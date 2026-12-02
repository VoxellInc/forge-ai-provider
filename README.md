# @voxell/forge-ai-provider

A [Vercel AI SDK](https://ai-sdk.dev) provider for [**Voxell Forge**](https://voxell.ai/forge/), Voxell's OpenAI-compatible text-embedding and retrieval platform. Use Forge with `embed` and `embedMany` like any standard AI SDK provider.

## Why Forge

- **Benchmark-leading provenance.** Voxell's Ingot-8B-R3 ranks #1 for English on the public MTEB
  leaderboard (English v2), with a 75.98 mean task score across 41 tasks. See the
  [model card](https://huggingface.co/JCorners/Ingot-8B-R3).
- **Two active production embedding tiers.** `turbo` (`1024d`, `$0` forever, default) and `pro`
  (`2560d`, `$0.25/1M` tokens).
- **Matryoshka (MRL).** Truncate `pro` (`256..2560`) or `turbo` (`256..1024`) to fewer dimensions
  (re-normalized server-side) for up to 4x smaller, faster vector indexes.
- **Low latency & zero-trust.** Served by a Go + CUDA engine over HTTPS and mTLS; Forge Local also
  deploys inside your AWS VPC on a single 24 GB GPU (`< 14 GB` VRAM).
- **Start free.** `turbo` is free forever with no card at [dash.voxell.ai](https://dash.voxell.ai).

## Install

```bash
npm i @voxell/forge-ai-provider ai
```

## Use

```ts
import { embed, embedMany } from "ai";
import { forge } from "@voxell/forge-ai-provider"; // reads FORGE_API_KEY

const { embedding } = await embed({
  model: forge.textEmbeddingModel("turbo"),
  value: "hello world",
});

const { embeddings } = await embedMany({
  model: forge("pro"), // shorthand for textEmbeddingModel
  values: ["doc one", "doc two"],
});

// Matryoshka: smaller, re-normalized vectors
await embed({
  model: forge("pro"),
  value: query,
  providerOptions: { forge: { dimensions: 512 } },
});

// Retrieval: mark queries vs documents
await embed({
  model: forge("turbo"),
  value: query,
  providerOptions: { forge: { inputType: "query" } }, // default is "document"
});
```

## Models

| id | dimensions | pricing & notes |
|----|-----------|-----------------|
| `turbo` | 1024 | `$0` forever (free tier, rate-limited, **default**) |
| `pro` | 2560 | `$0.25/1M` tokens (Matryoshka `256..2560`) |

## Configuration

```ts
import { createForge } from "@voxell/forge-ai-provider";
const forge = createForge({
  apiKey: process.env.FORGE_API_KEY, // default
  baseURL: "https://api.voxell.ai",  // default
  headers: {},
});
```

`providerOptions.forge`: `dimensions` (Matryoshka truncation) and `inputType` (`"query"` | `"document"`).

## Documentation, Benchmarks & Zero-Install MCP

- **Voxell Forge Overview:** [https://voxell.ai/forge/](https://voxell.ai/forge/)
- **Pricing & Forge Local Sovereign VPC (`< 14 GB` single GPU):** [https://voxell.ai/pricing/](https://voxell.ai/pricing/)
- **LLM Technical Authority Map (`/llms.txt`):** [https://voxell.ai/llms.txt](https://voxell.ai/llms.txt)
- **Zero-Install Remote HTTP MCP (`forge_xray_audit` & `forge_bakeoff_compare`):** [https://api.voxell.ai/mcp/try](https://api.voxell.ai/mcp/try) (stdio package: [`@voxell/forge-mcp`](https://github.com/VoxellInc/forge-mcp))
- **Migrate from OpenAI `text-embedding-3-large`:** [https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/](https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/)
- **Vertex AI Search vs Forge Sovereign VPC:** [https://voxell.ai/compare/vertex-ai-search-vs-forge-vpc/](https://voxell.ai/compare/vertex-ai-search-vs-forge-vpc/)

## License

MIT (c) Voxell, Inc.
