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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1567 | 1073 | 95% | 2 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1511 | 919 | 84% | 1 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1334 | 895 | 84% | 7 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | LIKELY | 1701 | 292 | 71% | 24 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | MIXED | 346 | 203 | 69% | 2 days |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 635 | 318 | 64% | 17 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1589 | 517 | 63% | 5 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 374 | 158 | 59% | 34 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 642 | 249 | 58% | 22 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1067 | 374 | 50% | 2 days |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 71 | 5 | 50% | 1 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 346 | 103 | 35% | 11 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 393 | 93 | 35% | 3 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 360 | 81 | 34% | 37 h |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 365 | 37 | 18% | 7 days |
| [pallets/flask](https://github.com/pallets/flask) | TOO FEW | 1 | 0 | 0% | n/a |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 127 | 0 | 0% | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-11, pull requests from the last 90 days.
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
