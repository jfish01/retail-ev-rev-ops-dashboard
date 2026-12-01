# EV Service Ops & Revenue: a health monitor and revenue engine for an EV service shop

An operations and revenue dashboard I designed and built with Claude for an independent EV service and repair business. It pulls leads, appointments, jobs, staff hours, memberships and costs into one view, then turns them into a prioritized daily action list to grow revenue and protect margin.

It's modeled on the lead-to-customer system I built in a fractional Customer Experience and Sales Ops role (New → Quoted → Scheduled → Completed), and it's built as a template that can be tailored to any multi-bay service business.

> All customers, staff, accounts and numbers in this dashboard are **sample data**.

![Tabs at a glance](screenshots/tabs.png)

## Live demo

Available on request. This repository holds screenshots only.

## What it does

| View | What it answers |
|---|---|
| **Focus** | How healthy is the business today? Headline KPIs, before/after impact of the lead system, and auto-generated focus cards with industry benchmarks |
| **Queue** | What should the team do today? A prioritized action list (quote leads, chase quotes, confirm appointments, fill open hours, rebook due customers, renewals, win-backs) with value, owner and due date |
| **Ops Cost** | Where does the money go? Revenue-to-profit waterfall, cost lines to watch, break-even and acquisition cost |
| **Growth/Sales** | Will we hit the month? Goal pace, month-end forecast and the gap to close, plus memberships, upsell attach rate and fleet/B2B accounts |
| **PPS** | Which services make money? Gross profit per job and per labor hour, and a service mix matrix |
| **Team** | Are people busy and profitable? Technician clocked vs worked vs billed hours, labor cost and profit per hour; front office close rates and revenue per $1 of payroll |
| **Inbound Leads** | How fast and how well do we convert? Funnel, source performance and every active lead with its next step |
| **Customers & Schedule** | Who's coming in and who's due? Weekly calendar with capacity, customer list and full customer profiles |
| **What-if planner** | What happens if we change prices, ads, staffing or service mix? Sliders model monthly revenue, profit and capacity |
| **Trend** | Weekly revenue, gross profit, leads and bookings |

### Highlights
- **A next step for every lead and customer.** The Queue and each customer profile suggest the highest-value next action.
- **Speed to lead built in.** Tracks first reply, time to quote and inquiry-to-scheduled, benchmarked against lead response research.
- **Profit per labor hour, not just revenue.** Shows which services earn the most for the shop's real constraint: technician time.
- **Plan before you spend.** The what-if planner flags when a growth plan would run out of technician capacity.
- **Benchmarks with sources** on margins, technician productivity and comeback rates.

## Screenshots

| Focus | Daily action queue |
|---|---|
| ![Focus](screenshots/focus.png) | ![Queue](screenshots/queue.png) |

| Growth and sales vs goal | Team time, cost and profit |
|---|---|
| ![Growth/Sales](screenshots/growth-sales.png) | ![Team](screenshots/team.png) |

| What-if planner | Customer profile |
|---|---|
| ![What-if planner](screenshots/what-if.png) | ![Customer profile](screenshots/customer-profile.png) |

## How it's built
- One self-contained HTML file (vanilla JavaScript and SVG charts, no frameworks).
- Designed by me: KPIs, lead stages and scoring logic, action rules, cost model and planner. Code built with [Claude](https://claude.ai).
- Data sources modeled: Salesforce, Intercom, a shop management system, time clock/payroll and accounting.
- Goals and checked-off actions are saved in the viewer's browser only. Nothing is sent anywhere.

## Make it your own
The template can be tailored to:
- your service menu, prices and labor times
- your lead sources, stages and follow-up rules
- your team, pay rates and schedules
- your monthly goals and cost lines

## About
Built by **James Fisher**: Customer Experience, sales operations and revenue growth.
[LinkedIn](https://www.linkedin.com/in/james-m-fisher)
