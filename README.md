<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
  <img alt="Phạm Hoàng Phúc — Understand the problem. Build with care." src="banner-light.svg" width="100%">
</picture>

I'm **Phúc**, a Software Engineering student at **FPT University**, based in Ho Chi Minh City, Vietnam. I enjoy turning business rules into clear workflows, then following them through implementation and testing.

My interests sit across **requirements analysis, Java backend development, and software quality**. I use academic projects to explore how those disciplines connect.

## Selected work

### [SafeBox ↗](https://github.com/PhamPhuc0310/Self-Storage-Facility-Rental-and-Management-System)

**Self-storage rental & facility management · Academic team project**

A system connecting reservations, payments and handover across five operational roles. Its workflows cover rental operations, renewal, overdue handling and reporting.

- **Business rules:** deposit-first scheduling, governed rental policies and inspection-based returns.
- **Engineering:** role-scoped operations, REST APIs, database migrations and regression tests.
- **Documentation:** local setup instructions, test scope and team contribution workflow.

`Java 21` · `Spring Boot` · `SQL Server` · `REST APIs`

[Explore the repository](https://github.com/PhamPhuc0310/Self-Storage-Facility-Rental-and-Management-System) · [Local setup & verification](https://github.com/PhamPhuc0310/Self-Storage-Facility-Rental-and-Management-System/blob/main/TEAM_SETUP.md)

<details>
<summary>Engineering details</summary>

The project includes payment and handover ownership checks, renewal and overdue governance, and an early-return calculation that follows approved policies and the inspection/settlement workflow. Java regression tests use mocks/H2 by default; real SQL tests are opt-in. Browser smoke checks and their scope are documented in the repository.

</details>

---

### [Wine House ↗](https://github.com/PhamPhuc0310/PRJ301-Wine-Ecommerce)

**Wine e-commerce & brand management · PRJ301 academic project**

A Java web application covering product discovery, checkout, order tracking and administration, built with MVC-V2 and a Front Controller.

- **Data integrity:** transactional checkout, stock locking, price snapshots and rollback on failure.
- **Application rules:** controlled order-state transitions, ownership checks and purchase-based reviews.
- **Scope:** simulated payments; the repository documents setup, design decisions and known limitations.

`Java` · `JSP / Servlet` · `JDBC` · `SQL Server`

[Explore the repository](https://github.com/PhamPhuc0310/PRJ301-Wine-Ecommerce)

<details>
<summary>Engineering details</summary>

Checkout stores one effective-price snapshot across order details and payments. Order transitions enforce the documented lifecycle, while cancellation and stock updates run within a transaction. Payments are simulated within the academic scope.

</details>

## What keeps me curious

How a small business rule changes an entire workflow. Where an edge case becomes a bug. How a clear requirement makes software easier to build, test and explain.

I want to keep improving at asking precise questions, documenting decisions and checking that the implementation matches the intended behavior.

## Working toolkit

| Area | Topics & tools |
| :--- | :--- |
| Requirements | Business rules, use cases, workflow analysis |
| Development | Java, Spring Boot, JSP/Servlet, REST APIs |
| Data & delivery | SQL Server, JDBC, Git, GitHub, Maven |

---

**Let's connect** · [Email](mailto:phamhoangphuccpag@gmail.com) · [GitHub](https://github.com/PhamPhuc0310)
