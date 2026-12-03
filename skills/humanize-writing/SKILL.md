---
name: humanize-writing
description: Check whether text reads as AI-written (using Wikipedia's Signs of AI writing criteria) and rewrite articles so they read like a human wrote them.
version: 1.0.0
user-invocable: true
argument-hint: "[check|humanize] (optional — defaults to both)"
---

# Humanize writing

Two jobs:
1. **Check**: audit a text for signs of AI writing and report what you find.
2. **Humanize**: rewrite the text so those signs are gone and it reads like a person wrote it.

If the user doesn't say which, do both: a short audit, then the rewrite.

The criteria come from Wikipedia's "Signs of AI writing" guide (WikiProject AI Cleanup): https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing. Spotting one sign doesn't prove anything. LLMs learned from human writing, and people use em dashes and "moreover" too. What gives text away is a **cluster** of these signs together. Never say a text is "definitely AI". Give a likelihood and the evidence behind it.

The word lists below are English. For text in other languages (Ukrainian, Russian, Spanish, etc.), look for the same structural patterns (inflated significance, -ing style tack-on clauses, rule of three, negative parallelism, summary endings, promotional tone) and for that language's own stock phrases.

---

## The criteria

### A. Language and tone

1. **Inflated importance, symbolism and legacy.** Ordinary facts get dressed up as historic or meaningful.
   "stands as a testament to", "plays a vital/pivotal/crucial role", "underscores its importance", "highlights the significance", "reflects broader trends", "enduring legacy", "left an indelible mark", "deeply rooted", "a key turning point", "marks a significant milestone", "in the evolving landscape of", "setting the stage for", "symbolizing".
2. **Promotional, ad-copy language.** It reads like a TV commercial or a travel brochure.
   "nestled in", "in the heart of", "boasts", "vibrant", "rich cultural heritage", "breathtaking", "stunning", "must-visit", "renowned", "world-class", "seamless", "cutting-edge", "commitment to excellence", "showcasing", "a hidden gem".
3. **Editorializing and signposting.** The writer steps in to tell the reader what matters.
   "It's important to note", "It is worth noting", "It's crucial to remember", "Notably,", "Interestingly,", "No discussion of X would be complete without".
4. **Too many essay connectors.** "Moreover", "Furthermore", "Additionally", "In addition", "On the other hand", "Consequently", piled up sentence after sentence.
5. **Summary endings on sections.** "In summary", "In conclusion", "Overall", "Ultimately", or a closing paragraph that just repeats the section.
6. **Formula "challenges and future outlook" conclusion.** "Despite its [successes], X faces several challenges, including…", "Looking ahead…", "Future prospects…", "remains to be seen", ending on a vague hopeful note.
7. **Negative parallelism.** "Not only X, but also Y", "It's not just X, it's Y", "This isn't about X — it's about Y", "No X. No Y. Just Z."
8. **Rule of three.** Triplets used out of habit: "fast, reliable, and scalable", "innovation, collaboration, and growth", three-item lists in sentence after sentence.
9. **Shallow analysis tacked on as an -ing clause.** A fact, then a participle phrase that "interprets" it:
   "…, highlighting its importance", "…, emphasizing the need for", "…, reflecting the community's", "…, contributing to", "…, ensuring that", "…, showcasing", "…, underscoring", "…, fostering".
10. **Vague attribution (weasel words).** "Experts argue", "Observers have noted", "Industry reports suggest", "Critics say", "It is widely regarded", "has been described as", with nobody named.
11. **Avoiding plain "is" and "has".** "serves as", "stands as", "functions as", "represents", "boasts", "features", "offers" used where "is" or "has" would do.
12. **Synonym cycling.** The same thing gets a new name every sentence ("the city… the metropolis… the urban hub… the vibrant locale").
13. **False ranges.** "From X to Y" where X and Y aren't the ends of any real scale ("from ancient traditions to modern innovations").
14. **Overused AI vocabulary.** One of these means little. A cluster means a lot:
    delve, tapestry, testament, intricate/intricacies, meticulous(ly), pivotal, crucial, vital, key (as an adjective everywhere), landscape (abstract), realm, garner, bolster, foster, enhance, elevate, showcase, underscore, highlight, interplay, align with, resonate, vibrant, enduring, multifaceted, nuanced, robust, seamless, comprehensive, holistic, ever-evolving, dynamic, navigate (abstract), embark, journey (abstract), unlock, unleash, harness, empower, game-changer, valuable insights, commendable, noteworthy, a myriad of, plethora.

### B. Style and formatting

15. **Title Case In Headings** instead of sentence case.
16. **Too much bold.** Bolded phrases scattered through body text.
17. **Bullet lists with bold inline headers**, like `**Scalability:** The system…`, used where prose would read better.
18. **Emoji** in headings or as bullet markers (🚀 ✅ 💡 📌).
19. **Em dash overuse.** More em dashes than a casual human writer would use, in spots where a comma, colon or parentheses would be normal.
20. **Curly quotes and apostrophes** (“ ” ‘ ’) mixed with straight ones, or appearing in a context that normally uses straight quotes.
21. **Tables or headings where nothing calls for them**, giving a short piece the shape of a report.
22. **Very even structure.** Paragraphs of the same length, every section the same shape, sentences of the same rhythm.
23. **Letter or chat form inside an article.** "Subject:", "Dear…", a sign-off, or a sudden switch to talking to the reader.

### C. Leftovers from a chatbot

24. **Talk aimed at the user.** "Certainly!", "Of course!", "Here is a…", "I hope this helps", "Let me know if you'd like…", "Would you like me to…", "Feel free to…".
25. **Flattery.** "Great question!", "You're absolutely right", "What a fascinating topic".
26. **Knowledge-cutoff disclaimers and hedging about gaps.** "As of my last update", "As of [year]", "While specific details are limited", "is not widely documented", "based on available information", "likely" or "may have" covering for missing facts.
27. **Refusals and AI self-reference.** "As an AI language model", "I cannot…".
28. **Unfilled templates.** `[Your Name]`, `[Company]`, `INSERT_LINK`, `2025-XX-XX`, `<insert example>`.
29. **Leftover markup and tool artifacts.** Markdown (`**`, `##`) where it isn't rendered, `turn0search0`, `:contentReference[oaicite:0]`, `utm_source=chatgpt.com` in links, `{"attribution": …}`, stray citation brackets.

### D. Sources and facts

30. **Made-up or broken references.** URLs that don't exist, invalid DOIs or ISBNs, real authors credited with papers they never wrote, sources that don't back the claim, or links to generic home pages.
31. **Confident detail that can't be checked**, or details that change from one paragraph to the next.
32. **A sudden change of voice** partway through, compared with the writer's other text.

---

## Mode 1: Check

1. Read the whole text once without judging.
2. Go through criteria 1–32. For each hit, record the criterion number and name, the exact quote, and the location (paragraph or heading).
3. Weigh the hits. Chatbot leftovers (24–29) and fabricated sources (30) are strong evidence on their own. Most of A and B only count when several appear together. Discount signs that suit the genre: em dashes in a magazine essay, bold in a README.
4. Report:

```
AI-likelihood: Low / Medium / High: one sentence on why

Strongest signals
- [#9 shallow -ing analysis] "…, highlighting the city's rich heritage" (para 2)
- …

Weaker / genre-normal signals
- …

Vocabulary hits: delve ×2, pivotal ×3, testament ×1, …
Structure notes: e.g. every section ends with a summary; all paragraphs 3–4 sentences
```

Keep the report factual. It describes the text, not the person who wrote it.

## Mode 2: Humanize (rewrite)

Goal: the same facts and meaning, written the way a knowledgeable person writes when they're not trying to impress anyone.

Rules:
- **Keep every fact and add none.** Don't invent figures, quotes, sources, anecdotes or personal experiences to sound human. If something needs a specific detail that's missing, write `[add specific: …]` and tell the user.
- **Delete before you rephrase.** Most AI tells are filler. Cut "It's important to note that", the tacked-on -ing clauses, the summary closers, and the "challenges and future outlook" paragraph, unless the user actually wants that content.
- **Say it plainly.** "is" and "has" instead of "serves as" and "boasts". Use concrete nouns and verbs. Swap AI vocabulary for ordinary words ("use", not "leverage"; "shows", not "underscores"), or drop the word.
- **Make claims specific or drop them.** "Experts say" becomes a named source if the text has one. Otherwise state it as the writer's own claim or remove it. Turn "significant growth" into the actual number if it's in the source.
- **Break the patterns.** Not every list has three items. Drop "not only… but also". Vary sentence length: some short, some long, the odd fragment where it fits. Let paragraph lengths differ.
- **Tone down the promotion.** Describe; don't sell. Remove words like "breathtaking", "vibrant", "nestled" and "world-class" unless a quote supports them.
- **Formatting:** sentence-case headings, bold only where it really helps, no emoji unless the user's genre uses them, prose instead of bold-header bullet lists where the content is an explanation. Most em dashes become commas, periods, colons or parentheses, with at most one or two left per article. Use straight quotes unless the publication's style uses curly ones.
- **Keep a voice.** Where the article is the user's own (blog post, opinion piece, tutorial), first person, a clear opinion, a dry aside or a direct sentence is fine. For neutral or encyclopedic pieces, stay neutral but plain.
- **Clear out every chatbot leftover:** greetings, offers to help, disclaimers, placeholders, markup artifacts, `utm_source=chatgpt.com`.
- **Match the user's language and register.** If they write in Ukrainian or Spanish, rewrite in that language and apply the same principles to its own clichés.

Output:
1. The rewritten text, ready to paste.
2. A short change log of 3–6 bullets: what kinds of things you cut or changed, plus any `[add specific]` gaps the user should fill.
3. If the user asks, a re-check of the new version using Mode 1.

Don't present the rewrite as a guaranteed way past AI detectors. Detectors are unreliable either way, and the real aim is writing that reads well. For long articles, rewrite section by section so nothing gets dropped.