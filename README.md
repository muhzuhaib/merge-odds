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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1475 | 1120 | 95% | 2 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1316 | 901 | 89% | 5 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1483 | 910 | 85% | 1 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | LIKELY | 1721 | 734 | 80% | 6 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | LIKELY | 310 | 181 | 71% | 2 days |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1673 | 252 | 65% | 24 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 637 | 336 | 64% | 15 h |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 47 | 5 | 62% | 1 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 384 | 169 | 60% | 35 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 632 | 231 | 54% | 24 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1013 | 363 | 51% | 47 h |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 346 | 99 | 34% | 10 h |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 352 | 79 | 34% | 29 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 419 | 89 | 31% | 3 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 336 | 36 | 18% | 6 days |
| [pallets/flask](https://github.com/pallets/flask) | UNLIKELY | 8 | 0 | 0% | n/a |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 125 | 0 | 0% | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-04, pull requests from the last 90 days.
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
