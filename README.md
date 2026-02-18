# Задание 1

* 1.1. Поднятие MySQL 8.0+
Выполнено: Запущен контейнер Docker с MySQL 8.0

sudo docker run --name mysql-instance -e MYSQL_ROOT_PASSWORD=rootpassword -d -p 3306:3306 mysql:8.0
sudo docker exec -it mysql-instance mysql -uroot -prootpassword

* 1.2. Создание пользователя sys_temp

CREATE USER 'sys_temp'@'%' IDENTIFIED BY 'temppassword123';

* 1.3. Получение списка пользователей (скриншот 1)

SELECT user, host FROM mysql.user;
Результат: В списке присутствуют root, sys_temp и системные пользователи.

* 1.4. Выдача всех прав пользователю sys_temp

GRANT ALL PRIVILEGES ON *.* TO 'sys_temp'@'%' WITH GRANT OPTION;
FLUSH PRIVILEGES;

* 1.5. Получение списка прав (скриншот 2)

SHOW GRANTS FOR 'sys_temp'@'%';

* 1.6. Смена типа аутентификации и переподключение
* 
ALTER USER 'sys_temp'@'%' IDENTIFIED WITH mysql_native_password BY 'temppassword123';

sudo docker exec -it mysql-instance mysql -usys_temp -ptemppassword123

Результат: Отображены все привилегии, включая GRANT OPTION.

<img width="1324" height="897" alt="image" src="https://github.com/user-attachments/assets/bf6c2113-00fa-490d-ac83-ddbcc7eacd23" />

<img width="2555" height="1389" alt="image" src="https://github.com/user-attachments/assets/1a4c5c29-6460-47fa-94f1-3e2a079a14bf" />

<img width="2559" height="1392" alt="image" src="https://github.com/user-attachments/assets/5fe57ef1-043c-48ff-9228-650713e6da6c" />

<img width="1103" height="229" alt="image" src="https://github.com/user-attachments/assets/715ee42a-b64b-40dd-baeb-df5669b8b1de" />

# Задание 2

* sql

SELECT TABLE_NAME, COLUMN_NAME AS PRIMARY_KEY

FROM information_schema.KEY_COLUMN_USAGE

WHERE TABLE_SCHEMA = 'sakila' AND CONSTRAINT_NAME = 'PRIMARY'

ORDER BY TABLE_NAME;

<img width="2558" height="1389" alt="image" src="https://github.com/user-attachments/assets/ef55e74d-f0a8-4bbe-a06b-ad16e2245ba4" />

<img width="2559" height="1393" alt="image" src="https://github.com/user-attachments/assets/32e39900-34d3-4d61-ad65-af8efd641d5d" />


