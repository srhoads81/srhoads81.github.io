# Transformer Pickup OCR

**Steve Rhoads · Android PWA · Flask · Railway · Cloud OCR**

**Status: Work in progress · Field-tested prototype**

The hosted prototype supports batch capture and driver review. I’m still validating serial extraction on difficult nameplates, measuring how often drivers need to intervene, and verifying the reporting rule for dual-kVA plates.

I built an installable phone app to turn transformer nameplate photos into pickup records. The project grew from a Windows prototype running on a local network into a Railway-hosted app with batch processing, driver review, and pickup reporting. The remaining challenge is reading worn, stamped, and handwritten serials accurately enough to reduce manual review.

## The problem

On transformer pickups, I recorded serial numbers and equipment details by hand, sometimes for more than 30 units at one stop. The office then re-entered the records in Excel. The app was designed to capture the same information once at the pickup site and keep it grouped by customer and location. Equipment nameplates vary by manufacturer, and glare, corrosion, damaged surfaces, and faint lettering can make a serial hard to read even when the rating is clear.

## How the app evolved

| Stage | What I built or changed |
| --- | --- |
| Local prototype | Built a Flask app using PaddleOCR. Tested phone capture over the local network and used a 51-photo batch to identify which fields most often needed review. |
| Mobile capture and deployment | Tested installation and standalone launch on Android Chrome, then deployed on Railway over HTTPS with persistent storage. Added a framing guide, requested continuous autofocus and adjustable zoom where supported, and retained a native-camera fallback. |
| Batch workflow | Supported photo batches, processing status, and editable review. Added multi-select upload of saved photos in a locally tested update. Kept equipment classification such as CSP or Conventional under driver control. |
| Cloud extraction | Moved beyond the original PaddleOCR pipeline by using Mistral OCR with an OpenAI vision interpretation step. Tried orientation correction on processing copies and a focused serial crop when the full-photo evidence was weak. Kept original photos intact. |
| Pickup records | Preserved per-driver sessions and customer/location grouping, Repair/Warranty/Junk dispositions, CSV and Excel reporting, receipt numbering backed by SQLite, and pickup archives. The app also includes a receipt email workflow. |

## How I handle uncertain readings

The app suggests manufacturer, serial number, and kVA from the photo. Validation checks whether the available evidence supports the proposed serial. When the reading is incomplete, ambiguous, or unsupported, the driver can review it against the original image and correct it. A driver may accept a minor character substitution when the serial still identifies the right unit. I keep driver approval and manual corrections separate from automatic OCR accuracy.

One useful finding was that stricter validation caught weak reads but also sent some correct serials to review. In a three-record test, the serials and kVA values required no edits, yet all three records initially needed manual approval. That exposed a workflow problem beyond extraction accuracy: a correct read still costs the driver time if the app cannot confidently accept it.

## What testing showed

| Test | Observed result |
| --- | --- |
| Early local OCR batch, 51 photos | Four records completed and 47 needed review. Missing fields included 35 kVA values, 32 serials, and 23 manufacturers. A record could be missing more than one field. |
| Cloud OCR field batch, 20 photos | Average processing time was 19.2 seconds per photo. Sixteen records were reviewed and six were confirmed without changes. Some serials were missed, truncated, or incorrect. |
| Latest documented Railway build, four difficult readings | Manufacturer and kVA matched the reviewed values on all four records. Targeted serial recovery ran on all four, and every serial still required manual correction. Average processing time was 18.9 seconds per record. |
| Later regulator nameplate review, nine photos | All nine manufacturer and serial readings were judged usable. Eight were fully confirmed visually, one was partially confirmed, and six automatic completions were confirmed. This was a separate equipment sample. |

The batches used different photos and builds, so the results describe specific tests. They do not establish a controlled improvement rate or an operation-wide accuracy figure.

## Field evidence

The two photos show why the review step is still part of the workflow. The selected examples illustrate capture conditions from the project. The report covers the supplied session exports.

![Howard Industries overhead transformer nameplate photographed at an angle, with glare across the plate](images/howard-overhead.jpg)

*Howard Industries overhead transformer. The 10 kVA rating is visible, while glare and the camera angle reduce contrast across the plate.*

![ERMCO padmount transformer nameplate recessed between fittings in direct sunlight](images/ermco-padmount.jpg)

*ERMCO padmount transformer. Direct sunlight washes out parts of the nameplate, and nearby fittings make it harder to get a straight-on shot.*

*Photos are cropped and identifying markings are masked for the portfolio.*

[Field test results](reports/Field-Test-Results.md) includes the batch totals and the review outcome for each of the four difficult readings.

## Remaining work

The next comparison is to run a direct vision model on the same difficult images and score it against the current OCR-first pipeline. I would track usable and exact serials, incorrect automatic accepts, how often the driver needs to intervene, and time per photo. I also identified a reporting rule for plates with two kVA ratings: use the first listed rating. That rule was agreed for follow-up, with deployment still unverified.

*Project evidence includes the October 28, 2026 build checkpoint and the subsequent regulator nameplate review.*
