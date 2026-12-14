# Home page (www.policybazaar.com/)

Public, no login. Verified 2026-12-14, production site.

## Product tiles
Tiles are `a[href="javascript:void(0);"]` (no navigation href), text is "<promo line> <product name>". Visible above the fold: Term Life Insurance ("Upto 15% Discount"), Health Insurance ("Lowest Price Guarantee"), Investment Plans, Car Insurance ("Lowest Price Guarantee"), 2 Wheeler Insurance, Family Health Insurance, Travel Insurance, Term Insurance (Women).
Accessible link names include the promo line, so `getByRole('link',{name:'Car Insurance',exact:true})` finds 0.

## Locators (verified 2026-12-14, prod)
- Term tile: `a[href="javascript:void(0);"]` filtered by text "Term Life Insurance" and "Discount" (count 1).
- Health tile: same anchor filtered by "Health Insurance" and "Lowest Price" (several matches on page; use first visible).
- Clicking the Term tile navigates in the same tab to the Term lead form (see screen-term-newform.md).
