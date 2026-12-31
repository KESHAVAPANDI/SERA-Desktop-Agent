# miss-lucy application packet: SERA write-up

Prepared 31 December 2026. Status: draft only, not published and not submitted.

Proof links to use after publishing this write-up:
- Write-up: PUBLISHED_URL_TO_ADD
- Public repo: https://github.com/KESHAVAPANDI/SERA-Desktop-Agent
- GitHub: https://github.com/KESHAVAPANDI
- Portfolio: https://keshavapandi-portfolio-site.netlify.app
- LinkedIn: https://www.linkedin.com/in/keshava-pandi-a-s-a30108377

## Publish-ready write-up

# Building SERA: a voice-first Windows desktop AI agent

I built SERA, short for Semantic Execution and Runtime Assistant, to explore a practical question: can an AI agent listen, understand what is on a Windows desktop, take a small number of bounded actions, and verify the result instead of blindly clicking around?

SERA is my public, early-stage desktop agent project. The code is here: https://github.com/KESHAVAPANDI/SERA-Desktop-Agent

It is not a finished consumer product. The current public build covers the core runtime, voice pipeline, screen perception, native Windows automation, role-based model routing, and the foundation of a command centre interface. The next planned phase is the interactive workflow UI and richer memory features.

## What SERA does

SERA is designed around a voice-first loop. I can activate it with a wake word or a global hotkey, speak a command, and let the runtime move through listening, thinking, executing, and speaking states.

The public README documents these implemented areas:

- Speech recognition with NVIDIA Canary-Qwen 2.5B as the primary path and local Faster-Whisper GPU FP16 as failover.
- Streaming text to speech through Fish Audio S2.1, with interruption when the user starts speaking.
- Screen perception using vision models, plus OCR and embeddings for document and memory workflows.
- Native Windows UI Automation through `uiautomation` and `pywin32`, so actions target real controls and properties instead of guessed screen coordinates.
- A bounded multi-step agent engine with a security manager, a five-step limit, and a ten-second action-chain timeout.
- A local asynchronous WebSocket and HTTP gateway for the command centre interface.

The important design choice is the closed loop: observe, act, verify. Before an action, SERA reads the current desktop state. After the action, it checks whether the expected state actually changed. That sounds simple, but it is the difference between a demo that clicks confidently and an agent that can notice failure.

## Architecture

I split SERA into four layers so each part can fail or be replaced without taking down the whole system.

1. Speech and voice pipeline: wake word and hotkey activation, speech to text, streaming text to speech, and interruption handling.
2. Core engine and orchestration: runtime state machine, event bus, planner, model router, provider health registry, and the bounded agent engine.
3. Desktop perception and tools: Windows UI Automation, screen capture, vision and OCR providers, application launching, volume, brightness, and navigation tools.
4. Command centre UI: a decoupled local gateway and interface shell with workflow, live, agents, memory, providers, history, and debug views.

The repository keeps these concerns separate under `app/core`, `app/speech`, `app/models`, `app/tools`, `app/memory`, and `app/ui`. That structure made testing easier because I could validate routing, tools, configuration, intent handling, and voice components independently.

## Model routing instead of one model for everything

One lesson from building SERA is that a desktop agent does not need the same model for every job. Reasoning, fast replies, tool calling, vision, OCR, and embeddings have different latency, cost, and reliability needs.

So SERA uses role-based routing. The public configuration routes reasoning through Groq GPT-OSS 120B, then Mistral models, then OpenRouter. Fast text uses smaller Mistral and Gemini models. Desktop tool calling prefers Mistral Codestral, with Groq and OpenRouter fallbacks. Vision uses Groq Qwen and Gemini paths. OCR and embeddings use Mistral OCR and Mistral Embed.

The router also tracks model health. If one model hits a rate limit, only that model and role go into cooldown. Other roles on the same provider can keep working. This mattered because a single provider failure should not make the whole assistant deaf, blind, and unable to act at the same time.

## SDKs, APIs, and frameworks I actually used

I want to be precise here. SERA is a Python project built around provider APIs and desktop automation libraries. The public repo evidences work with:

- Groq API models for reasoning, tool calling, and vision routing.
- Mistral API models for reasoning, fast text, Codestral tool calling, OCR, and embeddings.
- Google Gemini API models for fast text and vision fallback.
- OpenRouter as a fallback routing provider.
- NVIDIA Canary-Qwen 2.5B for speech recognition.
- Faster-Whisper for local GPU speech recognition failover.
- Fish Audio S2.1 for streaming text to speech.
- Windows UI Automation through `uiautomation` and `pywin32`.
- Python state machines, event-driven runtime design, WebSocket and HTTP gateway patterns, and unit and integration tests.

I am not claiming production experience with every agent framework. The value of this project for me was learning the hard parts underneath frameworks: state, routing, tool safety, verification, latency, provider failure, and user interruption.

## The hardest problem: safe action without hallucinated control

The hardest problem was not getting a model to produce a plan. Models are good at sounding confident. The hard part was preventing that confidence from becoming unsafe or wrong desktop action.

A desktop agent can fail in very ordinary ways. A window moves. A button label changes. Two controls have similar names. A provider rate-limits mid-task. Speech recognition hears the wrong word. A tool call succeeds technically but opens the wrong thing. If the agent keeps going, small errors compound.

I handled this with boundaries:

- Use native Windows accessibility data first, not invented coordinates.
- Resolve targets with confidence matching instead of accepting the first similar control.
- Limit each task to five steps.
- Put a timeout on action chains.
- Isolate raw cursor movement and unconstrained key injection.
- Verify state after acting.
- Route around unhealthy models by role.
- Keep the runtime state explicit: idle, listening, thinking, executing, speaking.

This changed how I think about agents. The model is only one component. Reliability comes from the system around it: permissions, state, observation, verification, fallbacks, and clear stopping rules.

## Testing and current status

The public README reports 89 of 89 tests passing in the current suite. The repo includes tests for configuration, intent, tools, Windows tools, runtime core, voice consistency, speech components, and provider integrations.

Completed phases in the public roadmap are core runtime, voice reliability, multimodal vision and Windows automation, multi-step bounded agent with role routing, and the UI foundation. The next phase is interactive workflow editing, a live orb, and RAG improvements in the interface.

That status is honest: the agent core is built and tested, while the richer visual workflow layer is still next.

## What I learned

Building SERA taught me that agent quality is mostly systems engineering. Prompting matters, but it is not enough. A useful agent needs:

- Fast perception, because voice interaction feels broken when latency stacks up.
- Role-based models, because one model is rarely best for reasoning, vision, tool calls, and quick replies.
- Health-aware fallback, because provider limits are normal, not exceptional.
- Bounded autonomy, because desktop control needs guardrails.
- Verification after action, because tool success is not the same as task success.
- A visible state machine, because users need to know whether the agent is listening, thinking, acting, or speaking.

I am applying for junior AI agent roles because this is the work I want to keep doing: building agents that are useful in the real world, not just impressive in a chat window.

Code: https://github.com/KESHAVAPANDI/SERA-Desktop-Agent

Portfolio: https://keshavapandi-portfolio-site.netlify.app

## Short application answers for miss-lucy

Public repo personally built:
https://github.com/KESHAVAPANDI/SERA-Desktop-Agent

Published write-up:
PUBLISHED_URL_TO_ADD

SDKs, APIs, and frameworks used hands-on:
Python, Groq API, Mistral API including Codestral, OCR and Embed, Google Gemini API, OpenRouter fallback routing, NVIDIA Canary-Qwen 2.5B STT, Faster-Whisper, Fish Audio S2.1 streaming TTS, Windows UI Automation with `uiautomation` and `pywin32`, WebSocket and HTTP gateway patterns.

Hardest agent problem solved:
Safe desktop automation without hallucinated control. I used native Windows accessibility data, confidence-based target resolution, observe-act-verify loops, five-step and timeout limits, isolated risky input paths, explicit runtime states, and role-based model routing with health cooldowns so provider failures do not break the whole agent.

## Tailored resume top-links plan

Do not replace the canonical resume everywhere. Create one miss-lucy tailored copy only after the write-up is published.

Suggested file name:
Keshava-Pandi-AS-Resume-miss-lucy-2026-12-31.pdf

Top of page 1, directly under name and title, add one compact proof block:

Public proof: SERA desktop agent repo https://github.com/KESHAVAPANDI/SERA-Desktop-Agent | Write-up PUBLISHED_URL_TO_ADD | Portfolio https://keshavapandi-portfolio-site.netlify.app

Then add a short project bullet near the top, before internships if space allows:

SERA Desktop AI Agent: Built a voice-first Windows agent in Python with Groq, Mistral, Gemini and OpenRouter role routing, NVIDIA Canary-Qwen and Faster-Whisper STT, Fish Audio streaming TTS, native Windows UI Automation, observe-act-verify execution, five-step safety limits, and 89 passing tests reported in the public repo.

Checks before submit:
- Published write-up URL opens publicly without login.
- Repo link opens publicly.
- Resume top block contains both repo and write-up links.
- LinkedIn mandatory answers can truthfully be Yes for repo and video or blog at top of resume.
- No claim of OpenAI Agents SDK, Anthropic SDK, LangGraph, CrewAI, Google ADK, or Vercel AI SDK unless separately evidenced.
- Keep CGPA 8.4, B.Tech AI and Data Science 2022 to 2026, expected CTC 6 LPA, Bengaluru relocation Yes.

## Publishing options, no action taken

Best low-friction options: GitHub repo docs page or README-linked write-up, LinkedIn article or post, Medium, Dev.to, Hashnode, or portfolio blog page. For miss-lucy, a public URL is the key requirement. GitHub is fastest and keeps proof beside code. LinkedIn is also strong because the application is on LinkedIn.

Recommendation: publish on LinkedIn as an article or post and also add the same link near the top of the SERA README later if approved. Do not publish until Keshav approves exact platform and final text.
