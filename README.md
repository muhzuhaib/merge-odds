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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1430 | 945 | 92% | 13 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1507 | 886 | 81% | 1 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1467 | 835 | 79% | 9 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | LIKELY | 437 | 244 | 71% | 3 days |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1299 | 372 | 63% | 3 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 697 | 334 | 60% | 16 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 714 | 256 | 59% | 21 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1748 | 182 | 52% | 22 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 421 | 157 | 51% | 35 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1119 | 359 | 47% | 2 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 398 | 79 | 32% | 3 days |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 382 | 103 | 31% | 13 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 460 | 86 | 30% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 437 | 80 | 26% | 8 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 127 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 0 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-29, pull requests from the last 90 days. Not measured this time: 1 (details in the data file).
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
