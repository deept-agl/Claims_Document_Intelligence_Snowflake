# Healthcare Claims Automation in Snowflake: document intelligence with Cortex AI_EXTRACT

**Automate health-insurance claim checks in Snowflake. Claim PDFs (claim form, prescription, discharge summary, hospital and pharmacy invoices, diagnostic report, payment receipt) are read with Cortex `AI_EXTRACT` and `AI_PARSE_DOCUMENT`, cross-checked by five validation procedures, and handed to a reviewer in a Streamlit workbench.** New uploads are processed automatically by a stage stream and a task.

▶️ **Video walkthrough:** [Healthcare Claims Automation in Snowflake](https://youtu.be/rNZxE3inRpc)

---

## What this project does

A claims reviewer gets a folder of documents per patient and has to answer: is everything there, is it the same patient everywhere, do the dates make sense, do the amounts add up, do the medicines on the bill match the prescription?

- **Prompt templates as data.** `PROMPT_TEMPLATES` stores one versioned `responseFormat` per document type. `EXTRACT_DOCUMENT_DATA(stage, path, template_id)` wraps `AI_EXTRACT` with the active template, so changing a question is an `UPDATE`, not a code change.
- **`LOAD_PATIENT_CLAIM_FOLDER(path)`** extracts every document in a patient folder into `PATIENT_CLAIMS`, `CLAIM_DOCUMENTS` and `DOCUMENT_EXTRACTIONS`.
- **Validation procedures** (`03_claims_validations/`): required documents, patient identity consistency, treatment date consistency, financial reconciliation, and prescription vs pharmacy bill. `SP_Master_Validation` runs them all and sets a recommendation: `READY_FOR_APPROVAL`, `MEDICAL_REVIEW_REQUIRED`, `FINANCIAL_REVIEW_REQUIRED`, `MORE_INFORMATION_REQUIRED` or `MANUAL_REVIEW_REQUIRED`.
- **Automation:** a stream on the stage plus a task call `PROCESS_NEW_CLAIMS()` whenever new files land.
- **Claims Review Workbench** (Streamlit): upload documents, see extractions and validation results, and approve, reject or ask for more information. The final decision stays with a person.

Source data: synthetic patients from [Synthea](https://synthetichealth.github.io/synthea/), turned into per-patient PDFs with [Generate_Patient_Claims_pdf_via_csvfiles](https://github.com/deept-agl/Generate_Patient_Claims_pdf_via_csvfiles).

## Architecture

```mermaid
flowchart TB
    UP["Reviewer uploads a patient folder<br/>(Streamlit or Snowsight)"] --> ST[("CLAIM_DOCUMENT_STAGE<br/>directory table")]
    ST --> SS[/"CLAIM_DOCUMENT_STAGE_STREAM"/]
    SS --> T["Task PROCESS_NEW_CLAIMS_TASK<br/>WHEN stream has data"]
    T --> L["LOAD_PATIENT_CLAIM_FOLDER"]
    PT[("PROMPT_TEMPLATES<br/>per document type")] --> F["EXTRACT_DOCUMENT_DATA<br/>AI_EXTRACT"]
    L --> F --> E[("PATIENT_CLAIMS · CLAIM_DOCUMENTS<br/>DOCUMENT_EXTRACTIONS")]
    E --> V["SP_Master_Validation<br/>5 checks"]
    V --> R[("CLAIM_VALIDATION_RESULTS<br/>+ recommendation")]
    R --> APP["Claims Review Workbench<br/>approve · reject · more info"]
```

## Prerequisites

- A Snowflake account with `ACCOUNTADMIN` and Cortex `AI_EXTRACT` / `AI_PARSE_DOCUMENT` in your region (or cross-region inference on).
- Patient claim PDFs, one folder per patient (for example `Gregorio366_Auer97_f5dcd418/claim_form.pdf`). Generate them with [Generate_Patient_Claims_pdf_via_csvfiles](https://github.com/deept-agl/Generate_Patient_Claims_pdf_via_csvfiles).

## Setup and run order

```bash
git clone https://github.com/deept-agl/Claims_Document_Intelligence_Snowflake.git
```

**Before you start:** in `00_setup/00_infra.sql`, replace `DEEPTIA` in `GRANT ROLE HEALTHCARE_CLAIMS_AI_ROLE TO USER DEEPTIA;` with your Snowflake user. The folder name `Gregorio366_Auer97_f5dcd418` in the test scripts is one sample patient; use one of your own.

| # | File | What happens |
|---|---|---|
| 1 | `00_setup/00_infra.sql` | Database `HEALTHCARE_CLAIMS_AI_DB` (`CLAIMS`, `APP`), warehouse, role `HEALTHCARE_CLAIMS_AI_ROLE` with Cortex access, and `CLAIM_DOCUMENT_STAGE`. |
| 2 | Upload | Put one or more patient folders into `CLAIM_DOCUMENT_STAGE` (Snowsight > Data > the stage > + Files, keep the folder path). |
| 3 | `00_setup/01_test_extraction.sql` | Tries `AI_EXTRACT` and `AI_PARSE_DOCUMENT` on one claim form. |
| 4 | `00_setup/02_prompt_template.sql` | Creates `PROMPT_TEMPLATES` and inserts a template for each document type. |
| 5 | `00_setup/03_extraction_fn.sql` | Creates `EXTRACT_DOCUMENT_DATA`. |
| 6 | `02_store_extracted_data/00_extraction_tables.sql` | Creates `PATIENT_CLAIMS`, `CLAIM_DOCUMENTS`, `DOCUMENT_EXTRACTIONS`, `CLAIM_VALIDATION_RESULTS`. |
| 7 | `02_store_extracted_data/01_SP_load_extracted_data.sql` | Creates `LOAD_PATIENT_CLAIM_FOLDER` and loads the sample folder. |
| 8 | `03_claims_validations/` | Run the 5 `SP_validate_*` files, then `SP_Master_Validation.sql`. |
| 9 | `04_orchestration/00_stream_and_tasks.sql` | Creates the stage stream, `PROCESS_NEW_CLAIMS()` and the task, resumes it, and shows task history. |
| 10 | `CLAIMS_REVIEW_APP/` | Create a Streamlit app in schema `APP` with `streamlit_app.py`, or `snow streamlit deploy` from that folder. |

## Expected output

- `DOCUMENT_EXTRACTIONS` holds one JSON extraction per document: policy number, diagnosis, dates, amounts, medicines and so on.
- `CLAIM_VALIDATION_RESULTS` shows pass/fail per check, and each claim in `PATIENT_CLAIMS` gets a status like `READY_FOR_APPROVAL` or `FINANCIAL_REVIEW_REQUIRED`.
- Upload a new patient folder and, within a minute or so, the task processes it without you running anything.
- The workbench lists claims with their documents, extracted fields, failed checks, and Approve / Reject / Request info buttons.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Insufficient privileges` resuming the task | The `GRANT EXECUTE TASK ON ACCOUNT TO ROLE HEALTHCARE_CLAIMS_AI_ROLE;` line comes after the resume and needs `ACCOUNTADMIN`. Run it as `ACCOUNTADMIN` first, then resume. |
| `AI_EXTRACT` unknown or unavailable | Enable cross-region inference: `ALTER ACCOUNT SET CORTEX_ENABLED_CROSS_REGION = 'ANY_REGION';` |
| Stream stays empty after upload | The stage needs a directory table with `AUTO_REFRESH`. Run `ALTER STAGE CLAIM_DOCUMENT_STAGE REFRESH;` |
| A document type isn't extracted | Its file name doesn't match what `LOAD_PATIENT_CLAIM_FOLDER` expects, or its template isn't `IS_ACTIVE`. |

## Cleanup

Delete the Streamlit app, suspend the task (`ALTER TASK HEALTHCARE_CLAIMS_AI_DB.CLAIMS.PROCESS_NEW_CLAIMS_TASK SUSPEND;`), then run `99_cleanup/cleanup.sql`. It drops both schemas, the warehouse, the role and the database.

## What you'll learn

- Cortex `AI_EXTRACT` and `AI_PARSE_DOCUMENT` on PDFs in a stage
- Versioned prompt templates stored as data
- Cross-document validation rules in Snowflake Scripting
- Event-driven processing with a stream on a stage and a triggered task
- A human-in-the-loop review app in Streamlit in Snowflake

> Synthetic data only. Not for real medical or insurance decisions.
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
