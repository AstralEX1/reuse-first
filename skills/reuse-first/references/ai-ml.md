# AI / ML: models, demos, papers, leaderboards, AI apps

Checked 2026-11-19. `{q}` is the URL-encoded query. Everything below works without a key unless noted.

## Contents
1. Models, datasets, demos
2. Papers with code
3. Picking a model (leaderboards, prices)
4. Ready-made AI apps, agents, LLM building blocks
5. Dead or moved

## 1. Models, datasets, demos

| Source | How to search | Signals |
|---|---|---|
| HF Spaces (runnable demos, some usable as MCP tools) | `https://huggingface.co/api/spaces/semantic-search?q={q}` takes natural language, so it is the best first call. Others: `/api/spaces?search={q}&sort=likes`, add `&filter=mcp-server` | likes, runtime stage RUNNING, lastModified |
| HF Models | `https://huggingface.co/api/models?search={q}&pipeline_tag={task}&sort=downloads&limit=20`. `search` only matches a substring of the repo id, so use a short name (`whisper`, `rmbg`) plus a task such as `automatic-speech-recognition`, `image-segmentation`, `text-to-speech`, `feature-extraction` or `image-to-image`. For the license add `&expand[]=cardData`. CLI: `hf models ls --search {q} --pipeline-tag {task} --sort downloads` | downloads, likes, `license:` tag, gated |
| HF Datasets, Collections | `/api/datasets?search={q}&sort=downloads`; `/api/collections?q={q}` | downloads, upvotes |
| HF Inference Providers | `https://router.huggingface.co/v1/models` (models callable through a hosted API) | provider, price |
| ModelScope (strong for Qwen, FunASR) | `https://modelscope.cn/openapi/v1/models?search={q}&sort=downloads&page_size=20`; the same pattern works for `/datasets`, `/studios`, `/skills`, `/agents` | downloads, license |
| Kaggle (models, datasets) | `https://www.kaggle.com/api/v1/models/list?search={q}`, `/api/v1/datasets/list?search={q}`. Notebooks need a token | votes, usability rating, license |
| fal.ai (hosted image, video and audio models) | `https://api.fal.ai/v1/models?q={q}&limit=20` | category, status, price on the model page |
| Replicate (hosted models) | Web: `https://replicate.com/search?query={q}`. The API `GET https://api.replicate.com/v1/search?query={q}` needs a token | run_count, official badge |
| Ollama (local LLMs) | `https://ollama.com/search?q={q}` (HTML; parse `/library/{name}` links) | pulls, sizes, tags (tools, vision, embedding) |
| Civitai (Stable Diffusion / Flux checkpoints, LoRAs) | `https://civitai.com/api/v1/models?query={q}&types=LORA&sort=Most%20Downloaded&limit=20` | downloadCount, allowCommercialUse, nsfw |
| Roboflow Universe (computer vision) | `https://api.roboflow.com/universe/search?q={q}&api_key=KEY` (free key; the web page blocks bots) | images, mAP, license |
| ONNX | HF `/api/models?author=onnx-community&search={q}`; `github.com/onnx/models` | downloads |

## 2. Papers with code

| Source | How to search |
|---|---|
| HF Papers | `https://huggingface.co/api/papers/search?q={q}` returns `githubRepo` and `githubStars`. Also `/api/daily_papers?limit=50` and the web page `huggingface.co/papers/trending` |
| HF benchmark leaderboards | `/api/datasets?filter=benchmark:official`, then `/api/datasets/{id}/leaderboard`. Check the `verified` flag; many scores are self-reported |
| arXiv | `https://export.arxiv.org/api/query?search_query=all:{q}&sortBy=submittedDate&max_results=20` (Atom XML; wait about 3 s between calls) |
| OpenAlex | `https://api.openalex.org/works?search={q}&per-page=20` |
| Semantic Scholar | `https://api.semanticscholar.org/graph/v1/paper/search?query={q}&fields=title,year,citationCount,externalIds`. Without a key it returns 429; send a free key as `x-api-key` |

## 3. Picking a model

| Need | Where to look |
|---|---|
| General LLM ranking | Arena (formerly LMArena). Data: `https://datasets-server.huggingface.co/rows?dataset=lmarena-ai/leaderboard-dataset&config=text&split=latest&offset=0&length=100`. Other configs: `webdev`, `vision`, `agent`, `search`, `text_to_image`, `text_to_video` |
| Price, context, tool support | `https://openrouter.ai/api/v1/models`, `https://models.dev/api.json` |
| Embeddings | MTEB: Space `mteb/leaderboard`, data in the `mteb/results` dataset |
| Speech recognition / TTS | Open ASR (`hf-audio/open_asr_leaderboard`, WER and speed), TTS Arena V2 (`TTS-AGI/TTS-Arena-V2`) |
| Any other leaderboard | `https://huggingface.co/api/spaces?filter=leaderboard&search={q}&sort=likes` |
| Independent benchmarks | Artificial Analysis: `artificialanalysis.ai/leaderboards/models`. Its API needs a free key and requires attribution |

## 4. Ready-made AI apps, agents, LLM building blocks

| Source | How to search |
|---|---|
| awesome-llm-apps (145k★) | grep `https://raw.githubusercontent.com/Shubhamsaboo/awesome-llm-apps/main/README.md` |
| e2b-dev/awesome-ai-agents | raw README |
| GitHub topics | `https://api.github.com/search/repositories?q={q}+topic:ai-agents+stars:>500&sort=stars`; other topics: `rag`, `llm`, `mcp` |
| LangSmith Prompt Hub (formerly LangChain Hub) | `https://api.smith.langchain.com/api/v1/repos/?query={q}&is_public=true&sort_field=num_likes&limit=20`. Many entries date from 2023–24 |
| Dify Marketplace | POST `https://marketplace.dify.ai/api/v1/plugins/search/advanced` with body `{"query":"{q}","page":1,"page_size":20,"sort_by":"install_count","sort_order":"DESC"}` (undocumented) |
| Langflow | 36 starter flows as JSON in `langflow-ai/langflow`, path `src/backend/base/langflow/initial_setup/starter_projects` |
| LlamaIndex integrations | `run-llama/llama_index/llama-index-integrations/{readers,tools,llms,vector_stores}` |
| CrewAI | `crewAIInc/crewAI-quickstarts`; scaffold with `crewai create crew <name>` |
| Cookbooks | `anthropics/claude-cookbooks`, `openai/openai-cookbook` |

## 5. Dead or moved (don't recommend)

| Source | Status |
|---|---|
| Papers with Code | shut down July 2025; redirects to HF trending papers |
| Open LLM Leaderboard | retired March 2025; archive only |
| LMArena | now Arena at arena.ai; bot-blocked, so use the HF dataset |
| TF Hub | redirects to Kaggle Models |
| Flowise | archived 2026-08, end of life |
| crewAI-examples | archived |
| llamahub.ai | moved into the llama_index repo |
| anthropic-cookbook | renamed claude-cookbooks |
| Artificial Analysis `/api/v2/data/*` | returns 410 |
| ModelScope `/api/v1` | returns 404; use `/openapi/v1` |
