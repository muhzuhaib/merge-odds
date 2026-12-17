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
| [home-assistant/core](https://github.com/home-assistant/core) | LIKELY | 1596 | 1096 | 94% | 4 h |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | LIKELY | 1399 | 889 | 86% | 8 h |
| [python/cpython](https://github.com/python/cpython) | LIKELY | 1546 | 913 | 82% | 1 h |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | LIKELY | 1722 | 253 | 72% | 26 h |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | MIXED | 379 | 198 | 70% | 48 h |
| [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIXED | 656 | 361 | 67% | 13 h |
| [BerriAI/litellm](https://github.com/BerriAI/litellm) | MIXED | 1497 | 437 | 64% | 3 h |
| [pandas-dev/pandas](https://github.com/pandas-dev/pandas) | MIXED | 678 | 267 | 60% | 24 h |
| [numpy/numpy](https://github.com/numpy/numpy) | MIXED | 392 | 163 | 56% | 32 h |
| [encode/httpx](https://github.com/encode/httpx) | MIXED | 91 | 5 | 50% | 1 h |
| [huggingface/transformers](https://github.com/huggingface/transformers) | MIXED | 1089 | 386 | 48% | 2 days |
| [pydantic/pydantic](https://github.com/pydantic/pydantic) | UNLIKELY | 352 | 104 | 35% | 15 h |
| [django/django](https://github.com/django/django) | UNLIKELY | 424 | 94 | 34% | 3 days |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | UNLIKELY | 368 | 77 | 33% | 2 days |
| [pytest-dev/pytest](https://github.com/pytest-dev/pytest) | UNLIKELY | 367 | 36 | 17% | 4 days |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | UNLIKELY | 121 | 0 | 0% | n/a |
| [pallets/flask](https://github.com/pallets/flask) | NO DATA | 0 | 0 | n/a | n/a |
| [psf/requests](https://github.com/psf/requests) | NO DATA | 0 | 0 | n/a | n/a |

Snapshot of 2026-12-17, pull requests from the last 90 days.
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
