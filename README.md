# IPL Relational Database & SQL Analytics (DBMS)

A relational database design and SQL querying project modeling **Indian Premier League (IPL)** cricket data in **MySQL**, complete with **ER diagram**, **relational schema**, table definitions, data insertion scripts, and analytical queries (alongside MongoDB/NoSQL reference notes).

- **Repository:** [github.com/Hitehpatil/IPL_DATABASES_DBMS](https://github.com/Hitehpatil/IPL_DATABASES_DBMS)
- **Built by:** [Hitesh Patil](https://github.com/Hitehpatil)

---

## Project Overview
Designed to apply core **DBMS & relational modeling** principles—entity identification, normalization, primary/foreign key constraints, and analytical querying—to structured sports tournament data.

---

## Repository Contents
| File | Description |
|---|---|
| `ER DIAGRAM.jpg` | Entity–Relationship (ER) diagram modeling IPL entities, attributes, and cardinalities |
| `RELATIONAL DIAGRAM.png` | Normalized relational schema mapping tables, primary keys, and foreign key relationships |
| `Tables.docx` | SQL `CREATE TABLE` DDL statements and constraint definitions |
| `INSERTION table.docx` | Sample `INSERT` scripts populating the IPL database tables |
| `Queries on ipl database.docx` | Analytical SQL queries extracting tournament, match, team, and player insights |

---

## Database Diagrams

### Entity–Relationship (ER) Diagram
![IPL ER Diagram](ER%20DIAGRAM.jpg)

### Relational Schema Diagram
![IPL Relational Schema](RELATIONAL%20DIAGRAM.png)

---

## Tech Stack
- **Primary DBMS:** MySQL (SQL DDL, DML, and analytical queries)
- **NoSQL Reference:** MongoDB
- **Modeling:** ER Modeling, Relational Schema Normalization, Primary/Foreign Key Constraints

---

## How to Run Locally (MySQL)
1. Clone this repository:
   ```bash
   git clone https://github.com/Hitehpatil/IPL_DATABASES_DBMS.git
   cd IPL_DATABASES_DBMS
   ```
2. Open **MySQL Workbench** (or the `mysql` CLI) and create a new database:
   ```sql
   CREATE DATABASE ipl_db;
   USE ipl_db;
   ```
3. Run the `CREATE TABLE` statements from `Tables.docx`.
4. Populate the tables using the `INSERT` statements from `INSERTION table.docx`.
5. Execute and explore the analytical queries in `Queries on ipl database.docx`.

---

## Recommended Improvements
- Export `.docx` scripts into standalone `.sql` files (`schema.sql`, `seed.sql`, `queries.sql`) so recruiters can view syntax-highlighted SQL directly on GitHub.
- Add sample query outputs (e.g., top run scorers, win percentages, venue stats) as markdown tables below.

---

## Contact
- **GitHub:** [@Hitehpatil](https://github.com/Hitehpatil)
- **LinkedIn:** [Hitesh Patil](https://www.linkedin.com/in/hitesh-patil-49aa13265/)
- **Email:** patil.h9560@gmail.com
