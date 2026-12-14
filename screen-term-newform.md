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

Occupation, Income, Education, Smoker and City (TC data-set columns) have no field on this screen; only the four fields above are present (verified 2026-12-14, prod). Typing 15/05/1990 into #dob is accepted as typed. No required marker or inline error shows before View Plans is clicked.

## Validation
Clicking View Plans with Mobile Number empty (Gender, Your Name and Date of Birth filled) keeps the page on /newform and shows the inline message Please Enter Your Mobile Number. under the field; the field's wrapper gets class rror_border (verified 2026-12-14, prod). Date of Birth shows a computed age (36 years) once filled. The #female radio is checked by clicking label[for=female]. Gender has no empty state: #male is checked on every fresh load, so a Gender-empty submit cannot be made (verified 2026-12-14, prod). With Your Name empty (cleared) the inline message is Please Enter Your Name and the page stays on /newform; with Date of Birth empty it is Please Enter Valid DOB. Valid Gender, Name, DOB and Mobile Number submit moves to /quotes/... with an occupation dialog (Salaried / Self Employed); the form remembers a previous Name via cookies/storage, so clear cookies and storage for an empty-Name test.
