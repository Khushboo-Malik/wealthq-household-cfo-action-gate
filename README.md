# Household CFO Tax-Drag & Approval Guardrail (WealthQ Concept)

> **Prototype note:** I was checking out WealthQ's autonomous household CFO vision and realized that pairing AI portfolio suggestions with deterministic exit-load, STCG vs LTCG tax-drag, and approval gates would prevent costly redemptions before users confirm. So I built this quick prototype on sample data to show how it fits right into WealthQ. Would love to hear what you think!

An unofficial concept prototype by **Khushboo Malik** for **WealthQ**.

## What it does
- Evaluates autonomous household CFO rebalance proposals across Mutual Funds, Gold ETFs, and EPF before user sign-off.
- Checks 1-year exit-load cliffs, Indian STCG (20%) vs LTCG (12.5% above the INR 1.25L exemption) tax drag, and lock-in constraints.
- Enforces an explicit human approval gate and idempotent order-intent keys (`wq_intent_...`) so retried executions never double-redeem units.

## Live Demo
https://khushboo-malik.github.io/wealthq-household-cfo-action-gate/
