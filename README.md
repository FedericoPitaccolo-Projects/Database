# Database

University project developed during the course of Databases. The repository contains the design documentation and the SQL scripts for a database that manages the national vaccination campaign: citizens, appointments, vaccination centres, doctors, vaccines and lots.

## Repository structure

    Database/
    ├── docs/
    │   ├── design_checklist.pdf      Design checklist
    │   ├── design_schema.pdf         Delivery schema guidelines
    │   ├── project_report.docx       Project report (Italian)
    │   └── requirements.pdf          Requirements specification
    └── sql/
        ├── schema.sql                Database schema definition
        └── data.sql                  Sample data

## Database

The schema models the national vaccination campaign and is made of six tables:

| Table | Purpose |
|---|---|
| `Cittadino` | Citizens to be vaccinated (tax code, personal data, category, previous positivity, allergies) |
| `Appuntamento` | Vaccination appointments (first and optional second dose, contact mode, adverse effects, vaccine type) |
| `CentroVaccinale` | Vaccination centres with the available doses for each vaccine |
| `Medico` | Doctors, with their qualification and the centre where they work |
| `Vaccino` | Vaccine types (number of doses, interval between doses, age range) |
| `Lotto` | Vaccine lots (production and expiry dates, last allergic reaction date) |

### Schema

`sql/schema.sql` defines the tables, primary and foreign keys, and a set of `CHECK` constraints that enforce the domain rules, for example:

- an appointment must have either an email or a phone number, coherently with the chosen contact mode;
- the second dose date must be after the first one and both must be in the future;
- if an adverse effect occurred, no second appointment can be scheduled;
- the lot expiry date must be after the production date;
- the vaccine's minimum and maximum age must be consistent.

### Sample data

`sql/data.sql` populates the schema with sample data: ten citizens, ten appointments, four vaccination centres, five doctors, three vaccine types and six lots. The tax codes and personal data are fictitious.

## Documentation

The `docs/` folder collects the material produced during the project:

- `requirements.pdf` — the initial requirements and the revised, structured requirements
- `project_report.docx` — the full project report (Italian): conceptual design, glossary, E-R schema with business rules, logical design, relational schema
- `design_schema.pdf` — the delivery schema guidelines provided by the course
- `design_checklist.pdf` — the checklist used to verify the design

The project follows the standard three-phase structure of the course: conceptual design (E-R schema + business rules), logical design (volume and operation tables, redundancy analysis, restructuring, relational schema) and implementation (DDL and DML).

## How to use it

1. Create a database on your DBMS (MySQL, PostgreSQL, ...).
2. Run `sql/schema.sql` to create the tables.
3. Run `sql/data.sql` to load the sample data.

Both scripts are wrapped in a transaction (`begin; ... commit;`), and `schema.sql` drops the existing tables before recreating them, so it can be re-run safely.

## Notes

This repository is published to show the project, so it is not meant to be run out of the box: the scripts are plain SQL and do not include any DBMS-specific configuration. The documentation is in Italian, as required by the course.

## Known limitations and possible improvements

It is a university project, and I am aware of some weak points:

- The scripts do not include `CREATE DATABASE` or `USE` statements; the target database must be created manually.
- Some `CHECK` constraints use `now()`, which is not allowed in all DBMS (MySQL, for example, does not permit non-deterministic functions in `CHECK` constraints); a trigger or a validation at application level would be more portable.
- The `Lotto` table references `Vaccino(Tipo)` but there is no direct link between a lot and the appointments that used it; a `Lotto` reference in `Appuntamento` would make the lot traceability complete.
- The E-R schema includes generalizations (Cittadino, Medico, Vaccino) that were eliminated during the logical design; the report documents the choices made.

## Authors

- Federico Pitaccolo
- Alberto Pochettino