# Intensive Reading (外刊精读)

A Claude Code skill for intensive reading of English-language publications like The Economist, The Atlantic, Nature, and more. Designed for Chinese-speaking English learners who want to master vocabulary through real-world context.

## Features

- **Paragraph-by-paragraph breakdown** — original text, summary, vocabulary, difficult sentences, and cultural background for each paragraph
- **Real-context example sentences** — every vocabulary word comes with authentic examples from movies, TV shows, TED talks, interviews, and documentaries (not dictionary-made examples)
- **Multiple input methods** — paste text directly, provide a URL, or describe a topic you want to read about
- **ANKI-ready vocabulary lists** — each session ends with a formatted vocabulary table ready for flashcard import
- **Gold sentence picks** — 2-3 memorable sentences from the article with translation and imitation prompts
- **Extended reading recommendations** — thematically related articles suggested after each session

## Installation

Place the `SKILL.md` file in your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/intensive-reading
cp SKILL.md ~/.claude/skills/intensive-reading/
```

The skill auto-triggers when you paste an English article, provide a link to one, or mention keywords like 精读, 外刊, or 逐段讲解 in Chinese.

## Usage

Once installed, simply start a conversation with Claude Code and:

```
精读这篇经济学人文章：https://www.economist.com/...
```

Or paste an article directly:

```
帮我精读下面这段文章：

[article text here]
```

Or ask for a topic:

```
帮我找一篇关于人工智能伦理的纽约时报文章，然后精读
```

## Teaching Methodology

The core philosophy: **vocabulary is only truly mastered in authentic context.**

### What gets taught

- High-frequency academic words (AWL, COCA)
- Common words with uncommon meanings (熟词僻义)
- Natural collocations, phrasal verbs, and idioms
- Topic-core vocabulary essential for comprehension
- Expressions worth adding to active vocabulary

### What gets skipped

- Overly obscure technical jargon (unless it blocks understanding)
- A1-A2 level basic vocabulary
- Words already taught in previous paragraphs

### Example sentence source priority

1. Classic movie lines (with film title and year)
2. Popular TV series dialogue (with show name, season/episode)
3. TED talks / commencement speeches (with speaker, occasion, year)
4. Celebrity interviews / talk shows (with program name, person)
5. Documentary narration (with title)
6. BBC/CNN news broadcasts (with outlet and date)

## Output Structure

Each session follows a three-step flow:

| Step | Content |
|------|---------|
| **Overview** | Source, topic, difficulty rating (1-5 stars, CEFR level), topic tags, Chinese summary |
| **Paragraph deep-dive** | Original text → summary → vocabulary deep-dive (3-8 words with movie/TV examples) → difficult sentence analysis → cultural background |
| **Review** | Full vocabulary list (ANKI format), gold sentences for memorization, extended reading suggestions |

## Example Session

See [SKILL.md](SKILL.md) for the full prompt template used by Claude Code to deliver this experience.

## Requirements

- Claude Code (with skill support)
- WebFetch tool access (for fetching articles from URLs)

## License

MIT
