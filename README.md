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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1370 | 962 | 91% | 5 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1152 | 745 | 89% | 5 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1475 | 944 | 87% | 1 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | LIKELY | 1809 | 904 | 87% | 5 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | LIKELY | 298 | 182 | 71% | 2 days |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1685 | 299 | 68% | 24 h |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 41 | 5 | 62% | 1 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 638 | 323 | 62% | 17 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 376 | 165 | 61% | 35 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 628 | 230 | 52% | 27 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 997 | 349 | 50% | 2 days |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 343 | 99 | 34% | 10 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 429 | 94 | 32% | 3 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 342 | 70 | 31% | 31 h |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 324 | 39 | 20% | 6 days |
| [pallets/flask](https://github.com/pallets/flask) | UNLIKELY | 10 | 0 | 0% | n/a |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 128 | 0 | 0% | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-11-30, pull requests from the last 90 days.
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
