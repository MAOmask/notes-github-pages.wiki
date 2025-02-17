# 一、导出数据库

## 1.导出数据
    sudo mysqldump -u用户名 -p密码 数据库名 > 数据库名.sql
***
    sudo mysqldump -uroot -p123456 dbname > dbname2.sql

***
## 2.只导出表结构
    sudo mysqldump -u用户名 -p密码 -d 数据库名 > 数据库名.sql
***
    sudo mysqldump -uroot -p123456 -d dbname > dbname2.sql
***

# 二、导入数据库
## 1.在mysql命令行中建立要导入的数据库
## 2.在linux命令行中执行
    mysql -u用户名 -p密码 数据库名 < 数据库名.sql
***
    mysql -uroot -p123456 dbname < dbname.sql
***