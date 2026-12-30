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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1382 | 913 | 92% | 15 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1482 | 863 | 80% | 1 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1467 | 837 | 78% | 14 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | LIKELY | 456 | 257 | 72% | 3 days |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1746 | 213 | 62% | 25 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1338 | 372 | 61% | 2 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 697 | 330 | 59% | 16 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 722 | 252 | 58% | 21 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1120 | 359 | 48% | 2 days |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 430 | 159 | 47% | 35 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 385 | 103 | 31% | 13 h |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 401 | 79 | 30% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 452 | 83 | 26% | 8 days |
| [django/django](https://github.com/django/django) | UNLIKELY | 477 | 89 | 26% | 4 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 126 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 0 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-30, pull requests from the last 90 days. Not measured this time: 1 (details in the data file).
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
