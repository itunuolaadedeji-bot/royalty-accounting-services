# Royalty Accounting Services

This Clarity smart contract handles royalty payment workflows for authors, musicians, patent holders, and content creators. Publishers and platforms track sales, calculate earnings based on agreed rates, generate payment statements, and record distributions through transparent on-chain records.

## Sales to Payment Flow

Recipients register with their royalty rate percentage (validated up to 100%) and designated payment address. Sales get recorded with product identifiers, amounts, and seller information - each sale receives a unique ID for traceability. Royalty calculations take total sales for a period and apply the recipient's rate, storing both the calculation method and result on-chain.

Payment statements link to specific periods with amount due and calculated due dates. Statement status starts as pending and transitions to paid when distributions are recorded. The contract prevents duplicate payments by checking status before recording distributions. Transaction references store external payment system identifiers for reconciliation.

## Implementation Rationale

Using principal-based recipient mapping since principals naturally serve as unique identifiers. Separate nonces for sales and payment distributions track independent sequences. Composite keys for calculations and statements allow multiple periods per recipient. The automatic royalty calculation applies rates consistently without manual intervention, reducing errors common in traditional royalty accounting systems.
