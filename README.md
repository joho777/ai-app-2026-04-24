# GPT-5.5 PromptLab

A single-file, interactive web app inspired by the GPT-5.5 trend.

## What it does

- Prompt sandbox with adjustable depth, temperature, context size, and output limits
- Token and latency estimators
- Safety trigger detection with optional guardrails (simulated refusal + safer alternatives)
- Simulated reasoning trace view (including pseudo tool-call JSON)
- Pin two runs and compare cost/latency/safety/quality side-by-side
- Export the latest run as Markdown
- Generate a shareable link that encodes your settings into the URL hash

## Trend

- Title: GPT-5.5
- Source: https://openai.com/index/introducing-gpt-5-5/

## Run locally

Open `index.html` in your browser.

## Notes

This is an educational simulator. It does not call any external APIs and is not an actual model.
