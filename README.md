# Awesome Generative UI

A curated list of repositories and public products for generative UI.

This list focuses on projects you can study, run, or use, with an emphasis on:

- open-source frameworks and SDKs
- reference implementations and example apps
- public products that clearly ship generative UI patterns

It intentionally avoids becoming a generic AI tools directory.

## What is Generative UI?

Generative UI is the idea that an AI system does not only generate text or code, but also dynamically decides what interface to render for a given task, user intent, or context.

In practice, that can mean:

- a model choosing UI components and their props at runtime
- an agent returning structured UI instead of only markdown text
- a system generating interactive layouts, forms, tools, or visualizations tailored to the prompt

## Inclusion Criteria

Projects on this list should meet at least one of these:

- they are a notable open-source repository directly related to generative UI
- they are a strong implementation reference with runnable code
- they are a public product or demo that clearly exposes generative UI behavior

Projects are excluded if they are:

- generic AI app frameworks with no real UI-generation angle
- low-signal toy repos without meaningful implementation value
- unrelated infrastructure, model hosting, vector databases, or agent tooling

## Libraries and Frameworks

Sorted by GitHub stars as of 2026-04-04.

| Project | Stars | Why it matters |
| --- | --- | --- |
| [CopilotKit](https://github.com/CopilotKit/CopilotKit) | ![stars](https://img.shields.io/badge/stars-29,971-4c8eda?style=flat-square) | Framework for building agent-native applications with generative UI, shared state, and human-in-the-loop workflows. |
| [Vercel AI SDK](https://github.com/vercel/ai) | ![stars](https://img.shields.io/badge/stars-23,226-4c8eda?style=flat-square) | General AI app toolkit rather than a pure generative UI framework, but it remains one of the core building blocks behind many generative UI implementations. |
| [AG-UI Protocol](https://github.com/ag-ui-protocol/ag-ui) | ![stars](https://img.shields.io/badge/stars-12,803-4c8eda?style=flat-square) | Open protocol for bringing agents into frontend applications, including structured messages and generative UI primitives. |
| [tambo](https://github.com/tambo-ai/tambo) | ![stars](https://img.shields.io/badge/stars-11,118-4c8eda?style=flat-square) | React SDK focused explicitly on generative UI, where the AI decides which components to render and how to configure them. |
| [assistant-ui](https://github.com/assistant-ui/assistant-ui) | ![stars](https://img.shields.io/badge/stars-9,168-4c8eda?style=flat-square) | Popular React library for AI chat; useful for structured outputs, tool rendering, approvals, and composable AI interfaces. |
| [OpenUI](https://github.com/thesysdev/openui) | ![stars](https://img.shields.io/badge/stars-3,124-4c8eda?style=flat-square) | The Open Standard for Generative UI, previously surfaced under the Crayon name and centered on agentic interface rendering. |
| [Hashbrown](https://github.com/liveloveapp/hashbrown) | ![stars](https://img.shields.io/badge/stars-661-4c8eda?style=flat-square) | Framework for building agents that run the browser, with support for Angular and React. |
| [react-native-gen-ui](https://github.com/zerodays/react-native-gen-ui) | ![stars](https://img.shields.io/badge/stars-120-4c8eda?style=flat-square) | React Native library for function-calling-driven UI rendering and streaming chat experiences on mobile. |
| [mdocui](https://github.com/mdocui/mdocui) | ![stars](https://img.shields.io/badge/stars-6-4c8eda?style=flat-square) | Markdown-plus-tag streaming UI library for LLM output, aimed at mixing prose and interactive components in one response stream. |

## Reference Apps and Open-Source Products

Sorted by GitHub stars as of 2026-04-04.

| Project | Stars | Why it matters |
| --- | --- | --- |
| [Morphic](https://github.com/miurla/morphic) | ![stars](https://img.shields.io/badge/stars-8,731-4c8eda?style=flat-square) | AI-powered search engine with a generative UI and a strong open-source implementation for adaptive search experiences. |
| [Cofounder](https://github.com/nraiden/cofounder) | ![stars](https://img.shields.io/badge/stars-6,640-4c8eda?style=flat-square) | Full-stack app generator with a strong generative UI angle, covering interface generation alongside broader product scaffolding. |
| [gemini-chatbot](https://github.com/vercel-labs/gemini-chatbot) | ![stars](https://img.shields.io/badge/stars-1,313-4c8eda?style=flat-square) | Vercel Labs template showing dynamic chat and generative UI patterns using Gemini and the AI SDK. |
| [gen-ui-python](https://github.com/bracesproul/gen-ui-python) | ![stars](https://img.shields.io/badge/stars-388-4c8eda?style=flat-square) | Python-backed variant of the same concept, useful for teams building with LangChain Python. |
| [ai-sdk-preview-rsc-genui](https://github.com/vercel-labs/ai-sdk-preview-rsc-genui) | ![stars](https://img.shields.io/badge/stars-366-4c8eda?style=flat-square) | Historically important example of generative UI with React Server Components and `streamUI`; development is paused, but the pattern remains instructive. |
| [gen-ui](https://github.com/bracesproul/gen-ui) | ![stars](https://img.shields.io/badge/stars-293-4c8eda?style=flat-square) | LangChain.js and Next.js template for building a generative UI application with prebuilt UI features. |

## Research and Experimental Projects

- [Google Research: Generative UI](https://generativeui.github.io/) - Research project and paper site describing a full-stack implementation where the model generates custom web pages for prompts.

## Public Working Models

- [Google Search AI Mode](https://blog.google/products/search/gemini-3-search-ai-mode) - Search now uses Gemini 3 to generate dynamic visual layouts, interactive tools, and simulations tailored to the query.
- [Gemini app generative interfaces](https://blog.google/products/gemini/gemini-3-gemini-app/) - Google describes visual layout and dynamic view as its first generative interfaces inside the Gemini app.
- [Bolt.new](https://bolt.new/) - StackBlitz product for prompt-to-app generation with live preview and rapid iteration in the browser.
- [Lovable](https://lovable.dev/) - Public prompt-to-app builder focused on turning product ideas into deployable web applications.
- [Figma Make announcement](https://www.figma.com/blog/introducing-figma-make/) - Useful product writeup explaining the interaction model and product intent behind Figma Make.
- [v0](https://vercel.com/blog/announcing-v0-generative-ui) - One of the clearest public examples of generative UI as a product category, framed around prompt-to-interface generation.
- [The new v0](https://vercel.com/blog/introducing-the-new-v0) - Current positioning for v0 as a production-oriented prompt-to-app system rather than only an early prototype generator.

## Notes

- This list is independent and unofficial.
- Similar naming may exist elsewhere on the web; this repository is intended as a GitHub-first curated list.
- If a project is adjacent but not central to generative UI, it should stay out until the connection is clear.

## Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

Good additions are:

- clearly relevant to generative UI
- open-source or publicly usable
- technically informative, not just trend-chasing
- concise enough to describe in one line
