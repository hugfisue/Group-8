# Mike's Motorboats — Database Design & Implementation (Group 8)

Coursework submission for **(6G4Z0041_2627_9FHU) - Databases (`1CWK100`)**, Manchester Metropolitan Joint Institute, Hubei University.

## Project Overview

This project designs and implements a relational database system in **MySQL 8.0+** for **Mike's Motorboats (MM)**, a coastal UK boat-hire business operating approximately 130 boats (sailboats, motorboats, and rowing boats). The system replaces MM's error-prone paper-based Boat Records, Rental Records, and parts-ordering workflow with a normalised relational schema supporting:

- **Fleet lifecycle management** — boat acquisition, categorisation by class and size, 10-year retention tracking, and disposal to local dealers.
- **Separation of reservations and rentals** — advance bookings tied to boat category (class and size) and actual boat hires tied to a specific boat, supporting both pre-booked and walk-in rentals.
- **Customer & enquiry tracking** — unique customer contact management and structured follow-up on customer enquiries.
- **Maintenance & spare-parts procurement** — prioritised repairs and routine services, parts consumption per job, purchase orders with line items, and **partial order deliveries**.

## Group Members (Group 8)

| Student Name | MMU ID | Key SQL Contributions (Tables & Queries) |
|---|---|---|
| **Junwei Hu** | `21909294` | `BoatCategory`, `Supplier`; Queries `Q1a`, `Q1f`, `Q2e`, `Q3c`, `Q4e`, `Q5f`, `Q6a`, `Q7e` |
| **Zhengyu Shi** | `21909284` | `DROP` script, `Dealer`, `Customer`, `MaintenanceJob`, `Reservation`; Queries `Q1h`, `Q2b`, `Q3d`, `Q4e`, `Q5c`, `Q6d`, `Q7f` |
| **Liyang Chen** | `21909308` | `Boat`, `Part`; Queries `Q1c`, `Q1d`, `Q2c`, `Q3b`, `Q4b`, `Q5e`, `Q6e`, `Q7b` |
| **Zhehao Li** | `21909423` | `Enquiry`, `PurchaseOrder`; Queries `Q1b`, `Q2d`, `Q3e`, `Q4d`, `Q5d`, `Q6b`, `Q7g` |
| **Lang Qin** | `21909449` | `MaintenancePart`, `Rental`; Queries `Q1e`, `Q2a`, `Q3a`, `Q4c`, `Q5a`, `Q6e`, `Q7a`, `Q7c` |
| **Kaiyue Zhao** | `21909307` | `OrderLine`, `PartDelivery`; Queries `Q1g`, `Q2f`, `Q3e`, `Q4a`, `Q5b`, `Q6c`, `Q7d` |

## Deliverables

- **`Group8.docx`** — Complete assessment report:
  - **Part 1: Systems Analysis & Design** — Executive summary, problem list, functional & non-functional requirements, MoSCoW-prioritised group Use Case Diagram (with commentary & assumptions), and Use Case Specifications.
  - **Part 2: Database Design & Implementation** — Top-down ERD, UNF–3NF normalisation of Boat Record and Rental Record, bottom-up ERD, merged final ERD, and SQL `DROP` / `CREATE` / `INSERT` / `SELECT` statements with execution screenshots.
  - **Part 3: Query Implementation** — Individual SQL queries across Sections 1–7 with output screenshots and individual learning reflections.
  - **Part 4 & Appendices** — Appendix A (Project Logbook), Appendix B (Individual UCD Attempts), Appendix C (Individual ERD Attempts), and Appendix D (Full SQL Code).
- **`Group8.sql`** — Self-contained, re-runnable MySQL 8.0+ script containing database creation, `DROP TABLE`, `CREATE TABLE`, sample + additional `INSERT` statements, `SELECT *` verification queries, and all Part 3 analytical queries.

## Database Schema (`mikes_motorboats_group_draft`)

The schema consists of **14 normalised (3NF) tables**:

| # | Table | Description |
|---|---|---|
| 1 | `BoatCategory` | Valid `Classification` × `Size` combinations (12 rows) with `FullDayRate` and `HalfDayRate` |
| 2 | `Supplier` | Boat manufacturers and alternative parts suppliers (`IsManufacturer` flag) |
| 3 | `Dealer` | Local dealers purchasing retired boats |
| 4 | `Customer` | Customer contact records with mandatory unique `Email` |
| 5 | `Boat` | Fleet records linked to manufacturer (`IsManufacturer = 1`), category, and optional disposal dealer |
| 6 | `Part` | Spare parts linked to original manufacturer and at most one distinct alternative supplier |
| 7 | `MaintenanceJob` | Repairs and routine services with `Priority` (1–3, default `2`) |
| 8 | `Reservation` | Advance bookings for a `BoatCategory`, hire duration (0.5-day increments), quoted price, and prepayment |
| 9 | `Enquiry` | Customer enquiries with contact method, follow-up date, and status |
| 10 | `PurchaseOrder` | Parts purchase orders placed with suppliers |
| 11 | `MaintenancePart` | Associative table recording parts consumed per maintenance job |
| 12 | `Rental` | Actual boat hires assigning a specific `BoatID`, linked optionally to a `ReservationID` |
| 13 | `OrderLine` | Weak entity `(OrderID, LineNo)` storing individual line items of a `PurchaseOrder` |
| 14 | `PartDelivery` | Delivery records per `OrderLine`, supporting partial deliveries of an order |

### Enforced Integrity & Business Constraints

- **C1 (Entity Integrity):** Primary keys defined on all 14 tables (including composite keys on `MaintenancePart` and `OrderLine`).
- **C2 (Unique & Mandatory Emails):** `UNIQUE NOT NULL` on `Supplier.Email`, `Dealer.Email`, and `Customer.Email` (plus non-blank check on `Customer.Email`).
- **C3 (Boat Classification & Size):** `CHECK` constraints restricting `Classification` to `Sailboat`, `Motorboat`, `Rowing boat` and `Size` to `Very large`, `Large`, `Standard`, `Small`.
- **C4 (Mandatory Manufacturer):** `Boat.ManufacturerID NOT NULL` with a composite foreign key `(ManufacturerID, ManufacturerRequired)` referencing `Supplier(SupplierID, IsManufacturer)` via a `GENERATED ALWAYS AS (1) STORED` column.
- **C5 (Default Maintenance Priority):** `MaintenanceJob.Priority TINYINT NOT NULL DEFAULT 2` with `CHECK (Priority BETWEEN 1 AND 3)`.
- **Additional Rules:** Reservation/rental customer consistency via composite FK `(ReservationID, CustomerID)`, non-negative prices/quantities, chronological date checks, and distinct alternative part suppliers (`AlternativeSupplierID <> ManufacturerID`).

## How to Run

### Prerequisites
- **MySQL 8.0+** (required for `utf8mb4_0900_ai_ci` collation, enforced `CHECK` constraints, stored generated columns, and CTEs)
- MySQL CLI, MySQL Workbench, or JetBrains DataGrip

### Execution

**Option 1 — MySQL CLI:**
```bash
mysql -u <username> -p < Group8.sql
```

**Option 2 — MySQL Workbench / DataGrip:**
1. Open `Group8.sql`.
2. Execute the entire script. It automatically creates/selects the `mikes_motorboats_group_draft` schema, drops any existing tables in foreign-key-safe order, recreates all 14 tables, inserts all case-study and additional sample records, verifies table contents, and runs all Part 3 queries.
