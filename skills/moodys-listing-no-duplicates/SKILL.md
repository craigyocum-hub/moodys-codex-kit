---
name: moodys-listing-no-duplicates
description: >-
  Read before adding or updating any Moody's / AIR CRE / ILS listing in the CRM
  (Runner), so a re-posted listing never creates a duplicate property.
---
# Moody's listings: no duplicate properties

Moody's often re-posts a listing that's already in the CRM, with new pricing or a new listing broker. Re-entering it creates duplicate properties (for example three records for one address written as a number range, a short form and "Street.").

## Rules
1. **Already listed, so don't re-enter it.** If the property is already in the CRM with a For Sale or For Lease banner, don't create a new property, whether the price or the broker changed. Update the existing record (new price, listing broker, date).
2. **Combined buildings stay separate.** If Moody's lists two or more buildings as one listing, don't create a combined property. Keep the individual properties and attach the listing to them.
3. **New listing type, so add a banner.** If a lease-only property now shows for sale (or the other way around), add the second banner to the existing property.
4. **Never duplicate an address.** Before creating any property, search the CRM by address and APN, including variants: St vs Street, a trailing period, a missing ZIP, number ranges like 169-170 vs 169, and neighboring-city swaps.
5. **When unsure, don't create it.** Hold it and tell the broker, listing the address, the possible matches and why.

## How to apply
- Exactly one match: update that record through the CRM connector's update tools, not a bulk ingest, which can create a duplicate on an exact match.
- A size difference alone is not a reason to hold: use the size Moody's reports and update the record.
- Two listings at the same address with different sizes: add both as listings on one property.
- Suites at or above the broker's minimum go on their existing building; skip smaller suites.
- Outside listings show the outside broker as listing agent, never the broker using this assistant. Never use the CRM's "Mark as Listed" on outside listings.
- Never merge or delete existing records. In each report, mention only holds that are new that day.
- Excluded: 1730 S E St, San Bernardino is retail. Never add it.
