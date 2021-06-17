### Database Schema
![image](https://user-images.githubusercontent.com/77173456/122484107-d5899e80-cf88-11eb-9741-174c31a17339.png)

### SCHEMA

### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| full_name | varchar(100) | not null|
| username     | varchar(50)    |   unique,not null |
| hashedPassword | varbinary   |    not null |
|email | varchar(320) | not null, unique|
|phonenumber| int(11) | |
|profileImage| varchar(256)| |
|balance| decimal(10,2)| default 0|


### friends
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|reqeuster| int | not null, FK(references: < users.id)|
|accepter| int| not null, FK(references: < users.id)|

### paymentdetails
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
| debit_card| int(30) ||
| bank| varchar(50)||
| billing_address| varchar(100)||
|user_id|int| not null, FK(references: > users.id)|

### transactions
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|cost| decimal(10,2) | not null|
|request| boolean| default false |
|sender| int| not null, FK(references > users.id) |
|reciever| int| not null, FK(references > users.id) |

### comments
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|comment| text| not null|
|user_id| int| not null, FK(references > users.id)
|transactions_id|int| not null, FK(references > transactions.id)

