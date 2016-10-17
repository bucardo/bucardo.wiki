Bucardo requires some other pieces of software to work

* Perl 
* DBD::Pg 1.51 or better
* DBIx::Safe
* boolean (Perl module)

In addition, if you are replicating to non-Postgres targets, you may need the following Perl modules:

* DBD::Oracle
* DBD::drizzle
* DBD::mysql (also used for MariaDB)
* DBD::sqlite
* DBD::Firebird
* MongoDB
* Redis