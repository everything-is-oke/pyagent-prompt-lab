# PromptLab

PromptLab is an AI-powered prompt engineering assistant. Describe your task and PromptLab generates optimized system prompts, few-shot examples, and chain-of-thought templates — all powered by Xiaomi MiMo V2.5 Pro meta-reasoning.

## Features

- **System Prompt Generator**
- **Few-shot Builder**
- **Chain-of-Thought Designer**
- **Prompt Analyzer**
- **A/B Test Suggestions**

## Tech Stack

- **Backend**: Python 3 + Flask
- **AI Model**: Xiaomi MiMo V2.5 Pro
- **Frontend**: Tailwind CSS
- **Deployment**: Vercel

## Local Development

```bash
pip install -r requirements.txt
python api/index.py
```

## API

```
POST /api/generate
Content-Type: application/json

{
  "input": "Your message here"
}
```

## Environment Variables

```
MIMO_API_KEY=your_key
MIMO_BASE_URL=https://llm.tbuglabs.com/v1
MIMO_MODEL=mimo/mimo-v2.5
```

## License

MIT
