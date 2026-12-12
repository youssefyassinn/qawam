# Project plan

## Objectives
- **O1:** Review skeleton-based exercise assessment to identify the research gap (weeks 1–4).
- **O2:** Build a pipeline that extracts BlazePose keypoints from phone video and splits it into repetitions (weeks 9–12).
- **O3:** Develop a model that classifies each repetition as correct or incorrect and names the error (weeks 13–16).
- **O4:** Evaluate the system against baselines on public datasets and volunteer phone recordings, including usability (weeks 17–20).

## Work packages (24 weeks)
| WP | Work package | Output | Weeks |
|---|---|---|---|
| WP1 | Research and ethics | Approved ethics | 1–4 |
| WP2 | Requirements and design | Design baseline | 5–8 |
| WP3 | Implementation (four 2-week sprints) | Working prototype | 9–16 |
| WP4 | Testing and evaluation | Results | 17–20 |
| WP5 | Write-up | Final report and presentation | 19–24 |

## Evaluation targets
| Objective | Measure | Target |
|---|---|---|
| O2 | % of repetitions found | ≥ 95% |
| O3 (correct?) | F1 score | Higher than the 1D-CNN and classical baselines |
| O3 (which error?) | Error accuracy | ≥ 80% |
| O4 (phone video) | Drop in F1 from datasets to phone video | ≤ 10 points |
| O4 (usability) | SUS score | ≥ 68 |

## Ethics
No volunteer data is collected before ethics approval (TKH ethics ref. 220, submitted 11 December 2026).
