## PHP source files

Locate the PHP source files in the `src` directory of this repository and extract them to a web server. The LTI class library dependency can be installed using [Composer](https://getcomposer.org/): use a command-line interface in the directory where you extracted the PHP source files and run the following command:

    composer install

## Database tables

The application uses the following database tables:

    mytool - a record for each student's answer and task parameters (can be set by `DB_TABLE_ANS`)

The table names may also have a prefix (see `DB_TABLENAME_PREFIX` setting above). The InnoDB database engine is recommended for the tables to ensure support for the integrity constraints.

The table `mytool` contains two obligatory fields `item_pk` (generated from timestamp) and `user_pk` (from `ltiStudentId`) and the other fields can be set by `CUSTOM_ANS_FIELDS` constant.
```
CREATE TABLE mytool (
  item_pk int(11) NOT NULL,
  user_pk int(11) NOT NULL,
  ${CUSTOM_ANS_FIELDS},
  PRIMARY KEY (item_pk, user_pk)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

ALTER TABLE mytool
  ADD CONSTRAINT mytool_item_FK1 FOREIGN KEY (item_pk)
  REFERENCES item (item_pk);
```
In addition, the tables used by the LTI class library are also used.

**When using a MySQL or SQLite database the required database tables are created automatically when calling the Manage tool consumers page (provided the database user has the CREATE privilege).**

## Configuration

The following database configuration settings may be specified in the `config.php` file (use the `config-dist.php` file as a template):

    DB_NAME - a PDO connection string such as '''mysql:dbname=MyDb;host=localhost''' or '''sqlite:php-rating.sqlitedb'''
    DB_USERNAME - the database username with SELECT, INSERT, UPDATE and DELETE privileges for the database tables used by the application
    DB_PASSWORD - the password for the database user
    DB_TABLENAME_PREFIX - an optional prefix to insert before each table name
    DB_TABLE_ANS - the custom name of the table used by the task
    CUSTOM_ANS_FIELDS - custom fields of the task table

(The `DB_USERNAME` and `DB_PASSWORD` settings should be left empty for an SQLite database connection.)