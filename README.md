# Weather AI Agent

Chat with weather AI agent to plan your activities today

## Demo

![Demo screenshot](assets/demo.png)

## Getting Started

Use LM Studio local model (openai/gpt-oss-20b)

This project is configured to use the OpenAI-compatible LM Studio endpoint.

1. In LM Studio, load `openai/gpt-oss-20b` and start the local server.
2. Set environment variables (copy from `.env.example`):

```shell
OPENAI_API_KEY=lm-studio
OPENAI_BASE_URL=http://127.0.0.1:1234/v1
```

3. Start development server


```shell
npm run dev
```

Open [http://localhost:4111](http://localhost:4111) in your browser.

