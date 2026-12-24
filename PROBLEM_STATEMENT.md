# Problem statement

Sellers alter expiry dates to resell expired products, and consumers have no reliable way to verify the original date or authenticity.

## Verification gap

A printed expiry date can be manipulated after manufacture. A conventional barcode identifies a product type, while a unit-level QR system can reference a specific pack's original record. PRISM proposes independently checking the printed date against the manufacturer's registered value.

## Stakeholders

| Stakeholder | Need |
| --- | --- |
| Consumer | A simple, understandable check before purchasing. |
| Manufacturer | Preserve original product identity and investigate reports of manipulation. |
| Retailer | Identify expired or retired inventory at checkout and avoid unsafe sales. |
| Distributor | Record custody transfers and locate potentially stale stock. |

## Scope

Initial scope: packaged food, manufacturer-registered units, printed expiry dates, verification, and simulated retailer checkout. Counterfeit detection and end-to-end custody tracking are extensions. PRISM cannot determine food spoilage, storage conditions, or manufacturing quality from QR data alone.

## Success hypothesis

Using the original manufacturer expiry record alongside the expiry printed on the physical pack will make date mismatches more visible. The MVP should distinguish matched, expired, mismatched, suspicious, and unverifiable results without falsely declaring physical authenticity.
