# Term Life lead form (termlife.policybazaar.com/newform)

Reached by the Term Life Insurance tile on the home page. Opens as a full page, not a dialog. Verified 2026-12-14, production site.

## Fields
| Label | Type | Locator |
| --- | --- | --- |
| Gender | radio, name `gender`: Male (value 1), Female (value 2) | `#male`, `#female` |
| Your Name | text | `#nameAdd` |
| Date of Birth | tel, max 10 chars | `#dob` |
| Mobile Number | tel, max 10 chars | `#mobileNo` |

Buttons: "Talk to Expert", "View Plans" (`#submitButton`). Name mapping: the TC's "Number" is the Mobile Number field; "Name" is "Your Name"; "DOB" is Date of Birth. Locators for `#nameAdd`, `#dob`, `#mobileNo`, `#submitButton` verified unique 2026-12-14. Submit not exercised (mutation not permitted).
