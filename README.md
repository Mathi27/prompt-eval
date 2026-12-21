# Promptfoo + Ollama demo

Compares two tweet-writing prompts across two local models (`llama3.1:8b`, `qwen2.5:7b`) using [Promptfoo](https://promptfoo.dev). No API key needed.

**Full step-by-step guide with screenshots: open [`docs/index.html`](docs/index.html) in a browser.**

## Quick start

```bash
ollama pull llama3.1:8b
ollama pull qwen2.5:7b
npm install -g promptfoo

promptfoo eval     # run the evaluation
promptfoo view     # browse results at http://localhost:15500
```

## Structure

```
promptfooconfig.yaml   # eval definition (prompts, providers, tests, assertions)
docs/
  index.html           # illustrated guide
  images/              # screenshots used by the guide
```

## Learn more

- Docs: https://promptfoo.dev/docs/intro
- Ollama provider: https://promptfoo.dev/docs/providers/ollama
- Assertions: https://promptfoo.dev/docs/configuration/expected-outputs
- Examples: https://github.com/promptfoo/promptfoo/tree/main/examples
