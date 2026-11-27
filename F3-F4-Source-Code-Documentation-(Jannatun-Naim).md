# F3 F4 Source Code Documentation (Jannatun Naim)

This page documents the source code for Feature 3 (Submit Complaint) and Feature 4 (Track, Reopen, Browse) of FixIt Campus.

## 1. Quality example

The `campus.services` module contains the application-layer business rules for F3 and F4. Sphinx autodoc was used to generate documentation from the module's docstrings.

The documented classes and functions relevant to these features include `ComplaintDraft`, `ComplaintDetail`, `ComplaintSummary`, `ListedComplaint`, `MyComplaints`, `submit_complaint()`, `get_similar_complaints()`, `follow_complaint()`, `unfollow_complaint()`, `list_my_complaints()`, `get_complaint_detail()`, `reopen_complaint()` and `browse_complaints()`.

**Figure 1.** Sphinx-generated documentation of `submit_complaint()`, showing its description, parameters and return value.


<img width="816" height="440" alt="F3-F4-Sphinx-submit-complaint png-01" src="https://github.com/user-attachments/assets/084330ee-0e20-42ce-9715-1ad19b4e284a" />


## 2. How the docstrings were checked

The project structure was checked to locate the source code and Sphinx documentation files.

**Figure 2.** FixIt Campus project structure showing the `docs`, `src` and `tests` directories.

<img width="1362" height="367" alt="F3-F4-Source-Documentation-01" src="https://github.com/user-attachments/assets/db6146f3-6696-4e4e-abf7-b2b1370c0aa3" />


The Sphinx HTML documentation was generated using the following commands:

```powershell
$env:SPHINXBUILD = "python -m sphinx"
.\docs\sphinx\make.bat html
```

The generated HTML pages were opened in a browser to check the rendered documentation.

**Figure 3.** VS Code terminal showing the successful Sphinx HTML build.

<img width="1017" height="661" alt="F3-F4-Source-Documentation-02 png" src="https://github.com/user-attachments/assets/8e955f41-a040-4bbe-a024-15f87a188351" />


The build completed successfully. The generated HTML pages are available in `docs/sphinx/build/html`.