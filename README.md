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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1520 | 1016 | 92% | 7 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1541 | 889 | 82% | 1 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1434 | 830 | 79% | 6 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | MIXED | 390 | 216 | 70% | 2 days |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1708 | 210 | 68% | 25 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 664 | 358 | 67% | 15 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1497 | 398 | 63% | 3 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 688 | 273 | 61% | 24 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 402 | 156 | 54% | 34 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1085 | 367 | 47% | 2 days |
| [encode/httpx](https://github.com/encode/httpx) | UNLIKELY | 114 | 5 | 36% | 1 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 358 | 104 | 34% | 15 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 432 | 93 | 33% | 4 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 366 | 76 | 32% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 381 | 53 | 23% | 5 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 112 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 0 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-22, pull requests from the last 90 days.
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
