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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1614 | 1146 | 94% | 3 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1362 | 889 | 86% | 8 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1531 | 887 | 82% | 1 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | MIXED | 372 | 199 | 70% | 48 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 664 | 362 | 68% | 13 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | MIXED | 1753 | 248 | 67% | 23 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1528 | 460 | 63% | 3 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 672 | 261 | 59% | 23 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 391 | 162 | 56% | 34 h |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 84 | 5 | 50% | 1 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1079 | 373 | 48% | 2 days |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 351 | 105 | 35% | 13 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 416 | 96 | 34% | 4 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 371 | 79 | 33% | 2 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 368 | 34 | 16% | 5 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 123 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 0 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-16, pull requests from the last 90 days.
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
