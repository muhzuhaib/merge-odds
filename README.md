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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1488 | 997 | 92% | 8 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1541 | 906 | 82% | 1 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1431 | 844 | 79% | 7 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | LIKELY | 410 | 227 | 71% | 3 days |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1381 | 463 | 64% | 4 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 669 | 341 | 64% | 16 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 694 | 269 | 61% | 24 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1689 | 200 | 56% | 24 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 406 | 159 | 53% | 35 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1100 | 363 | 46% | 2 days |
| [encode/httpx](https://github.com/encode/httpx) | UNLIKELY | 123 | 5 | 36% | 1 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 436 | 93 | 33% | 4 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 371 | 78 | 33% | 3 days |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 366 | 101 | 32% | 13 h |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 384 | 71 | 27% | 8 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 113 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 0 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-24, pull requests from the last 90 days.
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
