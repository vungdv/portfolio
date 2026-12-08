# Vung Do Van: Portfolio
I'm a result-oriented engineer, who cares about end-user's problems firstly before any technical solution.

| Project | Year | Status | Most relevant to this role |
| --- | --- | --- | --- |
| 1. Coco: kitchen pre-orders | 2026 | Live demo, public repo | Supabase RLS, edge functions, LLM feature, TypeScript, Python |
| 2. Polaris Assistant | 2026 | Personal project, runs locally, public repo | MCP, AI agent with human confirmation, observability |
| 3. Litmos LMS | 2025 – now | In production | AI adoption, identity migration |
| 4. Career and Education Pathways | 2020 | Delivered | Architecture leadership, data migration |

## 1. Coco: pre-orders from chat to the kitchen

**What it is.** My friend runs a small kitchen. He loves going to a traditional market (there might be nothing similar in Australia) to choose random, fresh, original ingredients directly from fishers, and famers. Then he turns those ingredients into 50-80 portions of traditional Vietnamese lunch. People can preorder lunch by sending him a message, but he's a low-tech person and has trouble managing the pre-orders, and everyday some people arrive late to find no lunch left.

**My part.** I'm a solo engineer for this none-profit project.

**Stack.** Vue 3, TypeScript, Vite; Supabase (Postgres, Auth, RLS, Realtime, Edge Functions on Deno); Python 3.12; Ollama with Qwen 2.5 7B; Zalo Web browser automation; GitHub Actions and Pages.

**Evidence.** [Repository](https://github.com/vungdv/coco) · [Live demo](https://vungdv.github.io/coco/)

**Access control.** Row-level security lets only users with the staff role (from the JWT app metadata) read orders. 

**One hard problem.** 
There is a couple of problems I need to solve for free infrastructure and a simple architecture with a free LLM engine.
- I started with my normal design - a cloud native with docker, k8s, ... just to realize there is no **free infrastructure** for such a complex system. 
Then I think about a static host for front-end such as github page, and it can do a query-like against a backend that support standard authentication and I found supabase. 
- A big enough LLM model can be very powerful, however I want this project can be run free forever. I found Qwen model can run locally, however for a complex prompting & tool calls might lead to slow response time, and inaccurate results. So I design a set of operator like set, add, cancel,... by that the LLM model can extract it without memory and response time just in a few seconds see the report https://github.com/vungdv/coco/blob/main/apps/zalo-order-assistant/reports/extractor-accuracy-v2.md

