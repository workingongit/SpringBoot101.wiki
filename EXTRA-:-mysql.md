
## Common mysql command to start
mysql.server start

mysql -uroot

show databases;

create database testdb;

use testDB;

create table alpha(id int primary key auto_increment,name varchar(30));

insert into alpha(name) values ('Raj');

select * from alpha;