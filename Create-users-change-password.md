#### Change password
`ALTER USER 'root'@'localhost' IDENTIFIED BY 'password';`
#### Create user (remote)
`CREATE USER 'root'@'%' IDENTIFIED BY 'password';`\
`GRANT ALL PRIVILEGES ON *.* TO 'root'@'%';`\
`FLUSH PRIVILEGES;`