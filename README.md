# merge-odds

How do popular Python projects treat pull requests from people outside their team?

Every weekday a scheduled job runs [willitmerge](https://github.com/muhzuhaib/willitmerge) over the
projects in [`repos.txt`](repos.txt), looking at the pull requests of the last 90 days, and keeps the
result in [`data/`](data/), one file per day. Read over time, the files show which projects stay
open to newcomers and which slow down.

## Latest snapshot

<!-- latest:start -->
| Project | Verdict | Outside PRs | Merged | Merge rate | Median time to merge |
|---|---|---:|---:|---:|---:|
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1563 | 1063 | 94% | 2 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1338 | 896 | 89% | 7 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1505 | 913 | 84% | 1 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | LIKELY | 1689 | 289 | 70% | 25 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | MIXED | 330 | 200 | 70% | 2 days |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 626 | 318 | 64% | 16 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1614 | 506 | 63% | 11 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 372 | 156 | 59% | 35 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 639 | 249 | 58% | 23 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1046 | 366 | 51% | 47 h |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 66 | 5 | 50% | 1 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 344 | 102 | 35% | 12 h |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 359 | 80 | 34% | 36 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 393 | 90 | 34% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 353 | 37 | 18% | 7 days |
| [pallets/flask](https://github.com/pallets/flask) | TOO FEW | 4 | 0 | 0% | n/a |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 126 | 0 | 0% | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-09, pull requests from the last 90 days.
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
