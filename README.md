# Mother-First Screen

**A community-based perinatal depression screening and referral system for rural and semi-urban India**

AICW – AI Careers for Women LinkedIn Fellowship 2.0 (Edunet Foundation) · Phase 1 project, December 2026
**Author:** Soumya Pathak, Assistant Professor of Psychology, ITM University, Raipur · **Mentor:** Uma Maheshwari

> **Status: working prototype (Phase 1).** This is a student project. It is **not** a clinical tool, it has **not** been clinically validated, and it has **not** been tested with real users. No real participant data has been used.

---

## The problem
Depression in pregnancy and after childbirth is common but often goes unrecognised in rural and semi-urban India. Routine maternal care focuses on physical health, stigma keeps women silent, and there is rarely a tracked path from a positive screen to care. About 22% of mothers in India are estimated to have postpartum depression (Upadhyay et al., 2017).

## What I built
**Mother-First Screen** is an app for ASHA and ANM workers to screen pregnant women and new mothers using the **Edinburgh Postnatal Depression Scale (EPDS)**.

- **Four languages:** Hindi, English, Chhattisgarhi and Halbi, with a language switch. I started with the languages spoken in Chhattisgarh and plan to add more.
- **Automatic scoring by a fixed rule.** No AI is used to score, diagnose or decide referrals.
- **Self-harm alert:** if the self-harm item (item 10) is answered above zero, the app shows an urgent alert.
- **Referral information:** the PHC medical officer and Tele-MANAS (toll-free **14416**).
- **Saved responses and a summary** for supervisors, without personal identifiers.

**Screening is not diagnosis.** A result at or above the cut-off means "refer for assessment", not "has depression".

## Where AI is used (and where it is not)
- **Not used:** scoring, diagnosis, referral decisions.
- **Used (support only):** a generative AI assistant drafted the first version of the Chhattisgarhi and Halbi wording. I checked it, but it has **not yet been validated by native speakers**. It must be reviewed (native-speaker review, back-translation, testing) before use with real women.

## Repository contents
| File / folder | What it is |
|---|---|
| `Project_Synopsis_Mother_First_Screen.docx` | Project synopsis |
| `Final_Project_Report_Mother_First_Screen.docx` | Final project report (December) |
| `October_Report_AICW.docx` | Earlier October project report (planning stage) |
| `Soumya Pathak_AICW Prject ppt.pptx` | Project presentation (PPT) |
| `Project_Implementation/` | App code and how to run it  *(see note below)* |
| `Project_Snapshots/` | Screenshots of the app  *(see note below)* |
| `dataset/` | Synthetic practice dataset (620 fictional records) and data dictionary |
| `knowledge_base/` | References, screening and referral protocol, ethics and responsible use |

*Note: if your app code and screenshots are in folders with different names, edit the two rows above so they match your repository.*

## Demo video
[Paste your video link here]

## How the app works (simple steps)
1. **Screen:** the worker picks a language and, after consent, records the ten EPDS answers.
2. **Score:** the app adds the scores by a fixed rule (items 1, 2 and 4 score 0–3; items 3 and 5–10 are reverse-scored; total 0–30).
3. **Refer:** a result at or above the cut-off, or any answer on the self-harm item, leads to referral details (PHC, Tele-MANAS 14416).
4. **Monitor:** responses are stored and summarised so that supervisors can see counts without personal details.

## Tools used
- App: [add the technology you used, for example HTML/JavaScript, Python or Flutter]
- Excel (Power Query) and Power BI for the synthetic dataset workflow
- A generative AI assistant (translation drafting only): [name it]
- Canva / PowerPoint for the presentation; GitHub for the repository

## Sustainable Development Goals
- **SDG 3 – Good Health and Well-being** (primary): targets 3.4 (mental health) and 3.8 (universal health coverage).
- **SDG 5 – Gender Equality** (secondary): treats women's mental health as part of maternal care.

## Limitations and responsible use
- The dataset is **synthetic**; counts and percentages do not describe real prevalence.
- The **cut-off of 10 is a placeholder**. A validated local cut-off is required.
- **Chhattisgarhi and Halbi wording is unvalidated** (see above).
- The EPDS is by Cox, Holden and Sagovsky (1987). Check its licensing terms before wider use.
- **Ethics clearance and permission from the health department are required** before any data collection with real women.
- No names or personal identifiers should be collected.

## Next steps
1. Validate the Chhattisgarhi and Halbi wording (native-speaker review, back-translation) and use a validated cut-off.
2. Obtain ethics clearance and run a small usability pilot with ASHA and ANM workers.
3. Add audio instructions, offline use, referral follow-up tracking and more languages.

## Key references
- Cox JL, Holden JM, Sagovsky R. Detection of postnatal depression: development of the 10-item Edinburgh Postnatal Depression Scale. *British Journal of Psychiatry*, 1987.
- Upadhyay RP et al. Postpartum depression in India: a systematic review and meta-analysis. *Bulletin of the WHO*, 2017.
- Fisher J et al. Prevalence and determinants of common perinatal mental disorders in women in low- and lower-middle-income countries. *Bulletin of the WHO*, 2012.
- Press Information Bureau, Ministry of Health and Family Welfare. Tele-MANAS marks two years, 10 October 2024.

Full list: `knowledge_base/references.md` and the project report.
