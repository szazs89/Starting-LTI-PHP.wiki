## PHP source files

Locate the PHP source files in the `src` directory of this repository and extract them to a web server. The LTI class library dependency can be installed using [Composer](https://getcomposer.org/): use a command-line interface in the directory where you extracted the PHP source files and run the following command:

    composer install

## Database tables

The application uses the following database table (set in `DB_TABLENAME_PREFIX` and `DB_TABLE_CUSTOM`):

    my_tool - a record for each student's answer and task parameters

That is, table names may also have a prefix (see `DB_TABLENAME_PREFIX`). The InnoDB database engine is recommended for the tables to ensure support for the integrity constraints.

The table `my_tool` contains two obligatory fields `item_pk` (generated from timestamp) and `user_pk` (from `ltiStudentId`) and the other fields can be set by `CUSTOM_FIELDS` constant.
```
CREATE TABLE my_tool (
  item_pk int(11) NOT NULL,
  user_pk int(11) NOT NULL,
  ${CUSTOM_FIELDS},
  PRIMARY KEY (item_pk, user_pk)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
In addition, the tables used by the LTI class library are also used.

**When using a MySQL or SQLite database the required database tables are created automatically when calling the Manage tool consumers page (provided the database user has the CREATE privilege).**

> **Note:** For SQLite you will need to create the tables **manually** - a script for the LTI tables can be found in the `sql` folder of the [LTI PHP project](https://github.com/celtic-project/LTI-PHP).

## Configuration

The following database configuration settings may be specified in the `config.php` file (use `config-dist.php` as a template):

    DB_NAME - a PDO connection string such as "mysql:dbname=MyDb;host=localhost" or "sqlite:php-rating.sqlitedb"
    DB_USERNAME - the database username with SELECT, INSERT, UPDATE and DELETE privileges for the database tables used by the application
    DB_PASSWORD - the password for the database user
    DB_TABLENAME_PREFIX - an optional prefix to insert before each table name (e.g., "my_")
    DB_TABLE_CUSTOM - the custom name of the table used by the task (e.g., "tool")
    CUSTOM_FIELDS - custom fields of the task table

(The `DB_USERNAME` and `DB_PASSWORD` settings should be left empty for an SQLite database connection.)

For secure connections and to be able to use Dynamic registration of LTI 1.3 (aka. LTI Advantage), the `KID` parameter and `PRIVATE_KEY` should also be set (e.g. from `openssl genrsa -traditional`).

Furthermore, the following snippet may have to be also added to the apache webserver virtual host definition
(see [@serverfaults](https://stackoverflow.com/questions/40494213/apache-destroying-authorization-header/47031629#47031629)
for _Bearer Token Unable to Authenticate_):

    SetEnvIf Authorization "(.+)" HTTP_AUTHORIZATION=$1
    SetEnvIf Content-Type "(.+)" HTTP_CONTENT_TYPE=$1
    SetEnvIf Accept "(.+)" HTTP_ACCEPT=$1
