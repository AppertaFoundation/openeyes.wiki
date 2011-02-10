The models reference mixed-case table names, which Windows (and possibly MacOS) store as lowercase and allow a certain fungibility of caseyness.  This means when dumping the data and importing into MySQL on Ubuntu (or other Linux environments) they'll get imported in lowercase and won't match against what the models are looking for.  Ideally tablenames would all be referenced as lowercase in the models.  But a solution for Ubuntu that won't cause problems for anyone else is to add the following the '[mysqld]' section of the my.cnf, and sighup the mysqld:

lower_case_table_names=1
