# Manufacturing Database Creation and Data Migration

Relational database design and Excel-to-SQL Server migration for manufacturing operations, covering normalized schema design, data standardization, inventory and scheduling triggers, and quality tracking.

## Project Overview
Manufacturing records—spanning suppliers, raw material batches, machines, customer orders, production schedules, and quality inspections—were previously stored in flat Excel spreadsheets, causing duplicate entries, inconsistent units/dates, unlinked inventory, and machine double-bookings. This project migrates those records into a normalized SQL Server relational database with automated business-rule enforcement.

## Database Schema
* **`SUPPLIERS` & `CUSTOMERS`:** Master tables storing deduplicated supplier and customer records.
* **`RAWMATERIALS` & `MATERIALINVENTORY`:** Tracks standardized material grades, units (`KG`, `M`, `PCS`, `FT`, `SQ_FT`, `LBS`), initial quantities, and real-time remaining stock per batch.
* **`MACHINES`:** Stores equipment details, machine types, plant identifiers (`P1`, `P2`), and latest maintenance dates.
* **`PRODUCTIONORDERS`:** Tracks customer orders, components, quantities, scheduled start/end timestamps, assigned machines, and workflow statuses.
* **`PRODUCTIOMATERIALUSAGE`:** Links production orders to consumed raw material batches and quantities.
* **`EMPLOYEES` & `QUALITYCHECKS`:** Tracks quality inspectors and pass/fail inspection timestamps tied to production runs.
* **`MaterialLowStockLog`:** Audit log capturing automatic reorder alerts when batch inventory drops below threshold levels.

## Key Data Cleaning & Migration Steps
* **Entity Standardization:** Standardized inconsistent supplier names (e.g., `PlasticPro`, `Steel Corp`) and normalized measurement units to uppercase codes (`KG`, `M`, `PCS`, `FT`, `SQ_FT`, `LBS`).
* **Date & Numeric Parsing:** Converted mixed date formats (`dd-mm-yy` and `mm-dd-yy`) using `TRY_CONVERT` and stripped currency/formatting characters (`$`, `,`) from quantity fields.
* **ID Normalization:** Cleaned inconsistent production order codes (standardizing `/`, `_`, and `-` delimiters) and extracted plant prefixes (`P1`, `P2`) from machine names.

## Automated Triggers & Constraints
* **Quality Failure Rework (`updateProductionStatus_onfail`):** Automatically updates a production order's status to `Rework Required` when a quality inspection is logged as `Failed`.
* **Real-Time Inventory Deduction (`trg_updatematerialRemaining`):** Adjusts `REMAINING_QUANTITY` in `MATERIALINVENTORY` on material usage inserts/updates and rolls back transactions if stock is insufficient.
* **Machine Overlap Prevention (`trg_CheckMachineSchedule`):** Blocks new or updated production schedules if the assigned machine is already booked during an overlapping time window.
* **Low-Stock Alerting (`TRG_LOWSTOCK`):** Logs a reorder alert in `MaterialLowStockLog` whenever remaining batch stock falls below `500` units.

## Source Dataset Dictionary
* **Suppliers & Materials:** `SupplierID`, `SupplierName`, `RawMaterialBatchID`, `MaterialName`, `MaterialGrade`, `InitialQuantity`, `Unit`, `ReceiveDate`
* **Machines:** `MachineID`, `MachineName`, `MachineType`, `LastMaintenanceDate`
* **Orders & Scheduling:** `CustomerOrderID`, `CustomerName`, `OrderDate`, `ProductionOrderID`, `ComponentToProduce`, `QuantityToProduce`, `ScheduledStart`, `ScheduledEnd`, `Status`
* **Usage & Quality:** `MaterialUsedBatchID`, `QuantityUsed`, `QualityCheckID`, `CheckTimestamp`, `Result`, `InspectorName`, `Notes`
