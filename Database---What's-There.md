# The Ilios Database - What's there (v. 2.1.1)

## General Info

* Collation: `utf_general_ci`
* Database engines used: InnoDB, MyISAM
* Number of Tables: 100
* Number of Functions: 16
* Number of Procedures: 13

## Framework-specific/CodeIgniter (CI) database components

* one sole table `ci_sessions` for storing user sessions
* uses MyISAM engine

## Application-specific/Ilios database components

* use InnoDB engine
* plethora of functions/procedures, which implement fairly advanced business processes using temporary tables and temporary triggers
* some usage of foreign key constraints, but not completely implemented throughout
* JOIN tables use `TABLE1_x_TABLE2` naming convention

## Medical Subject Headings ([MeSH](http://www.ncbi.nlm.nih.gov/mesh)) database components

* consists of 12 tables and 6 procedures
* use MyISAM engine
* prefixed with `mesh_`

ERD available [here](https://github.com/ilios/ilios/wiki/Database-ERD)

Data Dictionary (draft) available [here] (https://www.dropbox.com/s/cvk1fkhj9g50qa3/9.13.2013.DataDictionary.pdf)