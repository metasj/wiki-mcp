# WCP (`wiki-mcp`) — Draft API & Protocol Surface

A lean, engine-agnostic MCP surface for agents reading, verifying, and responsibly improving Wikimedia and other public wikis across three pluggable backends:
1. **Live Wikimedia / MediaWiki backend** (REST v1 + Action API + SPARQL/Wikidata + `maxlag=5` + polite rate limits)
2. **Local / Archived backend** ([`naiad`](https://github.com/metasj/naiad) SQLite/FTS5 vaults, Kiwix `.zim`, or local Markdown vaults)
3. **Catalog & Policy Router** (reads [`metasj/wiki-catalog`](https://github.com/metasj/wiki-catalog) shards for canonical wiki resolution, license tier, and healthiest engagement channel)

---

## 1. Tools

### Discovery & Policy (`wcp.catalog.*`)
- `wiki_resolve(query, tier_filter?)` — Resolve canonical `wiki_id` (de-duplicating superseded forks), license tier (`1|2|3`), known archive mirrors, and preferred engagement mode.
- `wiki_policy(wiki_id)` — Return `robots.txt`, `Crawl-Delay`, `agents.md`/`llms.txt` (if present), `maxlag`, AI-bot directives, and SPDX license.
- `wiki_catalog_search(q, tier?, farm?, language?, endangered_min?, limit?)` — FTS5 search over the companion `wiki-catalog` index.

### Reading & Graph (`wcp.read.*`)
- `page_search(wiki_id, query, namespace?, limit?)` — Full-text and title search (CirrusSearch / REST `/search/page` / Naiad FTS5 / ZIM).
- `page_brief(wiki_id, title)` — Token-efficient 4-line summary (`title`, lead, last modified UTC, `source` URL & license; aligns with Naiad `?brief` and Wikimedia REST `/page/summary`).
- `page_get(wiki_id, title, format?, rev_id?, section?)` — Fetch page in `markdown | wikitext | html | structured` plus `etag`/`rev_id` and normalized frontmatter/citations.
- `page_links(wiki_id, title, direction, limit?)` — Traverse `outlinks | backlinks | redlinks | categories`.
- `page_history(wiki_id, title, limit?, from_rev?, to_rev?)` — Revision metadata and clean unified diffs.

### Structured Knowledge & Media (`wcp.data.*`, `wcp.media.*`)
- `entity_get(endpoint, qid, languages?)` — Fetch normalized Wikidata / Wikibase Cloud labels, descriptions, claims, and sitelinks.
- `entity_query(endpoint, sparql, limit?)` — Guarded SPARQL execution with timeout caps and label hydration.
- `media_search(query, sources?, tier_filter?, license_allowlist?)` — License-hygienic search across Wikimedia Commons, NC Commons, and Openverse (strictly excluding `-ND` in Tier 1/2).
- `media_info(source, file_id)` — Dimensions, MIME, SHA-256, author, attribution string, SPDX license, structured depicts, and URL.

### Safe Editing & Discussion (`wcp.edit.*`)
- `edit_preview(wiki_id, title, new_content, base_rev_id)` — Dry-run diff + lint/citation/template checks with zero writes.
- `edit_propose(wiki_id, title, base_rev_id, edits, summary, sources[])` — Human-reviewable draft or suggestion (Naiad Web Annotation `motivation: editing`, Talk-page proposal, or sandbox draft).
- `edit_apply(wiki_id, title, base_rev_id, content, summary, minor?, bot?)` — Optimistic-concurrency write (`If-Match` / `basetimestamp`, CSRF handling, `assert=bot`, `maxlag=5`); refuses blind overwrites (`409`).
- `discussion_list(wiki_id, title)` / `discussion_post(wiki_id, title, thread_id?, comment)` — Talk page / W3C Web Annotation threads.

### Quality Assurance & Patrol (`wcp.qa.*`)
- `recent_changes(wiki_id, since?, namespace?, type?, limit?)` — Stream recent edits for monitoring and incremental sync.
- `citation_check(wiki_id, title)` — Audit references (`<ref>` / Pandoc `[@src, loc]`) for link rot and Wayback archival status.
- `translate_align(source_wiki, title, target_lang)` — Compare cross-language coverage via Wikidata sitelinks.

---

## 2. MCP Resources (Aligned with Naiad Single-Letter Addresses)

- `wcp://<wiki_id>/w/<title>` — Page content
- `wcp://<wiki_id>/t/<tag>` — Tag / category members
- `wcp://<wiki_id>/d/<collection>/<item>` — Structured entity or source (`d/wikidata/Q42`, `d/source/<slug>`)
- `wcp://<wiki_id>/s/policy` — Effective engagement policy & license metadata

## 3. MCP Prompts

- `cite-verify` — Verify unsourced or rotting citations against primary sources and Wayback snapshots.
- `stub-expand-from-interwiki` — Draft sourced expansions from higher-coverage language editions via Wikidata QIDs.
- `copyedit-safe` — Minimal diff preserving unknown templates, frontmatter, and house style.
