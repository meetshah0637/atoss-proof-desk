# Shift Swap Assistant (concept prototype)

An employee cannot work a shift. The assistant finds who can cover it, checks the working time rules, and the manager approves with one click.

**Live prototype:** https://meetshah0637.github.io/atoss-proof-desk/

**Not an official ATOSS product and not affiliated with ATOSS.** Built from public information as a working sample for the Working Student Product Marketing Management application. The roster, names and the forklift licence rule are made up for the demo.

## Why this idea

- ATOSS announced its WFI Agent on 1 December 2026. The announcement shows vacation requests being checked against staffing needs, qualifications and contracts, with approval by authorised people. It does not mention shift swaps.
- Competitors already offer swaps with rule checks (Quinyx, WorkJam, Workforce.com).
- Working time rules are a real problem. German law requires 11 hours of rest between shifts, and a test of ATOSS's small business product Crewmeister found no warnings for maximum hours, breaks or the 11 hour rest period.

## What the demo checks

For every colleague it checks: rest between shifts (11 hours), weekly hours (48 hour limit), and the qualification a shift needs. Colleagues who fail are blocked with the reason. The manager approves or declines, and approving updates the roster.

## How it is built

One self contained `index.html`. No build step, no libraries, no API keys. The checks are fixed rules, not AI.

Concept by Meet Shah.
