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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1613 | 1170 | 95% | 3 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1358 | 887 | 85% | 7 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1519 | 891 | 82% | 1 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | MIXED | 364 | 199 | 70% | 48 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1764 | 253 | 68% | 23 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 634 | 319 | 64% | 18 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1580 | 457 | 61% | 3 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 671 | 258 | 59% | 22 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 390 | 161 | 56% | 33 h |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 82 | 5 | 50% | 1 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1072 | 365 | 48% | 2 days |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 351 | 106 | 36% | 13 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 411 | 95 | 34% | 4 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 372 | 79 | 33% | 2 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 371 | 36 | 18% | 6 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 127 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 0 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-15, pull requests from the last 90 days.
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
