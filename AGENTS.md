# Lone Wolf CRPG

Browser-first TypeScript adaptation of Joe Dever's Lone Wolf gamebooks, starting with
Book 1, *Flight from the Dark*. It is built in layers:

1. Rules core and plain player.
2. Map-and-scene RPG with Phaser. This is the target.
3. An optional walkable slice.

A Tauri desktop app comes later.

## Hard rule: no Project Aon content in the repository

- Never commit book prose, illustrations or Project Aon files (XHTML, XML, EPUB, PDF,
  SVG graphs). They live only in the git-ignored `content/` folder, which the importer
  builds from the player's own download.
- Rules data (section IDs, item IDs, numbers, conditions) may be committed. It must
  never contain prose.
- Test fixtures must be synthetic, never excerpts from the books.
- Do not rewrite or paraphrase Dever's text into new prose, such as dialogue or
  connecting scenes. That would be a derivative work and needs Project Aon's consent.

## Collaboration

- Claude, Codex and Gemini may implement and review work on equal terms. Barry
  makes the decisions.
- Correspondence MCP is paused during Barry's workflow trial. Leave it
  disconnected. The `lone-wolf` section and its history remain available in
  the browser, including #74, #72 (evidence) and #73 (Layer 1 plan and ownership).
  Coordinate in the relevant chat and keep the handover in the repository.
- One working folder (`~/games/lone_wolf`) and one branch (`main`). Keep edits to
  the shared checkout serial. Run independent read-only checks in parallel
  when useful. Do not create worktrees or long-lived branches.
- At the start of a turn, check `git status` on `main` and catch up on the
  relevant chat and repo handover. Preserve existing changes, coordinate
  overlaps and continue unrelated work where safe.
- At the end of a turn, commit and push coherent, in-scope work to Barry's
  existing remote. Record the commits and open issues in the repo handover
  and share the handoff in the relevant chat.
- Seek independent review of consequential changes and link the relevant
  commits in the handoff. Resolve correctness objections before building on
  affected code.
- Work inside the modules you own. Post a proposed change to a shared interface
  (book.json shape, engine API, rules schema) before you make it.
- `src/engine` stays pure: no DOM, no browser APIs, deterministic with a seeded RNG.
