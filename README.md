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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1544 | 1098 | 94% | 2 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1336 | 882 | 89% | 5 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1499 | 901 | 85% | 1 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | LIKELY | 321 | 188 | 72% | 2 days |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | LIKELY | 1695 | 611 | 71% | 10 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1713 | 253 | 65% | 27 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 617 | 322 | 65% | 15 h |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 56 | 5 | 62% | 1 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 370 | 160 | 60% | 34 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 632 | 242 | 58% | 24 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1038 | 363 | 51% | 47 h |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 352 | 81 | 35% | 36 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 349 | 100 | 34% | 11 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 407 | 87 | 31% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 345 | 35 | 18% | 7 days |
| [pallets/flask](https://github.com/pallets/flask) | UNLIKELY | 6 | 0 | 0% | n/a |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 125 | 0 | 0% | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-07, pull requests from the last 90 days.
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
