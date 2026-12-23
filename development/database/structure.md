---
title: Database structure
weight: 4
---

# Maintaining the database

## Database structure definition

### Global definition

The database structure of PrestaShop can be found in `install/data/db_structure.sql` ([9.0.x releases example](https://github.com/PrestaShop/PrestaShop/blob/9.1.x/install-dev/data/db_structure.sql)).

It is used one time, during the installation of PrestaShop.
It contains the structure of all core tables. If a table needs to be added or
modified, this is the file you should open.

### Tables mapped by Doctrine entities

Some core tables are also mapped by [Doctrine](https://www.doctrine-project.org/) entities, stored in `src/PrestaShopBundle/Entity/`.
The installer does not create or update any table from these entities: `db_structure.sql` must describe every core table, including the tables mapped by an entity.

When you add an entity or change its mapping, you must update `db_structure.sql` in the same pull request, and provide the matching update file in the Update Assistant repository (see [Defining changes](#defining-changes)).
The `prestashop:schema:update-without-foreign --dump-sql` command helps you write these queries. Its output contains your own table prefix and storage engine: replace them with the [placeholders](#placeholders). See [Upgrade module contribution]({{< relref "/9/contribute/contribution-guidelines/upgrade-module" >}}).

Modules are responsible for their own tables, see [Creating the database]({{< relref "/9/modules/concepts/doctrine/#creating-the-database" >}}).

{{% notice note %}}
Before PrestaShop 9.0.0, the installer ran the `prestashop:schema:update-without-foreign` command after loading `db_structure.sql` ([PrestaShop#36233](https://github.com/PrestaShop/PrestaShop/pull/36233) removed it).
The Update Assistant also ran it after the update files, up to version 5.0.1 ([autoupgrade#636](https://github.com/PrestaShop/autoupgrade/pull/636) removed it), as did the `Upgrade` class shipped with PrestaShop 1.7.
This command could create or alter tables and columns described only by an entity, so `db_structure.sql` alone is not a reliable reference for the database of a shop installed before 9.0.0 or updated with an earlier version of the Update Assistant.
{{% /notice %}}

### Placeholders

The core SQL files do not contain the table prefix or the storage engine.
They use placeholders, replaced by a plain text substitution on the whole file when it is loaded, including string values and `/* PHP:... */` calls:

| Placeholder | Replaced with | `db_structure.sql` | `db_data.sql` | Update files (`/upgrade/sql/`) |
|---|---|---|---|---|
| `PREFIX_` | The table prefix (`_DB_PREFIX_`) | Yes | Yes | Yes |
| `ENGINE_TYPE` | The storage engine (`_MYSQL_ENGINE_`, or `MyISAM` in update files if it is not defined) | Yes | Yes | Yes |
| `COLLATION` | `COLLATE` followed by the database collation, if it is `utf8mb4_general_ci` or `utf8mb4_unicode_ci`, nothing otherwise | Yes | No | No |
| `DB_NAME` | The database name (`_DB_NAME_`) | No | No | Yes |

A placeholder that is not replaced stays in the query as is.
You must not use `COLLATION` in an update file: the query fails with a syntax error, and the Update Assistant only logs a warning.
Write the collation explicitly instead, for example `DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci`.

## Database content

The default database content is stored in XML files in `install/data/xml/`.
There is one file per entity (= table). XML files are structured following ObjectModel structure.

These files are used during the PrestaShop installation as well.

Another file is being used to load data during the install process: `install/data/db_data.sql`. Some versions of PrestaShop do not use it so you might not always find it in the ZIP archive.

## Structure and content updates

### Defining changes

Once PrestaShop is installed, the default structure and content files we saw are not used anymore.

If a new release of PrestaShop must bring changes to the existing database, an update file must be created along the `db_structure.sql` update. 
This SQL file will be stored in the [Update Assistant](https://github.com/PrestaShop/autoupgrade/tree/dev/upgrade/sql) module in the folder `/upgrade/sql/`.

Its name is the PrestaShop version on which the change will be applied.

For instance, here is the file *[9.0.0.sql](https://github.com/PrestaShop/autoupgrade/blob/dev/upgrade/sql/9.0.0.sql)*,
used by stores updating to 9.0.0 or later:

```sql
[...]
SET SESSION sql_mode='';
SET NAMES 'utf8mb4';

INSERT INTO `PREFIX_configuration` (`name`, `value`, `date_add`, `date_upd`) VALUES
    ('PS_DEBUG_COOKIE_NAME', '', NOW(), NOW()),
    ('PS_DEBUG_COOKIE_VALUE', '', NOW(), NOW()),
    ('PS_SEPARATOR_FILE_MANAGER_SQL', ';', NOW(), NOW()),
    ('PS_PRODUCT_BREADCRUMB_CATEGORY', 'default', NOW(), NOW()),
    ('PS_SEARCH_FUZZY_MAX_DIFFERENCE', 5, NOW(), NOW())
;
[...]
/* PHP:ps_900_set_url_lang_prefix(); */;
[...]
```

In there we can read the SQL queries to execute when updating to 9.0.0.
Each of them alters the structure and/or modify the existing data.
In case you have complex algorithms to run, you can call PHP code with the
`PHP:` keyword.

To make the code callable, a dedicated file has to be created in
`/upgrade/php/` with a function in it. This file and function must have
the same name as we saw in the SQL update file.

If we reuse the previous example, we will find the corresponding file *[/upgrade/php/ps_900_set_url_lang_prefix.php](https://github.com/PrestaShop/autoupgrade/blob/dev/upgrade/php/ps_900_set_url_lang_prefix.php)*:

```php
<?php
function ps_900_set_url_lang_prefix()
{
  // Code inserting or updating values in database
  [...]
}
```

PrestaShop does not expect these functions to return anything. It will always
consider it was run without failure.

### Applying changes

Applying the changes is covered in [the update page]({{< ref "/9/basics/keeping-up-to-date/update" >}}).
