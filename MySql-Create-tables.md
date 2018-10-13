`CREATE TABLE tbl_name;` creates table \
`CREATE TABLE new_tbl LIKE old_tble;` creates empty version of existing table \
`CREATE TABLE new_tbl AS SELECT * FROM orig_tbl;` creates copy of existing table \
`CREATE TABLE employees (id INT NOT NULL PRIMARY KEY AUTO_INCREMENT, lastname VARCHAR(20), firstname VARCHAR(20), phone VARCHAR(20),  dateofbirth DATE)` create attributes \