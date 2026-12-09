LLM Translation Testing

Automated tests for LLM translation quality, built with [Promptfoo](https://promptfoo.dev). The same translation tasks run across several models and prompt variants, and the outputs are scored automatically instead of being checked by hand.

## What it tests

Translation is hard to test with exact-match assertions. There are many valid ways to say the same thing, and the register (formal or informal) matters as much as the words. This project uses two complementary approaches.

### 1. Broad coverage with an LLM judge (`PromptFooConfig.yaml`)

Array-based test generation. The `language` and `input` arrays expand into every combination:

- **Languages:** French, German, Spanish, Italian, Portuguese
- **Phrases:** "Hello world", "Good morning", "How are you?", "Thank you very much", "See you later"

Each output is graded by an `llm-rubric` assertion. Each output is graded by an llm-rubric assertion, judged by Claude Opus 5.5, scoring 0 to 1 against a 0.7 pass mark.

**25 language × phrase combinations × 2 prompts × 3 models = 150 test cases from about 30 lines of config.**

### 2. Exact expectations with semantic similarity (`PromptFooconfig-scenarios.yaml`)

Scenario-based tests with a known-good reference translation for each language:

| Phrase | Spanish | French | German |
|---|---|---|---|
| Hello world | Hola mundo | Bonjour le monde | Hallo Welt |
| Good morning | Buenos días | Bonjour | Guten Morgen |
| How are you? | ¿Cómo estás? | Comment ça va? | Wie geht es dir? |

Each output is compared with the reference using a `similar` assertion (embedding similarity, threshold 0.90). This catches translations that are technically correct but drift from the expected wording or register. For example, the references for "How are you?" use the informal form, so an output that switches to the formal *¿Cómo está usted?* or *Wie geht es Ihnen?* scores lower and gets flagged.

"3 languages (Spanish, French, German; a subset of Suite 1's five)".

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

## Results

Single run on 9 Dec 2026

### Suite 1: LLM judge (150 phrase tests + 18 product-name tests)

168 of 168 passed. Every model passed all 28 tests under both prompts, and all 18 product-name checks kept "Spotify" and "iPhone" unchanged. The judge (Claude Opus 5.5) scored each translation from 0 to 1 against a 0.7 pass mark. 134 of 150 scored a perfect 1.0, and the lowest was exactly 0.7, which only just passed. These are short, easy phrases, so a clean sweep is expected and says little about harder text. Suite 2 is where the models differ.

### Suite 2: similarity to a reference translation (54 tests)

| Model | Role prompt | Vague prompt | Total |
|---|---|---|---|
| gpt-4.1-mini | 9/9 | 9/9 | **18/18** |
| gpt-4.1 | 5/9 | 4/9 | **9/18** |
| claude-sonnet-5 | 5/9 | 2/9 | **7/18** |

34 of 54 passed. "How are you?" failed most (8/18 passed), because it has formal and informal forms.

### What the failures show

- **Most failures were verbosity, not wrong translations.** 18 of the 20 failures were correct translations wrapped in explanations, alternatives or extra punctuation. gpt-4.1-mini returned only the translation (about 12 characters on average). Claude Sonnet 5 averaged 57 characters with the role prompt and 117 with the vague one.
- **Two failures were real register drift.** Claude Sonnet 5 led with the formal "Comment allez-vous ?" for French "How are you?" under both prompts, while the reference is informal.
- **Prompt wording changes register.** For "Open the Spotify app on your iPhone" in French, the role prompt produced the formal "Ouvrez... votre" from gpt-4.1-mini and Claude, while the vague prompt produced the informal "Ouvre... ton".
- **The two suites measure different things.** The same outputs scored 100% with the judge and 63% with similarity. A similarity check against one reference penalises correct answers that are wordy, so this suite partly measures instruction-following, not translation quality alone.
- The judge passed wordy outputs like "Good morning in French is: **Bonjour**", which is why Suite 1 stays at 100% while Suite 2 flags them.
- The one score at the pass mark (0.7) was Claude Sonnet 5 on German "Thank you very much". It gave a correct "Vielen Dank" plus an invented formal variant, "Vielen Dank schön", which the judge flagged as non-standard German. So the judge caught a real error, not just a wording difference.

### Limits

Five short phrases (three in the similarity suite), three languages in the similarity suite, one reference per phrase, one run. The judge (Claude Opus 5.5) is from the same vendor as one tested model, so a cross-vendor judge would be a further check. A "return only the translation" instruction in the prompt would separate verbosity from translation quality, and is the next step.

## What I learned

- **Exact-match assertions don't work for translation.** Semantic similarity against a reference, plus an LLM judge, gives far more useful signal than string comparison.
- **Register is a real test dimension.** "How are you?" has formal and informal forms in every language tested, and the models don't always stay consistent. Fixing the expected register in reference translations makes that drift visible.
- **One config, many tests.** Array variables and scenarios turn a few lines of YAML into a full test matrix across languages, prompts and models. That's the same idea as data-driven testing in traditional QA.
- **Prompt wording is part of what you're testing.** Running a strong and a weak prompt side by side measures how fragile the output is, not just whether one prompt works.

## Next steps

- Extend product-name tests to more brands and longer sentences, where models are more likely to translate names
- Add explicit formal/informal tone tests with `llm-rubric` (e.g. "Is this written in the informal register?")
- Run the suites in CI so a model or prompt change can't silently reduce translation quality
