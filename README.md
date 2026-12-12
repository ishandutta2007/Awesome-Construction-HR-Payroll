# Awesome-Construction-HR-Payroll

## Top Construction HR & Payroll Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Certified Payroll, Field Time Tracking & Self-Hosted Construction HR Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Construction HR & Payroll**. These tools help contractors manage field crews, track hours against projects, and run payroll that handles union rates, prevailing wage, and certified payroll reporting—covering everything from commercial construction ERPs to open-source platforms that treat construction-specific payroll as a first-class problem.

**Examples** include Foundation Software, Viewpoint Vista, CMiC, Sage 100 Contractor, Procore, ClockShark, and exaMath (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted construction payroll, open-source field time tracking, and community-driven HR tooling—ideal for contractors seeking to avoid per-employee SaaS fees that compound across field headcount. The open-source landscape is genuinely nascent but functional: **exaMath** is purpose-built for construction payroll with union/prevailing wage logic , **SSC Payroll** handles multi-company construction groups in Odoo , and **Frappe HR** provides a general HRMS foundation that can be extended for construction use .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Sage 100 Contractor](https://www.sage.com/)** | Construction accounting with payroll, job costing, certified payroll, and field time tracking for small to mid-sized contractors. | Starts ~$115/user/month (estimated; quote-based by modules & deployment) | No direct free trial (live demos only; 3rd-party cloud hosts offer ~30-day hosted test drives) | ~$13.4B–$13.9B market cap (£2.783B FY26 revenue, Sage Group) |
| **[Viewpoint Vista](https://www.viewpoint.com/)** | Enterprise construction ERP with payroll, HR, job costing, certified payroll, and field time integration for mid-market to large contractors. | Quote-based (enterprise annual contracts typically $10,000+/year) | No free tier or free trial (live demo & scoped quote via sales) | ~$12B–$12.7B market cap (~$3.59B FY25 revenue, Trimble; Viewpoint acquired for $1.2B) |
| **[Procore](https://www.procore.com/)** | Construction management platform with payroll integrations, field time tracking, daily logs, and job costing. | Starts ~$10,000–$15,000+/year (ACV-based; includes unlimited users) | No self-serve free trial (guided demo/sandbox via sales; free network/bid board tools only) | ~$11.5B–$12B market cap (~$1.32B annual revenue) |
| **[Foundation Software](https://www.foundationsoft.com/)** | Construction accounting and payroll built for specialty and general contractors (certified payroll, union reporting, job costing). | Starts ~$500/month (estimated entry-level; modular quote-based) | No free tier or free trial (custom live software demo only) | >$2B target valuation (>$200M est. annual revenue) |
| **[ClockShark](https://www.clockshark.com/)** | Field time tracking with GPS time clock, scheduling, job costing, and payroll integration for construction crews. | Starts $40/month base + $9/user/month (Standard); Pro starts $60/mo + $11/user/mo | 14-day free trial (full Pro plan features, no credit card required) | ~$134M–$188M est. valuation (~$27M est. ARR) |
| **[CMiC](https://www.cmicglobal.com/)** | Enterprise construction ERP with financials, project management, HR, and payroll capabilities for general contractors. | Quote-based (enterprise ERP; typically $15,000+/year by modules & users) | No free tier or free trial (personalized product demo via sales) | ~$75M–$140M est. annual revenue (private) |
| **[ExakTime](https://www.exaktime.com/)** | Field time and attendance for construction with rugged time clocks, mobile apps, GPS/geofencing, and payroll export. | Starts $9/user/month (Time Essential, billed annually + base fee); Time + Payroll starts $20/user/mo | Custom free trial (no fixed public trial days; requires demo/consultation to provision) | ~$20.6M–$30.9M est. annual revenue (Arcoro parent) |

## Open-Source GitHub Projects

- **[exaMath](https://github.com/ikantkode/exaMath)**  
  **The most purpose-built open-source construction payroll platform.** **Full-stack multi-tenant construction accounting** with dedicated payroll for office and field staff . **Wage type support is construction-specific**: **Union** (wages paid per period, benefits paid monthly), **Prevailing** (combined wage + benefit), and **Private** (combined) . **Field worker payroll** assigns workers to projects, logs hours, and tracks payroll per wage type with auto-calculated wages/benefits . **Office payroll** handles W2/1099, salary, bonuses, deductions, and union tracking . **Schedule of Values** with CSI codes, status workflow, and Excel export . **Timesheets** track labor hours per project . **Multi-tenant** with Owner/Manager/Crew roles. **Express.js/TypeScript/Prisma/PostgreSQL**; Docker Compose deployment . **Best for contractors wanting a self-hosted platform** that understands union and prevailing wage rules without per-employee licensing.

- **[SSC Payroll (Odoo)](https://github.com/Znad-Odoo-DEV/ssc_payroll)**  
  **The most complete open-source construction payroll module for Odoo.** **Odoo 18 native module** for multi-company construction groups . **Attendance-driven payroll**: labour and staff payroll driven by daily attendance sheets, with configurable period cycles (e.g., 21st to 20th) . **Overtime split** into regular-day and off-day hours priced at their own rates . **Per-project cost distribution**: every payslip spreads its days and overtime over the projects the employee actually worked on, with a share-per-project chart . **Salary batches** for WPS/cash with approval flow and project roll-up . **Employee expenses** (advances, loans, fines, end-of-service) with instalment plans . **OWL payroll dashboard** with period KPIs and drill-downs . **Six security groups** split between labour/staff and officer/manager, plus multi-company record rules. **LGPL-3** licensed . **Best for organizations already on Odoo** wanting construction payroll with project distribution without leaving the ERP.

- **[Frappe HR](https://github.com/frappe/hrms)**  
  **The most mature open-source HRMS foundation that can be extended for construction.** **GPL-3.0**, Python/Frappe Framework . **13+ modules**: employee lifecycle, leave, attendance with geolocation check-in/check-out, expense claims with multi-level approvals, performance management, and **payroll & taxation with salary structures and income tax slabs** . **Mobile app** for field check-in/check-out and leave approvals . **Seamless ERPNext accounting integration** . **Trade-off**: general-purpose, not construction-specific—union/prevailing wage logic requires custom fields or extensions . **Best for contractors wanting a proven HRMS foundation** they can customize for construction payroll needs, rather than a purpose-built construction tool.

### Additional Strong Open-Source Options

- **hrkit** — **Folder + SQLite-backed local HR app** running entirely on a laptop with no server or Docker . Modules include Employees, Leave, Attendance, and **Payroll**; opt-in modules let you disable what you don't need . **Best for very small contractors or office managers** wanting a zero-infrastructure HR/payroll starting point—not construction-specific.
- **Batistack** — **French ERP for BTP (construction)** with HR module covering **paie automatisée, contrats électroniques, gestion des pointages, notes de frais, DPAE** . Laravel 12/PHP 8.2+, MIT licensed . **Best for French construction companies** needing localized payroll declarations (DPAE) in an open-source ERP.
- **OpenBooks** — **Open-source business suite with construction billing and payroll** . AGPL-3.0, self-hosted with zero per-seat fees . Covers HR, payroll (14-country statutory calculations), and **geofenced field clock** . **Best for contractors wanting accounting-first software** with connected construction billing and payroll.

**Frameworks for building custom systems**: Choose **exaMath** for purpose-built construction payroll with union/prevailing wage logic , **SSC Payroll** if you're already on Odoo and need per-project cost distribution , or **Frappe HR** as a foundation to customize for construction. For French construction firms, **Batistack** provides localized DPAE payroll declarations.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Construction payroll platforms handle sensitive employee PII including bank details, tax IDs, and union membership; enforce encryption at rest and in transit, role-based access, and compliance with applicable labor regulations (Davis-Bacon, state prevailing wage laws, union agreements).
- **Construction payroll is not generic payroll.** It must handle **union benefits paid on separate cycles**, **prevailing wage rates**, **certified payroll reporting**, and **project-level cost distribution**—features that generic HRMS platforms lack. **exaMath is the only open-source project explicitly built around construction wage types** (Union, Prevailing, Private) . **SSC Payroll solves per-project cost distribution for Odoo users** but requires Odoo 18. **Frappe HR is a solid HRMS foundation** but needs customization for union/prevailing wage logic . **Commercial platforms (Foundation, Viewpoint, CMiC) are quote-only** and priced for contractors with dedicated accounting staff. **Validate whether you need purpose-built construction payroll (exaMath, SSC Payroll) or a customizable HRMS foundation (Frappe HR)** before committing.

---

**Made for construction accountants, payroll managers, and contractors building field workforce infrastructure.**  
Let's make construction HR and payroll more open, compliant, and field-friendly.
