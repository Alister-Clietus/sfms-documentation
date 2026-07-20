# OCR Integration Architecture (FR-PAY-005)

## Overview
To reduce friction on mobile devices (where typing long bank transaction IDs is error-prone), SFMS implements an Optical Character Recognition (OCR) feature on the Payment Submission screen.

## Provider Choice & Cost Implications (DEVOPS-COST-001)
Given the existing dependency on the AWS SDK for S3 document storage, **AWS Textract** is the designated target provider for production. 
* **Cost Factor:** Cloud OCR APIs typically charge per page/image processed. 
* **Mitigation:** To strictly adhere to DEVOPS-COST-001 constraints, the OCR call is only triggered *once* upon initial image selection. We do not re-trigger OCR if the user edits the resulting text. During local development, the service utilizes a simulated delay and mock text block to prevent developer environments from racking up cloud costs.

## Graceful Degradation (UC-01 Alternate Flow A1)
OCR is treated as a **non-critical enhancement**. 
If the OCR service times out, returns a 5xx error, or fails to confidently parse the image, the `OcrExtractionService` catches the exception and returns a `200 OK` with an `extractionSuccessful: false` flag. 

**Why?** A failure in a third-party OCR API must *never* block a Contributor from paying their financial obligation. The UI seamlessly falls back to a manual data entry form, ensuring 100% availability of the core submission flow.

## The "Suggestion" Constraint (UI-SCR-005)
Under no circumstances does the OCR engine automatically submit a payment. The extracted values (Amount, Date, Transaction ID) are mapped to the frontend form as **suggestions only**. The Contributor is visually prompted to review and manually click "Submit", fulfilling the requirement that the user remains authoritative over their financial records.