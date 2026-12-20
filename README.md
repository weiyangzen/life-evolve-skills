# Life Evolve Skills

Public multilingual skills for evidence-backed maintenance of `life-evolve` repositories.

The repository root contains this README and the `zh/`, `en/`, and `ja/`
language packages.

## Language Packages

Each package implements the same logic in its prompt language.

| Language | Updater | Bridge |
|---|---|---|
| 中文 | `zh/life-evolve-updater` | `zh/life-evolve-bridge` |
| English | `en/life-evolve-updater` | `en/life-evolve-bridge` |
| 日本語 | `ja/life-evolve-updater` | `ja/life-evolve-bridge` |

## Updater

`life-evolve-updater` maintains eight files:

| File | Responsibility |
|---|---|
| `final.md` | Long-horizon personal strategy and current thesis |
| `bridge.md` | Asset-backed routes from strategy to execution |
| `frontier.md` | Frontier opportunities, technology maps, and leverage points |
| `donelist.md` | Evidence-backed shipped work and per-project completion percentages |
| `memory.md` | Life timeline and durable personal facts |
| `soul.md` | Operating principles, values, and decision rules |
| `hobbies.md` | Hobby-to-business optionality |
| `progress.md` | Repository and update-system completion tracking |

Updates preserve factual and logical alignment across languages while using native phrasing.

## Bridge

`life-evolve-bridge` creates or updates `bridge.md`. It converts long-term concepts from `final.md` into executable plans grounded in `donelist.md` assets.

Each plan defines 90-day outputs, weekly actions, acceptance criteria, and kill criteria. Directions without an asset anchor or validation path receive a `downgrade`, `hold`, or `reject` decision.

## Public Boundary

Keep private life histories, raw chats, credentials, private repository scans, and user-specific evidence in private storage and outside this repository.

## License

**MIT + No Claude (`MITNC-1.0`, `LicenseRef-MITNC-1.0`)** — see [`LICENSE`](LICENSE). Excludes Anthropic, PBC, Claude, Claude Code, and associated crawlers/proxies.
