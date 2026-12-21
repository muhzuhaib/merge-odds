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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1535 | 1025 | 93% | 6 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1552 | 899 | 82% | 2 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1419 | 835 | 80% | 7 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | LIKELY | 1742 | 227 | 70% | 31 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | MIXED | 388 | 197 | 69% | 2 days |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1510 | 444 | 67% | 3 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 656 | 357 | 67% | 14 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 683 | 271 | 61% | 24 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 399 | 159 | 55% | 35 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1081 | 368 | 47% | 2 days |
| [encode/httpx](https://github.com/encode/httpx) | UNLIKELY | 109 | 5 | 36% | 1 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 357 | 105 | 34% | 15 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 432 | 95 | 34% | 4 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 364 | 77 | 33% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 380 | 45 | 20% | 4 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 119 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 0 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-21, pull requests from the last 90 days.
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
