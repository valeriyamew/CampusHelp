# Test cases

Run with an automated browser script (Chromium) on 14 December 2026, using demo data. Login, server and email are not implemented.

| ID | Steps | Expected | Actual | Result |
|---|---|---|---|---|
| TC01 | Submit the empty form | Error under every required field | Four errors shown | Pass |
| TC02 | Open Category and pick IT support | Four categories; selection kept | As expected | Pass |
| TC03 | Pick High, Medium, Low | Each can be selected | As expected | Pass |
| TC04 | Submit a complete form | Confirmation with unique ID | "CH-0001" shown | Pass |
| TC05 | Track CH-0001 | Status Open shown | As expected | Pass |
| TC06 | Add 3 requests; set one Ongoing, one Completed | Dashboard shows 1 / 1 / 1 | As expected | Pass |
| TC07 | Reload the page | Requests remain | 3 requests remain | Pass |
