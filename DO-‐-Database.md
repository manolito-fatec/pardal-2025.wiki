# Database Documentation

## Overview

**Database Name**: `dw_tasks`
**Objective**: Store and manage data related to tasks, projects, users, roles, statuses, epics, stories, and tags, following a data warehouse model with SCD (Slowly Changing Dimensions) Type 2 support.

**Tools used**:

  * **Database Management**: pgAdmin, DBeaver
  * **ORM / Versioning**: Flyway (via Redgate Flyway Desktop)
  * **DBMS**: PostgreSQL

-----

## Versioning with Flyway

### Why use Flyway?

  * Allows traceable and secure database versioning
  * Automates structural changes with versioned SQL scripts
  * Supports CI/CD and integration with Java projects
  * Compatible with PostgreSQL
  * Graphical interface with Flyway Desktop

-----

## How to version using Flyway Desktop

> Requirements: [[Download Flyway Desktop - Community](https://www.red-gate.com/products/flyway/community/download/)](https://www.red-gate.com/products/flyway/community/download/)

-----

### Create a new project

  * Open Flyway Desktop
  * Click on `New Project`
  * Name the project (e.g., `dashflow_db_versioning`)
  * In "Script location", select the folder `src/main/resources/db/migration`
  * Choose the database type: `PostgreSQL`

-----

### Create a new script version

  * Click the `+` button on the left menu and select `Versioned`

  * Fill in:

      * **Description**: a clear description of the change (e.g., `create_users_table`)
      * **Script**: insert the SQL to be applied

<!-- end list -->

```sql
CREATE TABLE usuarios (
  id SERIAL PRIMARY KEY,
  nome VARCHAR(100),
  email VARCHAR(100) UNIQUE
);
```

  * Click `Save` to save the script
  * After saving, the script will be listed in the main tab of the Flyway Desktop project

-----

### Apply the scripts to the database

  * In the top menu, click `Migrate`
  * Flyway will apply the pending scripts in version order
  * Check the `Output` tab to verify if everything occurred correctly
  * If an error occurs, review the script or the connection before trying again

-----

### Check version history

  * The `History` tab shows all applied scripts, with:

      * Version number (e.g., `V1__create_users_table.sql`)
      * Execution status (Success, Failed, Skipped)
      * Date and time of application

  * This allows tracking what was changed and when

-----

### Commit and Push Migration Scripts

Although Flyway Desktop facilitates database versioning and script application, it **does not commit directly to your version control system (Git)**. This means that after you create and apply migration scripts, you **must manually commit these files** to the Git repository.

#### How to commit to Git using Flyway Desktop:

1.  **Check scripts in Flyway Desktop**
    After creating and applying migrations in Flyway Desktop, your migration scripts will be in your project's migration folder (usually in `src/main/resources/db/migration`).

2.  **Open Git in your terminal or IDE**
    You can use the terminal or the integrated Git in your IDE (e.g., IntelliJ, VS Code, etc.). If using the terminal, navigate to the project folder.

3.  **Commit migration scripts**
    After verifying the migration files, add them to Git, commit the changes, and push to the repository:

<!-- end list -->

```bash
git add src/main/resources/db/migration/
git commit -m "Added migration to create 'users' table"
git push origin main
```

  * **Explanation**: `git add` adds the new migration scripts to the repository. `git commit` creates a commit with a descriptive message, and `git push` sends the changes to the remote repository (e.g., GitHub, GitLab).

#### Tip for Flyway Desktop users with Git

  * **Manual integration**: Although Flyway Desktop makes running migrations easier, it does not directly integrate with Git. Therefore, after applying migrations to the database, you must **manage code and script versioning manually**.

  * **Organize Git history**: To facilitate change control, always associate migration commits with specific project tasks or feature changes. This keeps the Git history clear and organized.

-----

## How to version using IntelliJ IDEA

> Requirement: Clone the updated project from the GitHub repository: [[web-server-2025-1](https://github.com/manolito-fatec/web-server-2025-1.git)](https://github.com/manolito-fatec/web-server-2025-1.git)

#### Create the version script

  * In the project pane, navigate to `src/main/resources/db/migration`

  * Create a new file with the naming pattern: `V<version>__<description>.sql`

      * Example: `V1_2__create_tags_table.sql`

<!-- end list -->

```sql
CREATE TABLE tags (
  id SERIAL PRIMARY KEY,
  nome VARCHAR(50) NOT NULL
);
```

#### Execute the script with Flyway

  * In IntelliJ, open the terminal (View \> Tool Windows \> Terminal)
  * Run the command:

<!-- end list -->

```bash
./mvnw flyway:migrate
```

Or, if using Gradle:

```bash
./gradlew flywayMigrate
```

  * Flyway will read the scripts from the `db/migration` folder and apply those that haven't been executed in the database yet

#### Confirm execution

  * Verify if the `flyway_schema_history` table was updated in the database.
  * Each applied script is registered with date, checksum, and status.

-----

### Validate database changes

  * After running the scripts, validate the changes in the database. You can:

      * Check if the expected tables or columns were successfully created.
      * Execute a simple SQL query to verify the structure, for example:

<!-- end list -->

```sql
SELECT * FROM usuarios;
```

  * If the query returns the expected data (or an empty table, in the case of a new table), it means the script was applied correctly.

-----

#### Test the application

  * After confirming the changes were made to the database, test the application to ensure that:

      * The new features or tables are being correctly used by the backend.
      * There are no connection errors or failures due to the migration application.

-----

#### Commit and Push changes

  * After ensuring the changes are working correctly, it's time to commit and push the migration scripts and any other code changes to the repository:

<!-- end list -->

```bash
git add .
git commit -m "✨(feat): added migration to create 'users' table"
git push origin main
```

  * This keeps the database version and code history updated.

-----

#### Change documentation (Optional, but recommended)

  * If the change was significant or complex, it's interesting to document what was done in the migration script comments or project documentation.

> Example of comment in the script:

```sql
-- Creation of the users table
-- This table will store system user information, such as name and email.
```

-----

## Flyway Best Practices

  * Use clear and standardized script names: `V1__descriptive_name.sql`
  * Never edit already applied scripts — create a new one with a new version
  * Organize scripts in subfolders by type if necessary (e.g., `dimensions/`, `facts/`)
  * Always test scripts in a local environment before applying to production
  * Commit frequently and associate each version with a project issue/task

-----

## Final Observations

Flyway versioning ensures that all database changes are traceable, reversible (in controlled cases), and consistent across environments. Combined with PostgreSQL, this practice brings security and organization to the `dw_tasks` database lifecycle.

For questions or issues, consult the [[official Flyway documentation](https://documentation.red-gate.com/fd)](https://documentation.red-gate.com/fd) or contact the team responsible for the project's data modeling.