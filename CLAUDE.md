# Mythos — project rules

This folder is a fantasy world-building project, not code. The goal is a single, well-organized source of truth in `Collated Data/`.

- Source PDFs in this folder (OneNote exports and `Adav Story.pdf`) are never edited. Their text copies are in `Collated Data/_raw/`.
- World Anvil (https://www.worldanvil.com/w/mythos-inazumaron) is an older source (c. 2019). Plain web fetches get a 403, so read it through the built-in browser.
- In the Adav story, only the "Actual writing" sections are canon. Ignore the "Outline" blocks. The "Detail Master list" at the top counts as author notes.
- Source precedence: Adav story > OneNote > World Anvil. Still flag every contradiction to the author.
- Dating: subtract 620 from every World Anvil CV date (WA 1500 → 880 CV, the "present" of the Hydoros sagas). Adav story dates stand as written.
- Never resolve a contradiction silently. Log it in `Collated Data/open-questions.md` and let the author decide. Exact duplicates may be merged.
- Every fact on a canon page carries a source tag: `[WA]`, `[ON:<section>]`, `[Adav ch.N]`. See `Collated Data/README.md` for layout and conventions.
- Use the author's spellings unless a standardization is recorded under Resolved in `open-questions.md`.
