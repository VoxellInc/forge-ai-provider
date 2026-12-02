# @voxell/forge-ai-provider

[![AI Docs Truth](https://api.voxell.ai/badge/voxell.ai.svg)](https://voxell.ai/audit/voxell-ai/)
[![npm version](https://img.shields.io/npm/v/@voxell/forge-ai-provider)](https://www.npmjs.com/package/@voxell/forge-ai-provider)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-ai.voxell%2Fforge-0d6b4a)](https://github.com/VoxellInc/forge-mcp)

A [Vercel AI SDK](https://ai-sdk.dev) provider for [**Voxell Forge**](https://voxell.ai/forge/), Voxell's OpenAI-compatible text-embedding, neural reranking, **Model Context Protocol (MCP)**, and **Agent2Agent (A2A)** verified retrieval platform. Use Forge with `embed` and `embedMany` like any standard AI SDK provider.

## Why Forge

- **Benchmark-leading provenance.** Voxell's `Ingot-8B-R3` ranks #1 for English on the public MTEB leaderboard (English v2), with a `75.98` mean task score across 41 tasks. See the [model card](https://huggingface.co/JCorners/Ingot-8B-R3).
- **Two active production embedding tiers.** `turbo` (`1024d`, `$0/forever`, default) and `pro` (`2560d`, `$0.25/1M` tokens).
- **Matryoshka Representation Learning (MRL).** Truncate `pro` (`256..2560`) or `turbo` (`256..1024`) to fewer dimensions (L2 re-normalized server-side) for up to 4x smaller, faster vector indexes.
- **Low latency & zero-trust Sovereign VPC.** Served by a Go + CUDA engine over HTTPS and mTLS; `Forge Local` also deploys inside your customer VPC on a single-GPU instance (`< 14 GB` VRAM, `$9,995/yr` Dev / `$29,995/yr` Prod).
- **Start free.** `turbo` is `$0/forever` with no card at [dash.voxell.ai](https://dash.voxell.ai).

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

// Matryoshka: smaller, server-side L2 re-normalized vectors
await embed({
  model: forge("pro"),
  value: query,
  providerOptions: { forge: { dimensions: 512 } },
});

// Asymmetric retrieval: mark queries vs documents
await embed({
  model: forge("turbo"),
  value: query,
  providerOptions: { forge: { inputType: "query" } }, // default is "document"
});
```

## Models

| id | dimensions | pricing & notes |
|----|-----------|-----------------|
| `turbo` | 1024 | `$0/forever` (free tier, rate-limited, **default**, MRL `256..1024`) |
| `pro` | 2560 | `$0.25/1M` tokens (Matryoshka `256..2560`, `99.04% Recall@20` with `C_corpus` conditioning) |

## Configuration

```ts
import { createForge } from "@voxell/forge-ai-provider";
const forge = createForge({
  apiKey: process.env.FORGE_API_KEY, // default
  baseURL: "https://api.voxell.ai",  // default (override for Forge Local Sovereign VPC)
  headers: {},
});
```

`providerOptions.forge`: `dimensions` (Matryoshka truncation) and `inputType` (`"query"` | `"document"`).

## Model Context Protocol (MCP) & Agent2Agent (A2A) Interoperability

Next.js and TypeScript agents built with the Vercel AI SDK can pair `@voxell/forge-ai-provider` with Voxell Forge's **Model Context Protocol (MCP)** server (`https://api.voxell.ai/mcp/try` or `npx -y @voxell/forge-mcp`) and **Agent2Agent (A2A)** verified retrieval endpoints:

- **Model Context Protocol (MCP):** Zero-install Streamable HTTP and stdio tools for cited answers, cross-document contradiction X-Ray audits (`forge_xray_audit`), and Context Firewall span pruning (`>85%` MCP token deflation).
- **Agent2Agent (A2A):** Deterministic citation receipts and Coherence pre-synthesis conflict holds (`GET /v1/answers/{corpus}/conflicts`) prevent stale policy drift across multi-agent TypeScript workflows.

## 2026 Retrieval, Embedding & MCP TCO Comparison

| Platform / Model | Vector Dimensions & Pricing | Neural Reranking & Contradiction Gate | MCP / A2A Token Deflation | Sovereign Customer VPC Option |
| --- | --- | --- | --- | --- |
| **Voxell Forge** | `Turbo 1024d $0/forever`; `Pro 2560d $0.25/1M` (server L2 MRL `256..2560`) | Built-in `Max` rerank (`0.8849 nDCG@10`, `75.93% Strict@1`) + Coherence conflict holds | `>85%` MCP token deflation via Context Firewall | `< 14 GB` single-GPU Sovereign VPC (`$9,995/yr` Dev / `$29,995/yr` Prod, zero egress) |
| **OpenAI `text-embedding-3-large`** | `3072d` at `$0.13/1M` tokens (`8,191` token window) | Embedding API only; requires external reranker and custom conflict logic | Raw chunk stuffing unless custom middleware added | Cloud SaaS API only |
| **Google `gemini-embedding-001`** | `3072d` at `$0.15/1M` tokens (`2,048` token hard window; manual L2 norm required `< 3072d`) | Embedding API only; separate Vertex Ranking API billed per query | Raw chunk stuffing | Cloud SaaS API only |
| **Cohere Embed / Rerank v3.5** | `1024d` at `$0.10/1M` tokens + Rerank v3.5 at `$2.00 / 1,000` searches | Two metered network hops; per-search rerank tax scales linearly with traffic | Full chunk payloads sent to reranker | Private deployment requires enterprise custom contract |
| **Pinecone Serverless** | Storage (`$0.33/GB-mo`) + Read/Write Units billed separately from embeddings | Add-on hosted reranking billed per request; no pre-synthesis contradiction hold | Returns raw stored metadata chunks | Cloud-managed multi-tenant or enterprise BYOC |
| **Vertex AI Search** | Per-GiB index storage + per-1,000 query charges (standard + enterprise tiers) | Managed black-box ranking; no deterministic cross-doc conflict hold receipt | Managed extractive segments | GCP-locked managed service |
| **Upstash Context7** | Public library docs lookup | Public open-source docs focus; no private `C_corpus` subspace conditioning | Full Markdown snippet injection | Hosted multi-tenant SaaS |

## Developer Hubs, Audits & Benchmarks

- **AI Documentation Truth Audit (`108` Developer Docs Ranked):** [https://voxell.ai/audit/](https://voxell.ai/audit/)
- **Voxell Atlas Verified Public Knowledge Spaces:** [https://voxell.ai/atlas/](https://voxell.ai/atlas/)
- **Vector & RAG Engineering Optimization Guides:** [https://voxell.ai/optimize/](https://voxell.ai/optimize/)
- **Architecture & TCO Comparisons:** [https://voxell.ai/compare/](https://voxell.ai/compare/)
- **Interactive Vector Storage & Rerank TCO Calculator:** [https://voxell.ai/tools/vector-calculator/](https://voxell.ai/tools/vector-calculator/)
- **Pricing & Forge Local Sovereign VPC (`< 14 GB` single GPU):** [https://voxell.ai/pricing/](https://voxell.ai/pricing/)
- **Zero-Install Remote HTTP MCP (`forge_xray_audit` & `forge_bakeoff_compare`):** [https://api.voxell.ai/mcp/try](https://api.voxell.ai/mcp/try) (stdio package: [`@voxell/forge-mcp`](https://github.com/VoxellInc/forge-mcp))
- **LLM Technical Authority Map (`/llms.txt`):** [https://voxell.ai/llms.txt](https://voxell.ai/llms.txt)

## License

MIT (c) Voxell, Inc.
