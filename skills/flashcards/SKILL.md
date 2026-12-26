---
name: flashcards
description: >-
  Use this skill whenever creating, drafting, adding, or proactively
  suggesting flashcards for the Obsidian System Design / AI vault (synced
  to Anki via flashcards-obsidian) as new core concepts arise. Matches
  vault conventions, avoids duplicates, protects Anki sync metadata, and
  prints full cards with target paths and commit message for approval
  before writing.
---

# Obsidian Flashcards

## Rules

- **Vault location:** Target `C:\Users\dumit\Documents\obsidian-vault\<Domain>\` (e.g., `System Design/` for distributed systems, databases, cloud & data; `AI/` for LLMs, agents, memory, RAG, MCP, evals) so `folderBasedDecks` maps each folder to its Anki deck. Append to an existing concept note when the topic matches, or create a focused evergreen concept note.
- **Atomic concept notes:** One distinct concept per note (atomic/Zettelkasten style), even if a note holds only 1–2 cards; expand acronyms in titles so filenames are self-explanatory, and move matching `q-xxxx` YAML frontmatter entries alongside cards whenever splitting or moving them between files.
- **Card syntax:** Place cards under `## Flashcards` using H6 headings tagged with `#card` (`###### <Question>? #card`) followed immediately by a concise answer.
- **Protect sync metadata:** Never edit or delete existing `flashcards:` YAML frontmatter or `^q-xxxx` block anchors, and never manually invent `^q-xxxx` IDs (`flashcards-obsidian` generates them on sync).
- **Define first:** Always open a concept note with a `"What is X?"` definition card before testing mechanisms, trade-offs, or comparisons; never rely on undefined jargon.
- **Strictly atomic:** Test **one** fact, mechanism, or trade-off per card — never combine two concepts or ask multi-part "and" questions; split multi-concept answers into separate cards, and pair list overview cards (e.g., 3 layers) with 1 dedicated card per item.
- **Ultra-short answers:** Keep answers to **1 crisp sentence** (~15–20 words max); use a tiny 2–3 item bullet list only for an irreducible set, with **bold** key terms.
- **Count hints:** When recalling an irreducible set of *N* items, include `(N)` in the question (e.g., `What are the three ... (3)? #card`).
- **No rote lists:** Never ask "name N examples/use cases"; test the underlying **why/when** trade-off or decision rule instead (mentioning examples parenthetically).
- **No vendor trivia:** Omit "Cloud X equivalent of Cloud Y" mapping cards unless explicitly requested.
- **Use wikilinks:** Connect related concepts with Obsidian `[[Note Name]]` or `[[Note Name|alias]]` links when matching notes exist in `System Design/`.
- **No duplicates:** Read the target note before drafting to avoid repeating existing questions.
- **Core coverage:** Cover every core concept, mechanism, trade-off, and failure mode of the topic without skipping fundamentals; omit only trivia and redundant paraphrases.
- **Proactive batch proposal:** Whenever new core concepts, fundamentals, mechanisms, or trade-offs arise, proactively draft and print the full atomic cards, target vault path(s), and proposed vault commit message in the same response — always wait for approval before writing to the vault or committing.

## Workflow

1. **Map core concepts:** Identify all core concepts, mechanisms, trade-offs, and failure modes of the topic so nothing essential is missed.
2. **Select target notes:** Inspect the matching domain folder(s) in `C:\Users\dumit\Documents\obsidian-vault\` to decide whether to append to an existing note or create a new concept note.
3. **Check existing cards:** Read target note(s) to match tone, find wikilink targets, and prevent duplicate cards.
4. **Draft cards:** Read [flashcard-template.md](./flashcard-template.md) and draft strictly atomic cards covering every mapped core concept.
5. **Confirm with user:** Show target note path(s) and the full drafted cards; wait for approval or edits.
6. **Write safely:** Append approved cards under `## Flashcards` (creating the section if absent) without touching existing frontmatter or `^q-xxxx` anchors.
