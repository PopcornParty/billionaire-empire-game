# BILLIONAIRE — The Empire Game

A mobile-friendly, UI-only, open-ended business empire simulation.

## Play
Open [index.html](./index.html) in a modern browser. The game has no build step and uses no external libraries. GitHub Pages deployment is configured to publish the game automatically from the `main` branch.

## Core rules
- Starting capital: £10,000
- Time: 1 real second = 1 in-game hour
- No fixed career path: grow your first business, diversify, or sell and pursue a different opportunity.
- Businesses generate revenue and operating costs every in-game hour.
- Demand and inflation shift over time and affect operating performance.

## Current systems
- Start businesses across eight sectors and seven UK/online locations.
- Business portfolio with pricing, marketing and quality controls.
- Hire employees to increase service capacity; wages accrue hourly.
- Expand businesses into additional locations.
- Sell businesses to raise capital.
- Borrow and repay loans, with hourly interest.
- Recurring seven-day client contracts, daily payments, staffing requirements and cancellation fees.
- Live economic indicators, demand shifts and estimated corporation-tax provisions.
- Automatic local save every 10 seconds, plus manual save.

## Controls
Use the Overview, Businesses, Market, Contracts, Finance, People and World tabs. Progress is stored in the current browser's local storage, so it does not automatically sync between devices.

## Validation
GitHub Actions checks the embedded JavaScript syntax and required game sections on pushes and pull requests.
