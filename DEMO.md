# Concept demonstration

This is a storyboard for a proposed prototype, not an executable demo. The original presentation contains a video thumbnail; the video itself has not been supplied independently. Add a video link here only when the team has a shareable link.

## Example scenarios

Assume a simulated verification date of 24 December 2026 in Asia/Kolkata.

| Case | Manufacturer record | Printed date / observation | Expected result |
| --- | --- | --- | --- |
| A: normal product | 15 Feb 2027 | 15 Feb 2027 | Identity valid; printed date matches. |
| B: expired product | 15 Nov 2026 | 15 Nov 2026 | Expired; block simulated checkout. |
| C: altered label | 15 Nov 2026 | 15 Feb 2027 | Date mismatch and expired; block checkout. |
| D: suspicious scans | 15 Feb 2027 | Multiple unusual scans | Potential clone; human review. |
| E: fake identity | No registered unit | Invalid signature | Cannot verify; hold checkout. |
| F: unclear image | 15 Feb 2027 | Unreadable printed date | OCR review; no definitive match claim. |

Dates and cases are illustrative, not test results.

## Two-minute pitch walkthrough

| Time | Visual | Narration |
| --- | --- | --- |
| 0:00–0:20 | Show original expiry and altered label | A printed date can be changed. Shoppers often have no independent way to check the manufacturer's original record. |
| 0:20–0:45 | Show product identity and signed QR concept | PRISM proposes one digital identity per pack, connecting the physical label to its registered original expiry. |
| 0:45–1:10 | Show consumer screen mockup below | The intended AI-assisted OCR check reads the printed date and compares it with the original. A mismatch is flagged. |
| 1:10–1:30 | Show checkout decision | An integrated retailer system would reject expired products and hold uncertain identities for review. |
| 1:30–1:50 | Show supply chain and fraud dashboard concept | Scan and custody records can help manufacturers identify suspicious patterns for investigation. |
| 1:50–2:00 | Show the roadmap | The current concept is documented; the next step is building and testing the core MVP. |

## Conceptual screen wireframes

These are text-only wireframes, not screenshots.

```text
PRISM | Consumer verification
----------------------------------------
Identity: Manufacturer record found
Original expiry:   15 NOV 2026
Printed expiry:    15 FEB 2027
Status: EXPIRED + DATE MISMATCH

Do not purchase. Contact the retailer.
A digital record is not a food safety test.
----------------------------------------
```

```text
PRISM | Retail checkout simulator
----------------------------------------
Scanned item: Sample packaged snack
Original expiry: 15 NOV 2026
Decision: SALE BLOCKED
Reason: Original expiry has passed
----------------------------------------
```
