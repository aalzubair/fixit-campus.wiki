# F3 F4 Unit Testing (Jannatun Naim)

This page documents the automated unit testing of Feature 3 (Submit Complaint) and Feature 4 (Track, Reopen, Browse) of FixIt Campus.

## 1. Automated testing

The Django automated test suite was executed using:

```powershell
python manage.py test campus.tests
```

The test suite discovered and executed 371 tests. All 371 tests passed successfully, and the Django system check reported no issues.

**Test Evidence — Figure 1.** Terminal output showing all 371 automated tests passing.

<img width="1469" height="214" alt="image" src="https://github.com/user-attachments/assets/5e74c358-72ba-4214-8624-e34572aec2a3" />

## 2. Test coverage

Coverage.py was used to measure statement coverage for the application.

The coverage report showed 100% statement coverage across the listed `campus` source files, including `services.py`, `views.py`, `forms.py` and `models.py`. The overall project coverage was 99%, with two statements missed in `manage.py`.

The coverage report was generated using:

```powershell
python -m coverage run manage.py test campus.tests
python -m coverage report -m
```

**Test Evidence — Figure 2.** Coverage report showing 100% coverage across the `campus` source files and 99% overall project coverage.

<img width="695" height="783" alt="image" src="https://github.com/user-attachments/assets/04ff713b-e9a8-4f5e-89a7-c2cf187d9fa1" />

