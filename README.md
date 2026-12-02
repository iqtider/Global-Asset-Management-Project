# Global Asset Management System

A MySQL database and Django website for tracking intelligence agents, the assets they manage, and the places where they meet.

CSC 3300 Database Management Systems, Fall 2026, Group 7.

## Team

| Name | Work |
| --- | --- |
| Taseen Iqtider | Website front end and back end, GitHub documentation |
| Austin Taylor | Database design, LEAD/LAG and security queries |
| Jose Avila | Sample data, insert scripts, ER diagram |

## Overview

Intelligence agencies need to know which agent works with which asset, where they meet, and how valuable each asset is. If this information leaks, people are put at risk. This project stores that information in a MySQL database and provides a website where only approved admins can view and work with it.

## Objectives

1. Design a database for regions, countries, agencies, agents, assets and meeting places, with foreign keys linking related tables.
2. Write SQL queries that answer real questions, from simple lookups to joins, grouping, subqueries and window functions.
3. Build a website where only logged-in admins can view tables, run queries, add assets and reassign agents.
4. Hide the real agent and asset pairs in some query results by shifting rows and shuffling them with a secret key.

## Features

| Feature | Description |
| --- | --- |
| Admin login | Only listed admins can sign in. Three wrong passwords lock the login for 30 seconds. |
| Forgot password | Emails a supervisor. No password is reset or sent by email. |
| Dashboard | Shows the number of records in each table and each asset's risk level. |
| Queries | 20 saved queries. Each one shows its SQL and its results. |
| Operations | Shows the `v_operations` view, one row per asset with all related details. |
| Manage assets | Add a new asset or give an agent a different asset. The database checks each change. |
| Tables | Shows every row in every table. |
| Security queries | Queries 16 to 19 show agent and asset pairs that look real but are not. |

## Technology

| Part | Technology |
| --- | --- |
| Front end | HTML, CSS, JavaScript, Django templates |
| Back end | Python 3.10 or newer, Django 5.2, PyMySQL |
| Database | MySQL 8.0 or newer |
| Tools | MySQL Workbench, DBeaver, Git, GitHub |

## Database Design

### Tables

| Table | Primary key | Stores |
| --- | --- | --- |
| Region | RegionName | World regions and how easy each one is to reach |
| Country | CountryName | Countries, their region and their local agency |
| Ways_of_Contact | DesignatedPlace | Meeting places and how contact is made |
| Agency | AgencyName | Agencies, their allies and their enemies |
| Asset | AssetID | Assets, their country, meeting place and value |
| Agent | AgentID | Agents, their agency and the asset they manage |
| Assignment_Log | LogID | A record of every time an agent's asset changes |

### Database Objects

| Type | Name | What it does |
| --- | --- | --- |
| View | `v_operations` | Joins the main tables into one row per asset |
| Function | `fn_asset_risk(id)` | Returns an asset's risk level: Critical, Elevated or Routine |
| Procedure | `sp_assign_asset(agent, asset)` | Assigns an asset to an agent and stops invalid or duplicate assignments |
| Trigger | `trg_agent_reassign` | Adds a row to `Assignment_Log` when an agent's asset changes |
| Trigger | `trg_asset_value_check` | Rejects any asset value other than High, Medium or Low |

The ER diagram is in `global_asset_ER_diagram.png`.

## Project Structure

```
Global-Asset-Management-Project/
├── global_asset_site/        Django website
│   ├── dashboard/            Pages, login, queries and HTML templates
│   ├── gasite/               Settings and URL routes
│   ├── setup.sql             Creates the full database
│   ├── requirements.txt      Python packages
│   └── manage.py             Starts the website
├── create_tables.sql         Table definitions
├── populate_tables.sql       Sample data
├── LeadLagQueries.sql        Security queries
├── Queries.md                Query descriptions
└── global_asset_ER_diagram.png
```

## Installation

These steps work on Windows, macOS and Linux. Python does not need to be compiled.

### Requirements

- Python 3.10 or newer
- MySQL 8.0 or newer, installed and running
- Git

### 1. Download the project

```
git clone https://github.com/iqtider/Global-Asset-Management-Project.git
cd Global-Asset-Management-Project/global_asset_site
```

### 2. Create the database

Open `setup.sql` in MySQL Workbench and run it, or run this in a terminal:

```
mysql -u root -p < setup.sql
```

This creates the `global_asset` database with all tables, sample data, the view, the function, the procedure and the triggers. Run it again at any time to reset the data.

### 3. Install the Python packages

```
python -m venv venv
venv\Scripts\activate          (Windows)
source venv/bin/activate       (macOS/Linux)
pip install -r requirements.txt
```

### 4. Enter your MySQL password

```
set DB_PASSWORD=yourpassword          (Windows Command Prompt)
$env:DB_PASSWORD="yourpassword"       (Windows PowerShell)
export DB_PASSWORD=yourpassword       (macOS/Linux)
```

If your MySQL username, host, port or database name are different, set `DB_USER`, `DB_HOST`, `DB_PORT` or `DB_NAME` the same way. The defaults are `root`, `127.0.0.1`, `3306` and `global_asset`.

### 5. Set up email (optional)

The forgot password feature sends email through Gmail. If you skip this step, the email is printed in the terminal instead.

```
setx EMAIL_USER "youraddress@gmail.com"
setx EMAIL_PASSWORD "your-gmail-app-password"
```

Use a Gmail app password, not your regular password. To change who receives the email, edit `SUPERVISOR_EMAIL` in `gasite/settings.py`.

### 6. Start the website

```
python manage.py runserver
```

Open http://127.0.0.1:8000 and sign in with an admin account listed under `ADMIN_USERS` in `gasite/settings.py`.

## Making Changes

| Task | How |
| --- | --- |
| Change the sample data | Edit the insert statements in `setup.sql` and run it again |
| Add a query | Add an entry to `dashboard/queries.py` with a number, title, description and SQL. It appears on the Queries page. |
| Add an admin | Add an email, name and password to `ADMIN_USERS` in `gasite/settings.py` |
| Use another MySQL server | Set the `DB_` variables from step 4. No code changes are needed. |

## Troubleshooting

| Problem | Solution |
| --- | --- |
| Access denied for user 'root' | Set `DB_PASSWORD` in the same terminal before starting the website |
| Unknown database 'global_asset' | Run `setup.sql` first |
| FUNCTION fn_asset_risk does not exist | Run `setup.sql` to create the view, function, procedure and triggers |
| Forgot password email not received | It sends once per browser session. Try a private window, and check `EMAIL_USER` and `EMAIL_PASSWORD`. |

## Limitations

- The security queries only change what is displayed. The tables still hold the real pairs.
- Admin accounts are stored in the settings file for this demo. A real system would store hashed passwords and give each user specific permissions.

## AI Use

Claude (Anthropic) helped explain MySQL syntax, set up and debug Django, and write tests. Gemini (Google) helped come up with features and sample data. The team reviewed and tested all final code and queries.
