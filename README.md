# @voxell/forge-ai-provider

[![AI Docs Truth](https://api.voxell.ai/badge/voxell.ai.svg)](https://voxell.ai/audit/voxell.ai/)
[![npm version](https://img.shields.io/npm/v/@voxell/forge-ai-provider)](https://www.npmjs.com/package/@voxell/forge-ai-provider)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-ai.voxell%2Fforge-0d6b4a)](https://voxell.ai/mcp/#mcp-live-demo)
[![OpenVEX Verified](https://app.vciy.com/badge/openvex.svg)](https://vciy.com/verify)
[![Live CISA KEV](https://app.vciy.com/badge/kev.svg)](https://vciy.com/kev)

A [Vercel AI SDK](https://ai-sdk.dev) provider for [**Voxell Forge**](https://voxell.ai/forge/) ([Documentation](https://voxell.ai/docs/) | [Live MCP Demo](https://voxell.ai/mcp/#mcp-live-demo) | [Retrieval Receipts](https://voxell.ai/retrieval/) | [Public Docs Auditor](https://voxell.ai/audit/)), Voxell's OpenAI-compatible text-embedding, neural reranking, **Model Context Protocol (MCP)**, and **Agent2Agent (A2A)** verified retrieval platform. Use Forge with `embed` and `embedMany` like any standard AI SDK provider.

## Why Forge

- **Model provenance.** Ingot-8B-R3, whose weights serve Forge's Ultra tier, scored `75.98` Mean (Task) across the 41 MTEB English v2 tasks. When MTEB published its results in June 2026, that was, to our knowledge, the #1 score among English embedding models developed in the US ([model card](https://huggingface.co/JCorners/Ingot-8B-R3)). The Ultra API reads up to 2,048 tokens per input, so API results can differ from the benchmark run.
- **Two active production embedding tiers.** `turbo` (`1024d`, `$0/forever`, default) and `pro` (`2560d`, `$0.25/1M` tokens).
- **Matryoshka Representation Learning (MRL).** Truncate `pro` (`256..2560`) or `turbo` (`256..1024`) to fewer dimensions (L2 re-normalized server-side) for up to 4x smaller, faster vector indexes, avoiding [`pgvector` `< 2000d` HNSW limits](https://voxell.ai/errors/pgvector-column-cannot-have-more-than-2000-dimensions/) and [unnormalized prefix drift](https://voxell.ai/errors/gemini-embedding-001-mrl-unnormalized-cosine-drift/).
- **Low latency & zero-trust Sovereign VPC.** Served by a Go + CUDA engine over HTTPS and mTLS; `Forge Local` also deploys inside your customer VPC on a single-GPU instance (`< 14 GB` VRAM, `$9,995/yr` Dev / `$29,995/yr` Prod).
- **Start free or self-provision via ZeroClick.** `turbo` is `$0/forever` with no card at [dash.voxell.ai](https://dash.voxell.ai), or autonomous agents can self-provision keys via [agents.voxell.ai](https://agents.voxell.ai/llms.txt).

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

## Keyless HTTP MCP & ZeroClick Agentic Storefront

Next.js and TypeScript agents built with the Vercel AI SDK can pair `@voxell/forge-ai-provider` with Voxell Forge's zero-install Streamable HTTP MCP server (`https://api.voxell.ai/mcp`, interactive playground at [https://voxell.ai/mcp/#mcp-live-demo](https://voxell.ai/mcp/#mcp-live-demo)) and autonomous **ZeroClick** storefront:

```bash
# OpenAI Codex CLI & Claude Code (keyless Atlas docs resolver, X-Ray & bake-offs)
codex mcp add voxell-forge --url https://api.voxell.ai/mcp
claude mcp add --transport http voxell-forge https://api.voxell.ai/mcp
```

- **Plans & Agentic Commerce (`ZeroClick`):** Start at `$0` Free, add a `$10` PAYG Wallet (`2,000` cited answers), or upgrade to `$24/mo` Builder / `$129/mo` Team ([https://voxell.ai/pricing/](https://voxell.ai/pricing/)). Autonomous agents self-provision keys via [https://agents.voxell.ai/llms.txt](https://agents.voxell.ai/llms.txt) and [https://agents.voxell.ai/manifest.json](https://agents.voxell.ai/manifest.json) (`ZC-Agent-Authorization: Bearer <fk_key>` on `402` payment challenges).
- **Pre-Synthesis Contradiction Holds:** Coherence checks (`GET /v1/answers/{corpus}/conflicts`) prevent stale policy drift across multi-agent TypeScript workflows, paired with `>85%` MCP token deflation via [Context Firewall](https://voxell.ai/compare/mcp-token-firewall/).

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

## Developer Hubs, Recipes & Companion Security MCP

- **Documentation, Live MCP Demo & Retrieval Receipts:** [https://voxell.ai/docs/](https://voxell.ai/docs/) | [https://voxell.ai/mcp/#mcp-live-demo](https://voxell.ai/mcp/#mcp-live-demo) | [https://voxell.ai/retrieval/](https://voxell.ai/retrieval/)
- **Voxell Forge Recipes & Atlas Next.js / TypeScript Spaces:** [https://voxell.ai/forge/recipes/](https://voxell.ai/forge/recipes/) | [https://voxell.ai/atlas/nextjs-docs/](https://voxell.ai/atlas/nextjs-docs/) | [https://voxell.ai/atlas/](https://voxell.ai/atlas/)
- **AI Documentation Truth Audit (`108` Developer Docs Ranked):** [https://voxell.ai/audit/](https://voxell.ai/audit/)
- **Vector Optimization & Error Diagnostics:** [https://voxell.ai/optimize/](https://voxell.ai/optimize/) | [https://voxell.ai/errors/](https://voxell.ai/errors/)
- **Architecture Comparisons & Calculators:** [https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/](https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/) | [https://voxell.ai/tools/vector-calculator/](https://voxell.ai/tools/vector-calculator/)
- **Companion Vulnerability & VEX Intelligence:** Secure your `package-lock.json` and container scans with [Vesper Sovereign AI](https://vciy.com/vesper), [Vulnerability Decision Records](https://vciy.com/vdr), and [agents.vciy.com](https://agents.vciy.com/manifest.json) (`codex mcp add vciy --url https://app.vciy.com/api/v1/mcp`).
- **Frontier Empirical Leaderboards & Receipt Verifier:** [Voxell Contradiction & MCP Leaderboard](https://voxell.ai/leaderboard/) | [VCIY CVE, KEV & OpenVEX Safety Leaderboard](https://vciy.com/leaderboard) | [Client-Side OpenVEX & SHA-256 Verifier](https://vciy.com/verify)

## Terms and Warranty

Using the Voxell Forge API through this package is governed by the [Voxell Terms of Service](https://voxell.ai/terms/) and [Privacy Policy](https://voxell.ai/privacy/). This package, Forge and their output are provided as is, without warranty of any kind: embeddings and retrieval results can be wrong or incomplete, so check them before you rely on them.

## Citation & License

Cite via [`CITATION.cff`](CITATION.cff). MIT License. Copyright (c) 2026 Voxell, Inc.
