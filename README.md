# wiki-mcp (WCP)

**Gateway to public knowledge.** A lean Model Context Protocol (MCP) gateway and protocol (**WCP — Wiki Context Protocol**) helping agents and automated systems interact cleanly, politely, and reliably with Wikimedia wikis (Wikipedia, Wikidata, Wikimedia Commons) and other public wikis (MediaWiki, Wikidot, DokuWiki, and Markdown/Naiad vaults).

## Scope

This repository is intentionally kept **lean**:
- **Protocol specification & tool/resource contract** — see [`docs/WCP_API.md`](docs/WCP_API.md)
- **Reference MCP gateway & polite backend adapters** — Wikimedia REST/Action/SPARQL APIs (with `maxlag`, `robots.txt` / `Crawl-Delay`, and `If-Match` / `basetimestamp` concurrency guards), plus local/archived Naiad and OpenZIM backends.

## Companion Repositories

- **[`metasj/wiki-catalog`](https://github.com/metasj/wiki-catalog)** — Standalone 3-shard catalog of 116k+ public wikis & collaborative knowledge projects (licenses, endangered rescue scoring, live engagement probes) and archive-first multi-format importers.
- **[`metasj/naiad`](https://github.com/metasj/naiad)** — Minimal Markdown/SQLite wiki engine (`Light`, `Spring`, `Stream`, `Rapids`) and [`FORMAT.md`](https://github.com/metasj/naiad/blob/main/FORMAT.md).
