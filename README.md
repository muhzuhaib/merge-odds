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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1369 | 975 | 91% | 4 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1309 | 885 | 89% | 5 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1472 | 925 | 86% | 1 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | LIKELY | 1788 | 850 | 86% | 6 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | LIKELY | 300 | 182 | 71% | 2 days |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1700 | 273 | 65% | 24 h |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 43 | 5 | 62% | 1 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 640 | 319 | 61% | 17 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 383 | 170 | 61% | 34 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 999 | 363 | 52% | 2 days |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 633 | 231 | 52% | 29 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 339 | 98 | 34% | 8 h |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 347 | 73 | 32% | 28 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 432 | 93 | 31% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 327 | 38 | 20% | 6 days |
| [pallets/flask](https://github.com/pallets/flask) | UNLIKELY | 10 | 0 | 0% | n/a |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 127 | 0 | 0% | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-02, pull requests from the last 90 days.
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
