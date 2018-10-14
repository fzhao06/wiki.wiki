`CREATE TABLE tbl_name;` creates table \
`CREATE TABLE new_tbl LIKE old_tble;` creates empty version of existing table \
`CREATE TABLE new_tbl AS SELECT * FROM orig_tbl;` creates copy of existing table \
`CREATE TABLE employees (id INT NOT NULL PRIMARY KEY AUTO_INCREMENT, lastname VARCHAR(20), firstname VARCHAR(20), phone VARCHAR(20),  dateofbirth DATE)` create attributes \
`INSERT INTO employees (id, lastname, firstname, phone, dateofbirth) VALUES (NULL, 'Smith', 'John', '(555)555-5555', '1980-01-31');` insert into table\
`SELECT * FROM tbl_name` display table\
`ALTER TABLE test MODIFY COLUMN locationExpect VARCHAR(120);` modify columns\
`ALTER TABLE tableName CHANGE COLUMN oldcolname newcolname datatype(length);` change column name\
`ALTER TABLE tableName ADD [COLUMN] column_name_1 column_1_definition [FIRST|AFTER existing_column]` add column\
`ALTER TABLE tablename MODIFY columnname INTEGER;` change column type\