# Green DiSC toolkit actions

Composite actions used by the [Green DiSC toolkit](https://github.com/neuroinformatics-unit/greendisc-toolkit) template, which helps research groups and teams gather and organise evidence for [Green DiSC](https://github.com/Cambridge-Sustainable-Computing-Lab/greenDiSC) certification.

> [!WARNING]
> **Experimental:** the Green DiSC toolkit actions' inputs and outputs may change in a minor release; pin them to an exact release (e.g. `@v3.2.0`) rather than `@v3`.

| Action | Purpose |
|---|---|
| [`sync_criteria`](sync_criteria/README.md) | Generate `criteria.yml` from the upstream Green DiSC criteria |
| [`save_record`](save_record/README.md) | Save Green DiSC record issues (Markdown tables) to CSV files on `/save` |
| [`review_cycle`](review_cycle/README.md) | Start a review cycle: milestone and check-ins |
| [`export_evidence`](export_evidence/README.md) | Export an anonymised evidence pack for submission |

## Development

Python tooling uses [uv](https://docs.astral.sh/uv/). From this folder:

```sh
uv run pytest       # tests fetch the upstream criteria into .cache/ on first run
uv run ruff check
uv run ruff format
```

Python versions follow [SPEC 0](https://scientific-python.org/specs/spec-0000/).
