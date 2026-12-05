# Input and calculation rules

## Input groups

### Property and parties

- Property address
- Seller name or entity, optional
- Agent/team identity and contact details, optional
- Estimate date and expected closing date, if known
- Currency

### Sale assumptions

- Estimated or accepted sale price
- Listing-agent commission, as an amount or percentage. When the user does not provide a rate, use an editable default of 2.5%.
- Buyer-agent or buyer-broker compensation paid by the seller, as an amount or percentage. When the user does not provide a rate, use an editable default of 2.5%.
- Treat both 2.5% commission figures as planning assumptions, not mandatory or legally fixed rates. A user-provided amount, listing agreement, purchase contract, or other transaction-specific instruction always overrides the defaults.
- Seller concessions or closing-cost credits

### Closing and preparation costs

- Escrow/settlement fee
- Owner's title policy and other title charges
- County/city transfer taxes, with jurisdiction and rate or quoted amount
- Recording, document, HOA, NHD, home warranty, inspection, repair, cleaning, staging, photography, moving, and miscellaneous costs
- Property-tax, HOA, rent, utility, or other prorations when supplied

### Listing-agent-paid services

Show a service paid directly by the listing agent in a separate `Listing Agent pays` or `Included service - paid by listing agent` section when the user wants the seller to see it. Do not include that amount in seller closing costs, selling expenses, debt payoffs, gain calculations, or net-proceeds deductions. Identify both the service and amount clearly; for the current standard photo service, display `Photo - $850` unless the user supplies a different quote. Keep seller-paid photography in the seller-cost section only when the seller actually bears that charge.

### Conservative preparation-cost defaults

When no vendor quote is available, estimate home warranty and cleaning from the property type and approximate living area:

- Condo, townhouse, or smaller home: approximately `$850` home warranty and `$800` cleaning.
- Larger detached home: approximately `$1,500` home warranty and `$1,200` cleaning.

Use roughly 1,800 square feet as a practical small/large dividing point when only living area is known, while allowing property condition and local pricing to override it. If property type or size is uncertain, use the higher tier so the seller estimate is conservative. Replace these defaults with actual quotes or contract amounts when available.

### HOA properties

When public property data, the listing, or the seller confirms an HOA, add an editable seller-cost row named `HOA documents ordering fee`. This is the fee for ordering the HOA disclosure or resale-document package, not a transfer fee. Use the actual HOA order quote when available; otherwise use a conservative `$500` planning estimate and label it `Estimate`. Keep recurring HOA dues and any separate transfer or move fee distinct: do not deduct a full monthly assessment as a selling cost unless it is actually unpaid or charged at closing. Add only the supplied or escrow-calculated HOA proration, special assessment, delinquency, certification, transfer, or move fee. If the property is confirmed not to have an HOA, omit all HOA rows. A user confirmation that the property has no HOA overrides earlier public-data assumptions. Never carry an HOA row or HOA status from one address to another when reusing an interactive calculator.

## California locality-cost workflow

Apply this workflow whenever a California seller estimate includes escrow, title, or transfer-tax costs:

1. Resolve the property's county and incorporated city from the address. Do not infer that a mailing city is the taxing jurisdiction when the property may be unincorporated.
2. Check the current customary allocation for that county using a recent California customary-practices guide from a title company. Treat the guide as a market custom, not a binding rule.
3. Verify county documentary transfer tax and any additional city real-property transfer tax against the county recorder, city, or another official government source. Use the current title-company guide's city-transfer-tax column as the screening list: add a separate `City Transfer Tax` row only when the property's incorporated city is explicitly listed there and the current rate can be verified. If the city is absent or the city column is blank, omit that row.
4. Apply the purchase contract when it states who pays; a negotiated contract overrides custom. Otherwise use the verified local custom.
5. Put only the seller's share in seller deductions: seller pays = 100%, split = 50% unless a different split is supplied, buyer pays = 0%. For tiered city taxes, apply the correct sale-price tier.
6. Keep owner's title policy separate from a lender's title policy. A buyer's lender policy is not a seller deduction unless the contract expressly makes it one.
7. Record jurisdiction, source date, rate, and allocation in the internal calculation or source notes. Keep the client-facing sheet concise unless the user asks to see sources.

If allocation or rate cannot be verified, leave the seller amount unconfirmed rather than assuming the seller pays. Always describe these allocations as customary and negotiable.

California's base documentary transfer tax is commonly stated as `$0.55 per $500` (`$1.10 per $1,000`). A general-law city's allocation or credit within that base tax is not an additional seller charge and must not be displayed as a separate city fee. Only a separately imposed city transfer tax belongs in the `City Transfer Tax` row.

Do not manufacture a city transfer fee by splitting the base documentary transfer tax. For Los Altos, use the applicable Santa Clara County documentary transfer tax and omit a separate Los Altos city transfer fee unless a current official source establishes one. Because city lists and rates can change, recheck the current guide and official source rather than treating the 2023 list as permanent.

When an escrow/title estimate is supplied, use its actual escrow and owner's-policy amounts instead of a generic formula. Do not include a `Franchise Tax Assistance Fee` in the client estimate unless the user explicitly asks for it.

### Title-policy and escrow rate calculation

Do not estimate title insurance or escrow from a universal percentage when the title company or policy product is known. Identify the underwriter/title company, policy form, applicable California regional rate book, transaction type, and sale-price tier, then use the exact published table amount or current company calculator. Title premiums are filed rates and differ by insurer and policy form; an EAGLE owner's policy is not interchangeable with a standard owner's policy. Escrow fees may use discrete sale-price tiers rather than a continuous formula, so do not interpolate between tiers unless the published schedule instructs it.

For the current First American California residential schedule, a `$1,200,000` EAGLE Owner's Policy is `$3,020`, and a residential sale amount above `$1,150,000` through `$1,250,000` uses an escrow fee of `$2,100`. Treat these as product- and schedule-specific examples, not permanent statewide defaults. Recheck the effective rate book or calculator for the transaction date. If the company/product is unknown, label a generic amount as preliminary and replace it as soon as a quote is available.

For First American California Region 3 (Alameda, Contra Costa, Marin, San Francisco, San Mateo, and Santa Clara Counties), the published 2026 residential resale guide may be used for an automatic estimate without an IgniteRE account. Calculate the Standard Owner's Basic Rate from the official tiered schedule, rounding each `$10,000 or portion` step upward and then rounding the result upward to the next dollar. Estimate the EAGLE Owner's Policy at `110%` of that rounded Standard Basic Rate, again rounding upward. Use the published residential sale escrow brackets rather than a percentage; the Region 3 basic escrow fee is `$2,500` above `$2,000,000`. Label these amounts `Estimate`, preserve the effective dates, and let an actual quote override them.

The calculator must apply the locality rules rather than treating these fees as statewide seller charges. Under the customary allocation profile currently used by the calculator, Santa Clara County assigns the sale escrow fee and owner's title policy to the seller; Alameda, Contra Costa, Marin, San Francisco, and San Mateo Counties assign those two items to the buyer, so their seller deduction is `$0`. County documentary transfer tax remains a seller item except where a consolidated city/county schedule applies, such as San Francisco. Add a separate city transfer-tax row only for a city explicitly present in the maintained city-tax table; calculate the correct price tier and only the seller's customary share. Omit the row for unlisted cities, including Los Altos. The signed purchase contract and a current official quote always override customary allocation.

For a city tax customarily split 50/50, preserve both figures in the calculator: `Value` is the full city tax, `Paid by` is `Buyer / Seller 50%`, and `Amount` is the seller's half. Do not put only the seller half in `Value`, because that obscures the allocation. In the supplied 2023 Old Republic customary-cost table, Albany, Alameda, Emeryville, Hayward, Piedmont, San Leandro, Berkeley, Oakland, El Cerrito, Richmond, Hillsborough, San Mateo, Palo Alto, Mountain View, and San Jose are 50/50 allocations; San Rafael is seller-paid. Apply each listed price boundary exactly. Berkeley changes from `$15/$1,000` to `$25/$1,000` above `$1,800,000`. Oakland uses `$10`, `$15`, `$17.50`, and `$25` tiers. Richmond uses `$7`, `$12.50`, `$25`, and `$30` tiers. San Jose includes the existing `$3.30/$1,000` city tax. Effective July 1, 2025, the additional Measure E tax is exempt through `$2,300,000`, then uses `$7.50/$1,000` above `$2,300,000` through `$5,000,000`, `$10/$1,000` above `$5,000,000` through `$10,000,000`, or `$15/$1,000` above `$10,000,000`; split the combined total equally. The next CPI threshold adjustment is scheduled for July 1, 2030. Thus `$2,200,000` produces only the base tax and a `$3,630` seller share, while exactly `$5,000,000` produces a `$54,000` combined total and a `$27,000` seller share.

### Debt and liens

- First mortgage payoff
- HELOC or second mortgage payoff
- Prepayment, reconveyance, lien, judgment, or other payoff charges

### Gain or investment basis

- Original purchase price
- Capital improvements/remodeling included in basis
- Purchase-side closing costs included in basis
- Depreciation, casualty adjustments, or other basis changes only when supplied by the seller or tax adviser

## Calculations

Use signed amounts consistently. Present deductions as positive client-facing line items, while formulas may subtract them.

`Selling and closing costs = sum of all applicable sale, closing, preparation, credit, repair, and proration costs`

Exclude listing-agent-paid services from this sum even when they are displayed on the client-facing sheet.

`Net before debt payoff = sale price - selling and closing costs`

`Estimated cash to seller = net before debt payoff - mortgage/HELOC/other lien payoffs`

`Estimated adjusted basis = purchase price + supplied basis-eligible acquisition costs + supplied capital improvements + other supplied basis adjustments`

`Estimated gain or loss before tax = sale price - selling expenses - estimated adjusted basis`

Do not subtract mortgage payoff when calculating gain; debt payoff affects cash proceeds, not gain. Do not label gain as taxable gain unless qualified tax inputs and rules have been supplied and verified.

## Missing-data behavior

- If debt payoff is unknown, calculate `Net before debt payoff`, but show `Estimated cash to seller: To confirm`.
- If purchase price or material basis inputs are unknown, do not show a numeric gain. Show `Estimated gain/loss: To confirm`.
- Omit optional costs confirmed as not applicable, including HOA fees for a non-HOA property, a city transfer fee where none exists, or a seller title/escrow charge customarily paid entirely by the buyer. Do not show zero-value rows in the client-facing output.
- Identify preliminary amounts as `Estimate` and missing amounts as `To confirm`; do not use zero as a placeholder.

## Recommended Excel structure

Use one polished summary sheet for a focused estimate. Put editable assumptions in a clearly marked input column, calculated amounts in a separate column, and formula-driven headline results at the top. Add a second `Notes & Sources` sheet only when there are multiple quotes, jurisdictional rates, or explanatory assumptions worth preserving.

Use formulas rather than typing calculated totals. Keep the itemization short enough for a seller to understand. Do not expose internal audit clutter on the client-facing area.

Place any `Listing Agent pays` section outside the seller-cost calculation block and visually separate it from seller deductions.

## Recommended webpage/PDF structure

Use a single printable page when the itemization fits. Provide headline cards, a grouped cost table, subtotal lines, a short assumptions/status block, and the disclaimer. Optimize the webpage for desktop, mobile, and print. Avoid implying online acceptance, payment, or legally binding approval unless the user separately requests and authorizes such functionality.

When Excel, webpage, and PDF versions exist, Excel is the calculation source of truth. Regenerate the webpage and PDF after every accepted input change so all three versions show identical assumptions, fees, totals, and payer treatment.
