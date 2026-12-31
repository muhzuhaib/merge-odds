# merge-odds

How do popular Python projects treat pull requests from people outside their team?

Every weekday, with no end date, a scheduled job runs [willitmerge](https://github.com/muhzuhaib/willitmerge) over the
projects in [`repos.txt`](repos.txt), looking at the pull requests of the last 90 days, and keeps the
result in [`snapshots/`](snapshots/), one file per day. Read over time, the files show which projects stay
open to newcomers and which slow down.

## Latest snapshot

<!-- latest:start -->
| Project | Verdict | Outside PRs | Merged | Merge rate | Median time to merge |
|---|---|---:|---:|---:|---:|
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1355 | 987 | 94% | 14 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1473 | 874 | 79% | 14 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1474 | 833 | 79% | 1 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | LIKELY | 1796 | 241 | 75% | 25 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | LIKELY | 451 | 256 | 73% | 3 days |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1347 | 426 | 66% | 4 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 700 | 325 | 59% | 15 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 727 | 253 | 58% | 22 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1123 | 366 | 48% | 2 days |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 430 | 162 | 47% | 32 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 391 | 102 | 30% | 14 h |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 400 | 78 | 30% | 3 days |
| [django/django](https://github.com/django/django) | UNLIKELY | 483 | 89 | 26% | 4 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 457 | 82 | 25% | 8 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 125 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 1 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-31, pull requests from the last 90 days. Not measured this time: 1 (details in the data file).
<!-- latest:end -->

**Outside PRs** are pull requests from authors who are not members, owners or collaborators.
**Merge rate** is merged outside PRs divided by outside PRs that were merged or closed.
**Verdict** is willitmerge's reading of that evidence; NO DATA means too few outside PRs to say.

## Run it yourself

```bash
pip install willitmerge pytest
python -m pytest -q
GITHUB_TOKEN=<your token> python snapshot.py
```

To follow another project, add one line to `repos.txt`.

## License

MIT
