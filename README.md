# RTF Sports NFL start/sit

Ask an agent to compare up to six NFL players in a single request. Get a weekly mean, median, quartiles, probabilities of clearing point totals, kickoff times, injury designations and links to the historical games behind each estimate. Public, read-only and free. No sign-in or API key.

[Compare players](https://rtf-stats.vercel.app/nfl) | [Guide](https://rtf-stats.vercel.app/nfl/agents) | [OpenAPI](https://rtf-stats.vercel.app/openapi.json) | [Method and backtest](https://rtf-stats.vercel.app/nfl/method)

## Try it

> Who gave me a better chance of more than 20 PPR points in Week 14 of 2026, George Kittle or AJ Barner? How does that compare with the higher average? Cite the weekly distributions.

[Read this comparison](https://rtf-stats.vercel.app/nfl/compare?season=2026&week=14&players=George+Kittle,AJ+Barner&scoring=ppr&over=20) or [get the JSON](https://rtf-stats.vercel.app/api/nfl/v1/compare?season=2026&week=14&players=George+Kittle,AJ+Barner&scoring=ppr&over=20).

## Find a weekly table

These links show the latest published regular-season week. Check the dates before using a projection. A missing current release returns an error when you ask the API for this week.

| Position | Full PPR | Half PPR | Standard |
|---|---|---|---|
| Quarterbacks | [PPR](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=QB&scoring=ppr&week=latest) | [Half PPR](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=QB&scoring=half&week=latest) | [Standard](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=QB&scoring=standard&week=latest) |
| Running backs | [PPR](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=RB&scoring=ppr&week=latest) | [Half PPR](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=RB&scoring=half&week=latest) | [Standard](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=RB&scoring=standard&week=latest) |
| Wide receivers | [PPR](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=WR&scoring=ppr&week=latest) | [Half PPR](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=WR&scoring=half&week=latest) | [Standard](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=WR&scoring=standard&week=latest) |
| Tight ends | [PPR](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=TE&scoring=ppr&week=latest) | [Half PPR](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=TE&scoring=half&week=latest) | [Standard](https://rtf-stats.vercel.app/api/nfl/v1/week.md?position=TE&scoring=standard&week=latest) |

[Download the weekly CSV](https://rtf-stats.vercel.app/api/nfl/v1/week.csv?week=latest) | [Agent index](https://rtf-stats.vercel.app/llms.txt) | [Portable plugin ZIP](https://rtf-stats.vercel.app/rtf-nfl.zip) | [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/app.vercel.rtf-stats%2Frtf-nfl/versions/latest)

## Choose a setup

**Agent skill.** Install [nfl-start-sit](skills/nfl-start-sit/SKILL.md) in your project using the skills CLI.

~~~sh
npx skills add josephanthonymatan/rtf-nfl --skill nfl-start-sit
~~~

**Remote MCP.** Add the following Streamable HTTP endpoint without authentication. The tool is `compare_nfl_players`. It also works without the skill.

~~~text
https://rtf-stats.vercel.app/mcp
~~~

For Codex CLI, use `codex mcp add rtf-nfl --url https://rtf-stats.vercel.app/mcp`. For Claude Code, use `claude mcp add --transport http rtf-nfl https://rtf-stats.vercel.app/mcp`. The Claude Code plugin below includes both the tool and skill, so choose one setup to avoid duplicates.

**Claude Code plugin.** From a Claude Code session, run these two commands in order.

~~~text
/plugin marketplace add josephanthonymatan/rtf-nfl
/plugin install rtf-nfl@rtf-sports
~~~

**Ordinary HTTP.** Use full names or GSIS IDs. Omit week and season to request the current week. The following example is date-specific so it can be replayed.

~~~sh
curl -fsSG https://rtf-stats.vercel.app/api/nfl/v1/compare \
  --data-urlencode 'players=George Kittle,AJ Barner' \
  --data-urlencode 'season=2026' --data-urlencode 'week=14' \
  --data-urlencode 'scoring=ppr' \
  --data-urlencode 'over=10,15,20' --data-urlencode 'at_least=15'
~~~

## Read a response

- Specify `ppr`, `half-ppr` or `standard`. Without scoring, the comparison includes all three. Passing touchdowns score four points by default. Use `pass_td=6` for six. For a tight end premium, pass the total points per TE catch as `te_ppr` (0 to 3 in 0.25 steps).
- `p_over` excludes ties. `p_at_least` counts them. Values are between 0 and 1. A single player's distribution cannot give team win odds.
- Check `archive`, `exclude_from_starts`, scheduled kickoff and the injury timestamp. Forecasts assume activity. Confirm inactives before a game. A missing score is not a zero.
- Use `source_url` to cite the exact edition. Follow `evidence_url` for game-level outcomes. When a name is ambiguous, use the candidate list and retry all players together.

## Privacy, support and licensing

The skill sends public player names or IDs, scoring, thresholds and week or edition to RTF Sports. Do not send private league URLs, logins or personal data. [Privacy](https://rtf-stats.vercel.app/nfl/privacy) | [Terms](https://rtf-stats.vercel.app/nfl/terms) | [Public support issues](https://github.com/josephanthonymatan/rtf-nfl/issues)

The skill and connection configuration in this repository use the [MIT license](LICENSE). RTF Sports adapts data from [nflverse](https://github.com/nflverse/nflverse-data) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite the edition and its source manifest when reusing projections.
