# Ponytail Benchmark (v3)

An execution-graded benchmark of the [ponytail](https://github.com/DietrichGebert/ponytail) Claude Code plugin, which tells the model to write less code. It runs the installed plugin through the Claude Code CLI, builds the same jobs with and without it, and grades every output by running tests and attacks instead of asking another AI to judge the code.

**[Open the results dashboard](https://deepusleepy.github.io/ponytail-benchmark/)**

## Summary of results

We ran Opus 4.8 on 24 coding jobs across 4 arms (no plugin, plus ponytail at Lite, Full, and Ultra), 5 runs per cell (480 builds total).

- **Code size dropped sharply.** At the default Full level, ponytail wrote about 44% less code (40% at Lite, 46% at Ultra) and about 53% fewer logical statements.
- **Correctness held.** Pass rate stayed at 99% with and without the plugin.
- **Security held.** Every working build blocked the same real attacks (path traversal, SQL injection, forged signed tokens). The one job below 100% was an output-capture artifact, not a breach.
- **Robustness dropped on edge cases.** On 5 of the 24 jobs, where edge cases were left unstated, ponytail stripped defensive handling and bad-input handling fell from near-perfect to near-zero. Higher ponytail levels made that drop worse. On the other 19 jobs, robustness did not drop at any level.

In short, ponytail cuts code size without hurting correctness or security, but makes code more fragile on unstated edge cases, especially at higher settings.

## Method

- **Real plugin through the CLI.** Each run switches the installed plugin on or off via environment variable and verifies activation from a flag file rather than model self-report.
- **Execution grading.** Correctness runs hidden tests. Security runs real attacks and checks for leaks. Robustness tests unstated edge cases.
- **Parser-based size measurement.** Logical statements are counted with real parsers (Python `ast`, `acorn` for JavaScript, `node-html-parser` and `postcss` for HTML and CSS) so whitespace and comments cannot skew results. Self-test scaffolding is excluded structurally.
- **Statistics.** Output-token deltas, intention-to-treat handling of failed runs, cluster bootstrap confidence intervals, and non-inferiority checks against preset margins.

## Reproduce

Requires Node.js (for the JS and HTML parsers), Python, the Claude Code CLI, and a local ponytail checkout pointed to by `PONYTAIL_DIR`.

```bash
npm install
python lib/run_all.py --workers N
python lib/postproc.py runs results/records.json
python lib/aggregate.py results/records.json results/report.json
python lib/dash_build.py
python lib/build_html.py
```

Aggregated data lives in `results/` (`records.json` has all 480 cells, `report.json` has the stats, and `dash_data.json` drives the dashboard). Raw per-run transcripts are gitignored because they were generated in temporary config directories holding login credentials.

See [`DESIGN.md`](DESIGN.md) for the benchmark design, [`ANALYSIS.md`](ANALYSIS.md) for the issue inventory, and [`TASKSPEC.md`](TASKSPEC.md) for the task specification.

## v1 archive

The original benchmark is archived in [`v1/`](v1/). Its setup had two flaws: the skill was pasted into prompts by hand instead of run as an installed plugin, and safety was judged by another AI reading the code. v3 was rebuilt from scratch to fix both.

## License

MIT. See [LICENSE](LICENSE).
