<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
    <img alt="Ahmed Taher, full-stack engineer in Cairo" src="assets/banner-light.png" width="880">
  </picture>
</p>

<p align="center">
  <a href="https://ahmed-taher-full-stack.pages.dev/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/ahmed-taher-salah/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:ahmed.taher.salah.1@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://wa.me/201143788004">WhatsApp</a>
</p>

## About

I'm a full-stack developer in Cairo. My base is .NET and Angular, with React and Flutter when a project calls for them. I graduated in 2024, and since then I've been building complete systems that people run every day: ERP, point of sale, booking platforms and fleet management.

The systems below are real builds; some carry demo data. Five are online with a link you can open. The rest are private builds or team projects.

## Selected work

### ERP for trading and distribution

<a href="https://erp-next-system.vercel.app"><img src="assets/shots/erp.jpg" width="720" alt="ERP dashboard"></a>

Sales, purchasing, stores, cashboxes and banks, partners and drivers, expenses, payroll, chart of accounts, journal entries and financial statements, with per-user permissions in Arabic and English. A React 19 front end over a .NET API, with live updates over SignalR.

`.NET 10` `React 19` `SignalR` &nbsp;·&nbsp; **[Live demo](https://erp-next-system.vercel.app)**

### Booking platform for hijama and massage centers

<a href="https://higamaplatform.com"><img src="assets/shots/higama.jpg" width="720" alt="Hijama booking platform"></a>

One platform for several centers: a client picks the service, day and time and books, the admin runs bookings, services, specialists and gallery, and each doctor sees their own bookings. Laravel backend with a React and TypeScript front end, Arabic RTL, Vodafone Cash payment with proof of transfer.

`Laravel` `React` `TypeScript` `MySQL` &nbsp;·&nbsp; **[Live site](https://higamaplatform.com)** &nbsp;<sub>the live site runs the single-center build; the multi-center platform is on staging</sub>

### Pharmacy management system

<a href="https://pharmacy-ms.runasp.net"><img src="assets/shots/pharmacy.jpg" width="720" alt="Pharmacy management system"></a>

Barcode point of sale that picks batches first-expiry-first-out, an atomic stock guard, prescriptions with a second-pharmacist review for controlled medicines, cashier shifts with a daily closing, and stock that tracks expiry and damage.

`.NET 10` `Angular` `SQL Server` &nbsp;·&nbsp; **[Live build](https://pharmacy-ms.runasp.net)** &nbsp;<sub>sign in with a user account</sub>

### Supermarket management system

<a href="https://supermarket-ms.runasp.net"><img src="assets/shots/supermarket.jpg" width="720" alt="Supermarket management system"></a>

A Windows cashier with an Angular management dashboard, running on a server and database inside the store so selling never depends on the internet. Several warehouses and several cashier terminals.

`ASP.NET Core` `Angular` `Windows POS` &nbsp;·&nbsp; **[Live build](https://supermarket-ms.runasp.net)** &nbsp;<sub>still being set up</sub>

### Driver and vehicle management

<a href="https://driver-management.pages.dev"><img src="assets/shots/fleet.png" width="720" alt="Driver and vehicle management"></a>

A Flutter app with three roles: super admin, vehicle owner and driver. It records trips, fill-ups and expenses, and each role sees only what is theirs, with one permission map driving the sidebar, the routes and the data. An Angular web build of the same product ships with it.

`Flutter` `Dart` `Angular` &nbsp;·&nbsp; **[Web build](https://driver-management.pages.dev)** &nbsp;·&nbsp; **[Code](https://github.com/AhmedTaher2002/driver-management)** &nbsp;<sub>in development</sub>

## Also built

**ERP for contracting companies** &nbsp;<sub>private demo</sub><br>
26 modules in a modular monolith, Clean and Hexagonal inside each module, with architecture tests that keep the code inside the design. Arabic RTL and English, six themes, light and dark.

**Fitness platform in microservices** &nbsp;<sub>team project</sub><br>
Eight services and an API gateway: authentication, profiles, workouts, nutrition, progress, a smart coach and notifications, each with its own database and talking through RabbitMQ events. .NET 8, EF Core, CQRS through MediatR, DDD, running on Docker Compose.

**Hotel reservations** and an **online examination system** &nbsp;<sub>team projects, in the repositories below</sub>

## Stack

- **Backend**: ASP.NET Core on .NET 8 and 10, EF Core, Clean Architecture, JWT, SignalR, Hangfire for scheduled work, and Laravel where the project is PHP.
- **Frontend**: React 19 with Vite and TypeScript; Angular with standalone components, signals, Material and Tailwind; Arabic and English with RTL and LTR.
- **Mobile**: Flutter and Dart, offline-first apps.
- **Data**: SQL Server, PostgreSQL, MySQL and SQLite, EF Core migrations, T-SQL for reporting.
- **Shipping**: Docker, GitHub Actions, Cloudflare Pages, Vercel, IIS and MonsterASP.

## How I work

1. **I learn the business.** Who uses the system, what slows the work down today, and which numbers you are judged on.
2. **Document and design.** Requirements, architecture and the database design before the first line of code.
3. **Build in stages and test.** Each stage lands on a link you can try yourself, with automated tests for the logic and the integration.
4. **Hand over and stay on.** The code is fully yours, and I stay on for changes and expansion.

I use AI agents for analysis, documentation, code generation and tests, and they review my work. That is where the speed comes from, but the decisions and the final review are mine, and code ships after it has been tested.

## Repositories

| Repository | What it is |
| --- | --- |
| **[driver-management](https://github.com/AhmedTaher2002/driver-management)** | The Flutter driver and vehicle app, with its Angular web build |
| **[ahmed-taher-portfolio](https://github.com/AhmedTaher2002/ahmed-taher-portfolio)** | Source of the portfolio site: HTML, CSS and JS with a 3D hero |
| **[Online_Quiz_System](https://github.com/AhmedTaher2002/Online_Quiz_System)** | Course and exam platform: ASP.NET Core 8 API with a React and TypeScript front end |
| **[Hotel_Reservation_System](https://github.com/AhmedTaher2002/Hotel_Reservation_System)** | Hotel reservations in ASP.NET Core, split into domain, persistence, services and presentation |
| **[JSB_Test](https://github.com/AhmedTaher2002/JSB_Test)** | A small store API: products and orders, EF Core code-first, stock checks and order totals |

## Contact

<p align="center">
  <a href="mailto:ahmed.taher.salah.1@gmail.com">ahmed.taher.salah.1@gmail.com</a> &nbsp;·&nbsp;
  <a href="mailto:ahmedtaheersalah@gmail.com">ahmedtaheersalah@gmail.com</a><br>
  <a href="https://wa.me/201143788004">+20 114 378 8004</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/ahmed-taher-salah/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/AhmedTaher2002">GitHub</a>
</p>

<p align="center"><sub>Cairo, Egypt &nbsp;·&nbsp; <a href="https://ahmed-taher-full-stack.pages.dev/?lang=ar">الموقع بالعربية</a></sub></p>
