# Architecture: Layered Architecture with MVC

FixIt Campus is a Django 6.0 web application (Python 3.14, SQLite, Django templates + Bootstrap). This page explains how the code is organised and which parts may talk to which.

## Chosen pattern

**Layered Architecture with three layers (Presentation, Application, Storage), and MVC inside the Presentation layer.**
The two outside systems (IUB Records and the Message Delivery Service) sit in the Storage layer behind small interfaces, so each one can be replaced without touching the business rules.

Django uses its own names: **Template = MVC View**, **Django View = MVC Controller**, **Model = MVC Model**. The table below uses the MVC names and shows the Django name next to them.

| Layer | MVC role | Django part | Files | What it is in one line |
|---|---|---|---|---|
| **Presentation** | View | Template | `templates/` | What the user sees (HTML + Bootstrap) |
| **Presentation** | Controller | Django view, URL config, form | `views.py`, `urls.py`, `forms.py` | Receives the request, checks the input, calls one service, chooses the page |
| **Application** | Model (rules part) | plain Python functions | `services.py` | All business rules and use-case steps |
| **Storage** | Model (data part) | Django model | `models.py`, `migrations/` | Tables and relations in SQLite |
| **Storage** | Model (outside systems) | plain Python classes | `delivery.py` (OTP sender), `records.py` (IUB Records client) | Talks to the outside world |
| **Shared** | none | plain Python module | `constants.py` | Roles, statuses, limits (no logic) |

## Responsibilities

| Component | What it does | What it must NOT do |
|---|---|---|
| `templates/` | Shows the data it is given. Only simple display logic (`if`, `for`). | Business rules, database queries, calculating statuses or dates. |
| `urls.py` | Maps a URL to a view. | Any logic. |
| `views.py` | Reads the request. Checks that the user is logged in and has the right role for the page. Calls a form, then **one** service function. Chooses the template or redirect. Shows messages. | Use `.objects`, `.save()` or any query. Import `models.py`, `delivery.py` or `records.py`. Contain business rules (for example "48 hours" or "3 attempts"). |
| `forms.py` | Checks the **shape** of the input: required fields, length, ID pattern, photo type and size. | Touch the database. Call services or outside systems. Decide business questions such as "is this ID in IUB Records?". |
| `services.py` | Holds every business rule: registration and OTP rules, complaint status changes, who may do what, duplicate detection, overdue marking, creating notifications, reports. Receives the OTP sender and the records client as arguments or from settings. | Use `request`, session, HTML or templates. Call an outside system directly (always through `delivery.py` / `records.py`). Hard-code numbers (use `constants.py`). |
| `models.py` | Describes tables, fields and relations. Small helpers about one row (for example `is_expired()`). | Run a use case or a business flow. Call outside systems. Import services, views or forms. |
| `delivery.py` | Defines `OtpSender` (the interface) and its implementations: `ConsoleOtpSender` (development), `HttpOtpSender` (real service). Knows **how** to send a message. | Know about users, complaints or OTP rules (expiry, attempts). Touch the database. Decide **whether** to send. |
| `records.py` | Defines `RecordsClient` (the interface) and its implementations. Returns a `UniversityMember` (ID number, name, role, email, mobile) or `None`. A `UniversityMember` with an empty name is rejected. | Create users. Send OTPs. Decide whether registration is allowed. |
| `constants.py` | Gives names to fixed values: roles, statuses, OTP length and validity, attempt limits. | Contain logic. Import any other project file. Hold secrets. |
| `settings.py` (project) | Chooses the implementations: `FIXIT_OTP_SENDER`, `FIXIT_RECORDS_CLIENT`. Database and secrets (from environment variables). | Contain business rules. |
| `management/commands/` | Command-line entry point for the overdue check (run by the operating system scheduler). Works like a view: calls one service. | Contain the overdue rule itself. |
| `tests/` | Tests each layer alone, using fake sender and fake records client. | Call the real outside systems. |

### Example: Register with OTP

1. `views.register` reads the form. `forms.RegisterForm` checks the ID pattern and the password length.
2. The view calls `services.start_registration(university_id, password)`.
3. The service asks `records.get_records_client().find_person(university_id)`. If the result is `None`, it raises a clear error.
4. The service creates a pending user and an OTP row through `models.py`, then calls `delivery.get_otp_sender().send(recipient, code)`.
5. The view shows the "enter your OTP" page. The user submits the code.
6. The view calls `services.verify_registration_otp(...)`. The service applies the rules (5 minutes, 3 wrong attempts, new OTP cancels the old one) and activates the account.

### How replacing an outside system works

```python
# delivery.py (Storage layer)
from abc import ABC, abstractmethod

class OtpSender(ABC):
    @abstractmethod
    def send(self, recipient: str, code: str) -> None:
        """Send one OTP code to one recipient."""

class ConsoleOtpSender(OtpSender):
    def send(self, recipient, code):
        print(f"OTP for {recipient}: {code}")   # development only
```

```python
# tests/fakes.py
from campus.delivery import OtpSender

class FakeOtpSender(OtpSender):
    sent = []                                    # test can look at what was "sent"
    def send(self, recipient, code):
        FakeOtpSender.sent.append((recipient, code))
```

To switch from the console sender to the real service, change **one line** in `settings.py`
(`FIXIT_OTP_SENDER = "campus.delivery.HttpOtpSender"`). `services.py` does not change.
The same idea applies to `RecordsClient`.

## Why this pattern

- **Strong cohesion.** Each file has one job and one reason to change. If the page design changes, only templates change. If the OTP rule changes from 5 to 10 minutes, only `constants.py` changes. If the message service changes, only `delivery.py` changes.
- **Loose coupling.** Views know only the names of service functions. Services know only the *interfaces* `OtpSender` and `RecordsClient`, not the real services behind them. Models know nobody above them. Because of this, a change in one place does not spread to the others.
- **Testability.** Business rules live in plain functions, so `services.py` is tested with Django `TestCase` and the fake sender and fake records client: no network, no real SMS, fast and repeatable. Views are tested with the Django test client. Forms are tested with plain data.
- **Replaceability.** The OTP sender and IUB Records are behind interfaces and chosen in `settings.py`. We can start with the console sender and a fake records client, and plug in the real ones later without editing the business rules.
- **Easy to explain.** Three layers and one rule ("call downwards only") are easy for a team of four new Django developers to remember and to defend in a viva.

Compared with "everything in views.py", this pattern keeps rules in one findable place instead of copying them into many views.

## Trade-off

**More files and more "pass-through" code.** Even a simple page (for example, list my complaints) needs a view, a service function and a model query, where a Django generic view could do it in three lines. Django shortcuts such as `ModelForm`, generic class-based views and the Django admin go straight from the page to the database and skip the Application layer, so we choose **not** to use them for business actions. This makes the first features slower to write and more repetitive for beginners. We accept this cost because the rules stay in one place and stay testable. The layer rule is also only a team agreement, so we add a small test that checks it (see below).

## Package structure

![FixIt Campus package diagram](https://github.com/aalzubair/fixit-campus/blob/main/docs/architecture/fixit_package_diagram.png?raw=true)
*Figure 1. UML package diagram. Dashed arrows are dependencies ("uses"). They point downwards only; `constants.py` is the one shared file.*

<details>
<summary>PlantUML source of Figure 1</summary>

```plantuml
@startuml fixit_package_diagram
' FixIt Campus - UML package diagram (layered architecture, MVC inside Presentation)
' Grayscale only: fill #F1F1F1, border #181818, white background.
' Font: Times New Roman (Liberation Serif is the same shape if Times is not installed).

top to bottom direction

skinparam backgroundColor #FFFFFF
skinparam shadowing false
skinparam roundCorner 0
skinparam packageStyle rectangle
skinparam defaultFontName "Times New Roman"
skinparam defaultFontSize 16
skinparam defaultFontColor #181818
skinparam nodesep 50
skinparam ranksep 70

skinparam package {
  BackgroundColor #F1F1F1
  BorderColor #181818
  FontColor #181818
  FontName "Times New Roman"
  StereotypeFontColor #181818
  StereotypeFontName "Times New Roman"
}

skinparam arrow {
  Color #181818
  FontColor #181818
  FontName "Times New Roman"
  FontSize 15
}

package "Presentation Layer (MVC: View + Controller)" as PRES {
  package "templates/ (View)" as TPL {
  }
  package "views.py, urls.py (Controller)" as VIEWS {
  }
  package "forms.py (Controller: input checks)" as FORMS {
  }
}

package "Application Layer (business rules)" as APP {
  package "services.py" as SERVICES {
  }
}

package "Storage Layer (data and outside systems)" as STO {
  package "models.py (Model: data)" as MODELS {
  }
  package "records.py (RecordsClient)" as RECORDS {
  }
  package "delivery.py (OtpSender)" as DELIVERY {
  }
}

package "constants.py (shared values)" as CONST {
}

package "SQLite database <<external>>" as DB {
}
package "IUB Records <<external>>" as IUBR {
}
package "Message Delivery Service <<external>>" as MDS {
}

' Inside Presentation
VIEWS .down.> TPL : renders
VIEWS .down.> FORMS : validates with

' Between layers: top to bottom only
PRES .down.> APP : calls services
APP .down.> STO : reads and writes data,\nverifies IDs, sends OTPs


' Shared constants: every layer may use them
PRES .right.> CONST : uses
APP .right.> CONST : uses
STO .right.> CONST : uses

' Storage layer to the outside world
MODELS .down.> DB : stores in
RECORDS .down.> IUBR : reads from
DELIVERY .down.> MDS : sends via

@enduml
```

</details>

```text
fixit-campus/                      repository root
├── README.md
├── requirements.txt
├── .flake8, pyproject.toml        settings for flake8, black, pylint, coverage
├── CLAUDE.md                      rules for AI coding assistants
├── docs/                          SRS, SDS, diagrams, UI design, saved AI prompts
└── src/
    ├── manage.py
    ├── fixit_campus/              Django PROJECT: configuration only
    │   ├── settings.py            database, installed apps, FIXIT_OTP_SENDER,
    │   │                          FIXIT_RECORDS_CLIENT, FIXIT_RECORDS_FILE
    │   ├── urls.py                includes campus.urls
    │   ├── asgi.py
    │   └── wsgi.py
    └── campus/                    the ONE Django APP
        ├── apps.py
        ├── constants.py           SHARED: roles, statuses, limits, messages
        ├── urls.py                PRESENTATION
        ├── views.py               PRESENTATION (Controller)
        ├── forms.py               PRESENTATION (Controller: input checks)
        ├── middleware.py          PRESENTATION (ends inactive sessions)
        ├── templates/campus/      PRESENTATION (View): base, register, login,
        │                          password reset, home, error pages
        ├── services.py            APPLICATION (business rules)
        ├── models.py              STORAGE (User, Otp)
        ├── migrations/            STORAGE
        ├── delivery.py            STORAGE (OtpSender + implementations)
        ├── records.py             STORAGE (RecordsClient + implementations)
        ├── data/iub_records.json  fake IUB records for development
        └── tests/                 fakes.py, base classes, test_services_*,
                                   test_views_*, test_forms*.py,
                                   test_models*.py, test_records.py,
                                   test_delivery.py, test_architecture.py
```
This is the structure on `main` at tag `v1.0.0` (28 November 2026, features F1 to F5). F6 to F8 are not in this version.

`services.py` has 1,209 lines in version v1.0.0 (`views.py` has 821). We kept it as one file, because splitting it late would change the code that is already reviewed and tested. When the complaint, notification, and report features are added, it should become a package (`services/accounts.py`, `services/complaints.py`, `services/notifications.py`, `services/reports.py`) with the same dependency rule.

## Dependency rule

**Imports go downwards only: Presentation → Application → Storage. Never upwards, and never skip a layer.**
`constants.py` may be imported by every layer, and it imports nothing from the project.

| File | May import | Must NOT import |
|---|---|---|
| `views.py` | `forms.py`, `services.py`, `constants.py` | `models.py`, `delivery.py`, `records.py` |
| `urls.py` | `views.py`, `constants.py` | `forms.py`, `services.py`, `models.py`, `delivery.py`, `records.py` |
| `middleware.py` | `constants.py` | `views.py`, `forms.py`, `services.py`, `models.py`, `delivery.py`, `records.py` |
| `forms.py` | `constants.py` | `models.py`, `delivery.py`, `records.py`, `services.py`, `views.py` |
| `services.py` | `models.py`, `delivery.py`, `records.py`, `constants.py` | `views.py`, `forms.py` |
| `models.py` | `constants.py` | `services.py`, `views.py`, `forms.py`, `delivery.py`, `records.py` |
| `delivery.py`, `records.py` | `constants.py` | `services.py`, `views.py`, `forms.py`, `models.py`, and each other |
| `constants.py` | nothing from the project | everything else |

Notes:
- Views may pass model objects returned by a service to a template. They must not create or query models themselves.
- Use relative imports inside the app (`from . import services`), so the check below can read them.

**Check the rule with a test** (`campus/tests/test_architecture.py`):

```python
"""Checks the dependency rule: imports go downwards only."""
import ast
from pathlib import Path

from django.test import SimpleTestCase

APP_DIR = Path(__file__).resolve().parent.parent
ALL = {"views", "forms", "services", "models", "delivery", "records"}

# file -> project modules it must NOT import
FORBIDDEN = {
    "views.py": {"models", "delivery", "records"},
    "forms.py": ALL - {"forms"},
    "services.py": {"views", "forms"},
    "models.py": ALL - {"models"},
    "delivery.py": ALL - {"delivery"},
    "records.py": ALL - {"records"},
    "constants.py": ALL,
}


def project_imports(path):
    """Return the names of project modules imported by one file."""
    found = set()
    tree = ast.parse(path.read_text(encoding="utf-8"))
    for node in ast.walk(tree):
        if not isinstance(node, ast.ImportFrom):
            continue
        module = node.module or ""
        if node.level == 0 and not module.startswith("campus"):
            continue                                  # not our code
        last = module.split(".")[-1]
        if last in ("", "campus"):                    # from . import models
            found.update(alias.name for alias in node.names)
        else:                                         # from .models import X
            found.add(last)
    return found


class DependencyRuleTests(SimpleTestCase):
    def test_no_forbidden_imports(self):
        for filename, forbidden in FORBIDDEN.items():
            bad = project_imports(APP_DIR / filename) & forbidden
            self.assertFalse(bad, f"{filename} must not import {sorted(bad)}")
```

## Automatic check of the layer rules

The rules are not only drawn in a diagram. `test_architecture.py` reads the
code and fails when a rule is broken. Each module may import only the modules
in this table (28 November 2026, `main`, tag `v1.0.0`):

| Module | May import |
|---|---|
| views | forms, services, constants |
| urls | views, constants |
| middleware | constants |
| forms | constants |
| services | models, delivery, records, constants |
| models | constants |
| delivery | constants |
| records | constants |
| constants | nothing |
| apps | nothing |

Other checks: a view may not touch the database directly (`.objects`,
`.save(`), constants cannot be changed, and every constant is used. The
checker is itself tested with deliberately wrong sample code. Details are on
the Unit-Testing page.