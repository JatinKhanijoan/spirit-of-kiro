# Spirit of Kiro — Product Overview

Spirit of Kiro is an AI-powered infinite crafting workshop game, built as a demo project for the Kiro IDE. Over 95% of the code was written by prompting Kiro.

## Core Game Loop

1. **Pull** — Players pull items from a dispenser. Items are either freshly AI-generated (unique names, descriptions, materials, damage, skills) or recycled from items discarded by other players.
2. **Craft** — Items have skills/quirks that can be used on other items. An LLM calculates the outcome — there is no hardcoded crafting schema.
3. **Sell** — An AI appraiser evaluates item condition and skills, then pays out a portion of its assessed value.

## Key Design Principles

- **AI enables emergent interactions** — crafting outcomes are open-ended and driven by LLM reasoning, not hardcoded recipes.
- **Scale improves player experience** — discarded items are pooled and reused so new players receive items instantly; vector-matched images reduce AI image generation costs over time.
- **Shared item economy** — items move between players via a shared discard pool. A player cannot receive their own previously discarded items.

## AI Features

- **Item generation** — Amazon Bedrock (Claude Sonnet 4.6, Nova Pro fallback) generates item metadata as YAML wrapped in `<RESULT>` tags.
- **Crafting resolution** — LLM streams results via XML tags (`<STORY>`, `<ITEM>`, `<REMOVED_ITEM>`).
- **Appraisal** — LLM evaluates item condition and skills to determine sale price and appraiser happiness score.
- **Item images** — Amazon Nova Canvas generates images; Amazon Titan Text Embeddings v2 + MemoryDB vector DB enables image reuse for visually similar items.

## Authentication

Amazon Cognito handles user signup and signin. All game actions require an authenticated WebSocket connection.
