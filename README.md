# SVV-Continuous-Validation-Oral-History

Continuous software verification and validation (SV&V) documentation for the **Digital Oral History Archive**.

## Overview

The Digital Oral History Archive stores recorded interviews from retired professionals, historians, and community members, manages consent and publication permissions, and serves approved records to the public.

This repository defines:
- Measurable software quality validation criteria (`Task1_Validation_Criteria.md`)
- Automated CI validation checks mapped to those criteria (`Task2_Automated_Validation_Checks.md`)
- Continuous validation evidence preserved on every CI pipeline run (`Task3_Continuous_Validation_Evidence.md`)

## Quality Risks Addressed

- Publishing interviews without documented interviewee permission
- Exposing private or unapproved interviews in public search results
- Saving incomplete interview metadata records
- Slow search response times across large interview collections
- Regressions introduced by new code commits

## Repository Structure

| File | Purpose |
| :--- | :--- |
| `README.md` | Project overview and repository guide |
| `Task1_Validation_Criteria.md` | Measurable quality criteria and expected outcomes |
| `Task2_Automated_Validation_Checks.md` | Automated CI checks, expected/actual results, and pass/fail status |
| `Task3_Continuous_Validation_Evidence.md` | Required CI evidence artifacts and recorded information |

