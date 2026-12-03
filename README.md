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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1416 | 1037 | 94% | 3 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1306 | 889 | 89% | 5 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1481 | 919 | 86% | 1 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | LIKELY | 1744 | 779 | 82% | 6 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | LIKELY | 305 | 181 | 71% | 2 days |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1710 | 255 | 64% | 25 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 641 | 323 | 63% | 17 h |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 43 | 5 | 62% | 1 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 385 | 169 | 61% | 35 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1002 | 367 | 52% | 47 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 646 | 232 | 52% | 27 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 342 | 98 | 34% | 8 h |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 348 | 75 | 32% | 29 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 423 | 91 | 31% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 333 | 37 | 19% | 6 days |
| [pallets/flask](https://github.com/pallets/flask) | UNLIKELY | 10 | 0 | 0% | n/a |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 126 | 0 | 0% | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-03, pull requests from the last 90 days.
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
