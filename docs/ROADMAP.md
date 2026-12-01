# LeafLens roadmap

**Current state: planned, not implemented.** Role names below are suggestions, not assignments. Deliverable status is tracked in [DELIVERABLES.md](DELIVERABLES.md).

## Goal and scope
A poor field photo, an unfamiliar condition or non-disease damage can make a confident prediction misleading. The worker first needs help deciding whether to retake the photo or seek review.

**MVP:** One crop (select after access and permission are confirmed), on-device photo quality and visible-stress triage, retake for poor images, review for uncertainty, offline experience. Store demo photos locally only.

## Milestones and exit gates

### M0 · Crop, permissions and pitch decision [current]
**Proposed owner:** project lead. Select one crop and obtain review/photo permission. Greenzy’s phone-photo track can use a pitch; confirm college participation before committing to a prototype.

**Exit:** written scope decision, constraints confirmed, and a named owner for implementation and QA.

### M1 · First end-to-end slice
**Proposed owner:** builder. Show photo quality, retake, and review states offline on a phone; scope any classifier to visible stress triage.

**Exit:** a teammate can reproduce the first slice, including one failure case, from documented steps.

### M2 · Baseline and held-out evaluation
**Proposed owner:** QA/data reviewer. Split holdouts by session or farm, record false alarms/misses and abstentions, and measure latency on a named device. No local field claim unless tested there.

**Exit gate:** Report false alarms, missed visible stress, abstention coverage, p95 phone latency, and measured battery impact if available. Require permission and held-out local photos before field accuracy claims; otherwise label the demo as limited.

### M3 · Demo package and release review
**Proposed owner:** release/demo lead. Demo offline and document performance limitations with representative photos you can share.

**Exit:** exact revision, observed QA, limitations, and deliverables agree. An organizer receipt is a separate item, not implied by release readiness.

## Decisions to record
- **In scope:** one end-to-end use case in the [MVP](MVP.md).
- **Hard boundary:** No treatment advice, pathogen work, or claims of diagnosis.
- **Open:** who owns each milestone, data access, and the smallest stack that can meet M1.
- **Pause if:** M0 cannot clear, the baseline is not reproducible, or the dominant risk in [JURY-REVIEW.md](JURY-REVIEW.md) cannot be tested.

## Event reference
[Greenzy Agri Hackathon](https://greenzy.in/students/agrihackathon2026/): Dec 21 registration; 3–5 students; check college participation/fee if no MoU.
