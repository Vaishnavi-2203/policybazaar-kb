# Term Life quotes journey (termlife.policybazaar.com/quotes/...)
Reached by View Plans on the lead form. Verified 2026-12-14, production site. Creates a new lead (URL carries isNewLead=true).
## Question dialogs
After View Plans the page opens an ngb-modal-window that asks, in order, one question at a time, each with a Previous button: occupation (Salaried / Self Employed / Housewife), annual income, educational qualification, smoker, current city. Answering one opens the next.
- Annual income options: 25 Lac +, 15 Lac to 24.9 Lac, 10 Lac to 14.9 Lac, 8 Lac to 9.9 Lac, 5 Lac to 7.9 Lac, 3 Lac to 4.9 Lac, 2 Lac to 2.9 Lac, Less than 2 Lac.
- Education options: College graduate & above, 12th Pass, 10th Pass, Below 10th.
- Smoke or Chew tobacco: two radio inputs with value Yes and value No and no id or label text (`ngb-modal-window input[value="No"]`, click with force).
- City: Popular Cities Mumbai, Navi Mumbai, Thane, Panvel.
- Name mapping: TC "Graduate" is "College graduate & above"; income 1200000 falls in "10 Lac to 14.9 Lac".
## Plan list
After the city answer the dialog closes and the plan list shows, headed by a summary line such as "Female | 36 yrs | Non-smoker | 10 - 15 Lac" with Life cover 1 Crore and Cover till 70 Yrs of age. Each plan card shows a monthly price (1st yr). The list had 17 plans on 2026-12-14 for Female, 36 yrs, Mumbai. Option text is matched with getByText exact; no ids on the options.
