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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1595 | 1135 | 93% | 5 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1546 | 913 | 83% | 1 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1404 | 864 | 82% | 6 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | MIXED | 381 | 198 | 69% | 48 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1729 | 245 | 69% | 29 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 662 | 365 | 68% | 13 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1508 | 462 | 66% | 3 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 681 | 270 | 60% | 24 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 393 | 165 | 57% | 32 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1089 | 377 | 48% | 2 days |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 95 | 5 | 46% | 1 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 353 | 104 | 35% | 15 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 428 | 96 | 34% | 3 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 368 | 80 | 34% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 371 | 38 | 18% | 4 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 124 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 0 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-18, pull requests from the last 90 days.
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
