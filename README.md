# 🚀 Exercise Tracker

A small Python project that turns a plain English sentence such as "ran 5k" into rows of a Google Sheet. [Nutritionix][nutritionix-docs] finds the exercise, its duration and the calories, and [Sheety][sheety-docs] writes one row per exercise. It is the Day 38 assignment of Udemy's "100 Days of Code: The Complete Python Pro Bootcamp", written for course participants who want readable, runnable code and for visitors who want an idea.

## 📚 Table of Contents

- [Overview](#-overview)
- [Requirements](#-requirements)
- [Setup](#-setup)
- [Run](#-run)
- [Tests](#-tests)
- [License](#-license)
- [Links](#-links)
- [Appendix: Project documents](#-appendix-project-documents)

## 🧭 Overview

The project follows the steps of the assignment:

1. send the sentence to the Nutritionix natural language exercise endpoint (`get_exercises`),
2. post one row per exercise to the Sheety endpoint, with the current date and time and the exercise name in title case (`add_workout_row`),
3. authenticate the Sheety request with a bearer token or with basic authentication,
4. read every key, token and endpoint from environment variables.

| Part | What it is for |
| --- | --- |
| `src/exercise_tracker/` | The package. `constants.py` holds every constant; the layers `domain`, `application`, `infrastructure` and `presentation` follow Clean Architecture |
| `tests/` | The pytest tests; none of them reaches an external host |
| `docs/` | The plan, the reviews, the screenshots (`docs/images/`) and the wiki sources (`docs/wiki/`, in English, Danish and Bahasa Malaysia) |
| `pyproject.toml` | Project configuration: pytest, ruff, mypy |
| `Doxyfile` | Configuration of the Doxygen source documentation |
| `framework/` | The SQA and QC framework, a git submodule that the project documents follow |
| `.editorconfig` | The editor settings of the framework baseline |
| `.env.example` | Placeholders for the git host tokens that the framework scripts read; the program never reads it or any `.env` file |

No key, token or endpoint is in the source. They are read from the process environment; the project does not read a `.env` file.

## 📋 Requirements

- Python 3.13 or later, to run the code and the tests.
- No runtime dependency: HTTP calls use the standard library (decision [ADR-0001][ADR-0001]).
- `pytest`, `pytest-cov`, `ruff`, `mypy` and `pyyaml` for development; they are installed with the `dev` extra.
- An application id and API key for the natural language exercise endpoint of the course service (`https://app.100daysofpython.dev/v1/nutrition/natural/exercise`, which has the same answer as [Nutritionix][nutritionix-docs]), and a Google Sheet with a [Sheety][sheety-docs] endpoint, to send real requests. The sheet is named `workouts` and has the columns Date, Time, Exercise, Duration and Calories, so that Sheety expects the row inside `workout`.
- [Doxygen][doxygen] 1.9 or later, only if you want to build the source documentation.

## 🛠️ Setup

Create and use a local virtual environment named `.venv`, then upgrade `pip` and install the project with its development tools.

On Linux and macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

On Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

Leave the environment with `deactivate`. The folder `.venv` is ignored by git.

Put your keys in the environment of your shell. Never write them in a file that you commit.

| Variable | Meaning |
| --- | --- |
| `APP_ID` | Nutritionix application id |
| `API_KEY` | Nutritionix API key |
| `SHEET_ENDPOINT` | Sheety endpoint of the sheet, for example `https://api.sheety.co/<id>/<project>/workouts` |
| `TOKEN` | Sheety bearer token (used when set) |
| `USERNAME`, `PASSWORD` | Sheety basic authentication (used when `TOKEN` is not set) |

```bash
export APP_ID="your-app-id"
export API_KEY="your-api-key"
export SHEET_ENDPOINT="https://api.sheety.co/<id>/<project>/workouts"
export TOKEN="your-sheety-bearer-token"
```

In PowerShell use `$env:APP_ID = "your-app-id"` and so on. Keep your own keys in a personal `.env` file that git ignores, and load it into the shell yourself, for example `set -a; source .env; set +a` in bash. Beware that on Windows the system already sets `USERNAME`; it is only used when `PASSWORD` is set too and `TOKEN` is not.

## ▶️ Run

Give one kind of exercise per query, at most 50 characters, as the assignment advises: "ran 5k" and "cycled for 20 minutes" are two queries, and so two sets of rows. Add `--dry-run` before the command name to print the requests, with the secrets hidden, and send nothing. Remove it to send the requests.

| Step of the assignment | Command | Python function |
| --- | --- | --- |
| 1. Ask Nutritionix and add a row per exercise to the sheet | `python -m exercise_tracker log "ran 5k"` | `get_exercises`, `add_workout_row` |
| Try it without sending anything | `python -m exercise_tracker --dry-run log "ran 5k"` | |

The command `exercises "ran 5k"` only asks Nutritionix and prints the exercises; the sheet is not touched. The installed program is also available as `exercise-tracker`. The date is `dd/mm/YYYY` and the time `HH:MM:SS`, both from the clock of your computer. In dry-run mode the answer of Nutritionix is a built-in sample, so you can see both requests without an account.

| Exit code | Meaning |
| --- | --- |
| 0 | Every request was accepted (or the dry run finished) |
| 1 | An API refused the request |
| 2 | Invalid input or a missing environment variable; nothing was sent |
| 3 | An API could not be reached |

The functions can be used from Python as well: `from exercise_tracker import get_exercises, add_workout_row, log_workout`. The [wiki][wiki] shows an example.

![The log command in dry-run mode][shot-log]

![The exercises command in dry-run mode][shot-exercises]

## 🧪 Tests

With the virtual environment active:

```bash
python -m pytest
```

Add `--cov` for the coverage report. Run these quality checks before a pull request:

```bash
python -m ruff check .
python -m ruff format --check .
python -m mypy --strict src tests
```

Build the source documentation with `doxygen Doxyfile`; the result is in `doxygen/html/index.html`.

![The test run][shot-tests]

## 📄 License

The project is licensed under the GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later); see the [LICENSE][license] file.

## 🔗 Links

- [Repository][repository]
- [Documentation][documentation]
- [Issue tracker][issues]
- [Nutritionix API documentation][nutritionix-docs]
- [Sheety documentation][sheety-docs]

## 📎 Appendix: Project documents

The documents a newcomer needs, in reading order.

| Document | What it tells you |
| --- | --- |
| [Business Case][BC-001] | Why the project exists, its scope and success criteria |
| [Stakeholder Analysis][SA-001] | Who is involved; the stakeholder IDs used for owners and reviewers |
| [Project Plan][PP-001] | The gateways and their schedule |
| [Milestones][milestones] | One document per gateway: Go/No-Go criteria and tasks |
| [Decisions][adr] | Why there is no runtime dependency and why there are no use cases |
| [Artifact registry][registry] | Where each artifact type lives, the next version, the PO language and domain |
| [Traceability matrix][TM-001] | How the artifacts link and when each was last reviewed |

### CI secrets

The workflow `.gitea/workflows/ci.yml` runs the tests; the scoped CI of the git host checks the workflow files and that new comments are English (settings: `.english-comments-exclude` and `.english-comments-words`). They need no secret of the project. The project has no workflow of its own that publishes the wiki: the pages in `docs/wiki/` are published by the shared workflows of the git host. Enable the wiki in the repository settings.

---

[repository]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/038-nutritionix
[documentation]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/038-nutritionix/wiki
[wiki]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/038-nutritionix/wiki
[shot-log]: ./docs/images/log-dry-run.png
[shot-exercises]: ./docs/images/exercises-dry-run.png
[shot-tests]: ./docs/images/tests.png
[issues]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/038-nutritionix/issues
[nutritionix-docs]: https://docx.syndigo.com/developers/docs/natural-language-for-exercise
[sheety-docs]: https://sheety.co/docs
[doxygen]: https://www.doxygen.nl/
[license]: ./LICENSE
[BC-001]: ./docs/business-case.md
[SA-001]: ./docs/stakeholder-analysis.md
[PP-001]: ./docs/project-plan.md
[milestones]: ./docs/milestones/
[adr]: ./docs/adr/
[ADR-0001]: ./docs/adr/adr-0001-urllib-no-runtime-dependency.md
[registry]: ./docs/artifact-registry.md
[TM-001]: ./docs/sqa/traceability-matrix.md
