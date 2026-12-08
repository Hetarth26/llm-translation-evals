LLM Translation Testing

Automated tests for LLM translation quality, built with [Promptfoo](https://promptfoo.dev). The same translation tasks run across several models and prompt variants, and the outputs are scored automatically instead of being checked by hand.

## What it tests

Translation is hard to test with exact-match assertions. There are many valid ways to say the same thing, and the register (formal or informal) matters as much as the words. This project uses two complementary approaches.

### 1. Broad coverage with an LLM judge (`PromptFooConfig.yaml`)

Array-based test generation. The `language` and `input` arrays expand into every combination:

- **Languages:** French, German, Spanish, Italian, Portuguese
- **Phrases:** "Hello world", "Good morning", "How are you?", "Thank you very much", "See you later"

Each output is graded by an `llm-rubric` assertion. A second model judges whether the translation is correct, and anything below a 0.7 score fails.

**25 language × phrase combinations × 2 prompts × 3 models = 150 test cases from about 30 lines of config.**

### 2. Exact expectations with semantic similarity (`PromptFooconfig-scenarios.yaml`)

Scenario-based tests with a known-good reference translation for each language:

| Phrase | Spanish | French | German |
|---|---|---|---|
| Hello world | Hola mundo | Bonjour le monde | Hallo Welt |
| Good morning | Buenos días | Bonjour | Guten Morgen |
| How are you? | ¿Cómo estás? | Comment ça va? | Wie geht es dir? |

Each output is compared with the reference using a `similar` assertion (embedding similarity, threshold 0.90). This catches translations that are technically correct but drift from the expected wording or register. For example, the references for "How are you?" use the informal form, so an output that switches to the formal *¿Cómo está usted?* or *Wie geht es Ihnen?* scores lower and gets flagged.

**3 languages × 3 phrases × 2 prompts × 3 models = 54 test cases.**

### 3. Product-name preservation (`PromptFooConfig.yaml`)

Brand names should never be translated. This test asks each model to translate *"Open the Spotify app on your iPhone"* into French, German and Spanish. `contains` assertions then check that **Spotify** and **iPhone** come through unchanged. A model that localises or mangles a product name fails the test, which is a common and costly real-world translation bug.

## Models compared

- OpenAI `gpt-4.1-mini`
- OpenAI `gpt-4.1`
- Anthropic `claude-sonnet-5`

## Prompt variants

`prompts.txt` holds two prompts, so the same tests also compare prompt quality:

```
You're a translator. Translate this into {{language}}: {{input}}
---
Speak in {{language}}: {{input}}
```

The first gives the model a clear role and task. The second is deliberately vague. Comparing them shows how much prompt wording affects translation quality and consistency.

## Running it

You need Node.js, plus API keys for OpenAI and Anthropic.

```bash
# Windows (Command Prompt)
set OPENAI_API_KEY=sk-...
set ANTHROPIC_API_KEY=sk-ant-...

# Mac / Linux
export OPENAI_API_KEY=sk-...
export ANTHROPIC_API_KEY=sk-ant-...
```

Run either suite:

```bash
npx promptfoo@latest eval -c PromptFooConfig.yaml
npx promptfoo@latest eval -c PromptFooconfig-scenarios.yaml
```

View the results in a side-by-side comparison grid:

```bash
npx promptfoo@latest view
```

## What I learned

- **Exact-match assertions don't work for translation.** Semantic similarity against a reference, plus an LLM judge, gives far more useful signal than string comparison.
- **Register is a real test dimension.** "How are you?" has formal and informal forms in every language tested, and the models don't always stay consistent. Fixing the expected register in reference translations makes that drift visible.
- **One config, many tests.** Array variables and scenarios turn a few lines of YAML into a full test matrix across languages, prompts and models. That's the same idea as data-driven testing in traditional QA.
- **Prompt wording is part of what you're testing.** Running a strong and a weak prompt side by side measures how fragile the output is, not just whether one prompt works.

## Next steps

- Extend product-name tests to more brands and longer sentences, where models are more likely to translate names
- Add explicit formal/informal tone tests with `llm-rubric` (e.g. "Is this written in the informal register?")
- Run the suites in CI so a model or prompt change can't silently reduce translation quality
