# Awesome Generative UI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Frameworks, apps, and products where AI dynamically generates UI at runtime.

This list focuses on projects you can study, run, or use, with an emphasis on:

- Open-source frameworks and SDKs.
- Reference implementations and example apps.
- Public products that clearly ship generative UI patterns.

It intentionally avoids becoming a generic AI tools directory.

## Contents

- [What is Generative UI](#what-is-generative-ui)
- [Inclusion Criteria](#inclusion-criteria)
- [Libraries and Frameworks](#libraries-and-frameworks)
- [Reference Apps and Open-Source Products](#reference-apps-and-open-source-products)
- [Research and Experimental Projects](#research-and-experimental-projects)
- [Public Working Models](#public-working-models)

## What is Generative UI

Generative UI is the idea that an AI system does not only generate text or code, but also dynamically decides what interface to render for a given task, user intent, or context.

In practice, that can mean:

- A model choosing UI components and their props at runtime.
- An agent returning structured UI instead of only markdown text.
- A system generating interactive layouts, forms, tools, or visualizations tailored to the prompt.

## Inclusion Criteria

Projects on this list should meet at least one of these:

- They are a notable open-source repository directly related to generative UI.
- They are a strong implementation reference with runnable code.
- They are a public product or demo that clearly exposes generative UI behavior.

Projects are excluded if they are:

- Generic AI app frameworks with no real UI-generation angle.
- Low-signal toy repos without meaningful implementation value.
- Unrelated infrastructure, model hosting, vector databases, or agent tooling.

## Libraries and Frameworks

- [CopilotKit](https://github.com/CopilotKit/CopilotKit) - Open-source stack for putting agents in front of users, with generative UI, shared state, and human-in-the-loop for React, Angular, Vue, React Native, Slack, and Microsoft Teams.
- [Vercel AI SDK](https://github.com/vercel/ai) - General AI app toolkit and one of the core building blocks behind many generative UI implementations.
- [OpenUI](https://github.com/thesysdev/openui) - Open standard for generative UI centered on agentic interface rendering.
- [AG-UI Protocol](https://github.com/ag-ui-protocol/ag-ui) - Open event-based protocol, now at 1.0, for connecting agents to frontend applications with streaming messages, shared state, and tool calls.
- [json-render](https://github.com/vercel-labs/json-render) - Vercel Labs framework that renders AI-generated JSON specs constrained to a catalog of components and actions you define, for React, Vue, Svelte, Solid, and React Native.
- [A2UI](https://github.com/a2ui-project/a2ui) - Streaming protocol and renderers that let agents describe interfaces as data, drawn with native components in React, Angular, Lit, Flutter, SwiftUI, and Jetpack Compose.
- [assistant-ui](https://github.com/assistant-ui/assistant-ui) - React library for AI chat with structured outputs, tool rendering, approvals, and composable AI interfaces.
- [tambo](https://github.com/tambo-ai/tambo) - Self-hostable generative UI toolkit for React, where the AI decides which of your components to render and how to configure them. The hosted Tambo Cloud service shut down in October 2026.
- [mcp-ui](https://github.com/MCP-UI-Org/mcp-ui) - SDK for serving interactive UI over MCP, whose patterns directly influenced the MCP Apps specification.
- [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) - Official Model Context Protocol extension for interactive UIs that MCP tools render inline in Claude, ChatGPT, and other compatible clients.
- [Skybridge](https://github.com/alpic-ai/skybridge) - Full-stack React and TypeScript framework for building type-safe MCP Apps, with a local emulator and hot reload.
- [AGenUI](https://github.com/AGenUI/AGenUI) - A2UI SDK for native, streaming generative UI on iOS, Android, and HarmonyOS.
- [Prefab](https://github.com/PrefectHQ/prefab) - Python UI framework from Prefect for declaring interfaces ahead of time or having agents generate them on the fly, rendered through a bundled React renderer.
- [Hashbrown](https://github.com/liveloveapp/hashbrown) - Headless TypeScript framework for agents that run in the browser and render your own React or Angular components.
- [mdocUI](https://github.com/mdocui/mdocui) - Streaming generative UI library that uses Markdoc tags to mix prose and interactive components in one LLM response.

## Reference Apps and Open-Source Products

- [Morphic](https://github.com/miurla/morphic) - AI-powered search engine whose answers render inline components live from a streamed JSON spec.
- [Open Intelligent UI (CopilotKit)](https://github.com/CopilotKit/OpenIntelligentUI) - Chat app where the agent chooses between plain text, a native component, or a custom interactive UI for each answer.
- [gemini-chatbot](https://github.com/vercel-labs/gemini-chatbot) - Vercel Labs template showing dynamic chat and generative UI patterns using Gemini and the AI SDK.
- [Open Intelligent UI (Thesys)](https://github.com/thesysdev/open-intelligent-ui) - Open-source recreation of ChatGPT's Intelligent UI built on OpenUI, with streamed maps, charts, and working tools.

## Research and Experimental Projects

- [Google Research: Generative UI](https://generativeui.github.io/) - Research project and paper site describing a full-stack implementation where the model generates custom web pages for prompts.

## Public Working Models

- [Google Search AI Mode](https://blog.google/products-and-platforms/products/search/gemini-3-search-ai-mode/) - Search uses Gemini to generate dynamic visual layouts, interactive tools, and simulations tailored to the query.
- [Gemini app generative interfaces](https://blog.google/products-and-platforms/products/gemini/gemini-3-gemini-app/) - First generative interfaces inside the Gemini app, including visual layouts and dynamic views.
- [ChatGPT Intelligent UI](https://openai.com/index/gpt-6-for-everyone/) - ChatGPT answers that mix text with charts, forms, buttons, and interactive tools, streamed from a library of native components.
- [Claude inline visuals](https://claude.com/blog/claude-builds-visuals) - Custom charts, diagrams, and other visualizations that Claude builds in its replies and adjusts as the conversation develops.
- [Google Stitch](https://stitch.google.com/) - Google design tool that generates UIs for mobile and web applications.
- [Bolt.new](https://bolt.new/) - StackBlitz product for prompt-to-app generation with live preview and rapid iteration in the browser.
- [Lovable](https://lovable.dev/) - Prompt-to-app builder focused on turning product ideas into deployable web applications.
- [Figma Make](https://www.figma.com/make/) - Figma's prompt-to-interface product with generative UI as its core interaction model.
- [v0](https://v0.app/) - Vercel's production-oriented prompt-to-app product and one of the clearest public examples of generative UI as a product category.
- [Kite](https://kite.new/) - Collaborative design canvas where AI agents connect over a hosted MCP server and generate interfaces as editable layers (frames, text, components, auto layout) that a team keeps editing, with frames exportable as HTML, React, or Tailwind.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

Good additions are:

- Clearly relevant to generative UI.
- Open-source or publicly usable.
- Technically informative, not just trend-chasing.
- Concise enough to describe in one line.

## Footnotes

- This list is independent and unofficial.
- Similar naming may exist elsewhere on the web; this repository is intended as a GitHub-first curated list.
- If a project is adjacent but not central to generative UI, it should stay out until the connection is clear.
