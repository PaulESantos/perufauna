## Resubmission

This resubmission addresses the review comments:

* Expanded the Description to explain the matching methods, combined outputs,
  and uses for checklist harmonization and conservation assessments.
* Used single quotes and the correct case for all package names in Description.
  The Title contains no software or package names.
* Added a return-value description for `perufauna_sitrep()` in its roxygen source
  and regenerated the Rd documentation. It returns `NULL` invisibly and prints
  session and core-package diagnostics to the console.

## Validation after the review corrections

* Regenerated documentation with `roxygen2::roxygenise()`.
* `testthat::test_local()`: 151 passed, 0 failures, 0 warnings, 0 skipped.
* Parsed and checked all Rd files; every function help page has a value section.
* Confirmed that `perufauna_sitrep()` returns `NULL` invisibly.
* Excluded the local scratch file `Untitled-1.r` through `.Rbuildignore`.

## R CMD check results

Checked the source archive built with `R CMD build` on Windows 11 x64 with
R 4.6.2 using `R CMD check --as-cran`. Examples, tests, vignettes, and the
PDF and HTML manuals passed.

0 errors | 0 warnings | 0 notes

Remote incoming checks were disabled (`_R_CHECK_CRAN_INCOMING_REMOTE_=FALSE`).
All required and suggested dependencies were available for this check.
