# Lab 9.1 SQLi Review

### Preparation

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/c619a0fe-89a2-4e80-a042-035e27a64585)

clone the sqli-labs-php git repository

```
mkdir -p ~/Module-9

cd ~/Module-9

git clone https://github.com/skyblueee/sqli-labs-php7.git

cd sqli-labs-php7
```

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/90f5acc2-c48a-40aa-84ce-79636afc5c0c)

edit sql-connections/db-creds.inc

Start the application

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/db940a5d-f431-46cd-bd31-c19d796be7da)

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/1d907a32-a620-4400-ac92-5d7f7daa4a19)

Add increased error handling and a debug statement for the raw sql as shown below. By default php8 will suppress many of the error messages. (We are at Less-1/index.php)

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/9e199910-a8b6-41bb-bb22-9ca326d77f07)

Deliverable 1 - Display the Login name and password for arbitrary user

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/b40d4bd7-02fb-4d51-a556-decdb84c0130)

Deliverable 2 - Error condition when number of columns are exceeded

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/3b9e969a-bc4b-48f9-8c79-0753043fbcff)

Deliverable 3 - A Union select that displays your own value for login name and password

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/27a2c70a-ede5-4ccd-bebb-d80c25690651)

Deliverable 4 - Another union that displays the mysql user and database

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/cd074833-5455-4627-ac9e-dabe9618d420)

Deliverable 5 - A union that dumps all the tables in the current database

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/d3374d00-31b8-4b5a-9a95-7ed748241198)

Deliverable 6 - A union that dumps all the usernames and passwords

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/fdde339e-2a28-47d7-9ff6-b5617161d809)

Deliverable 7 - Figure out how to run sqlmap against the vulnerable uri:  http://127.0.0.1:8090/Less-1?id=1

* Run this using Medium Difficulty and Intermediate Enumeration.

* Figure out how to dump the contents of the users table in the security database.

* Provide a screenshot showing the results of dumping the user's table.

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/f97dd80b-f0df-43ed-ab4e-1f8494c26fbf)

![image](https://github.com/JNicholls2026/SEC-335-Eth-Hacking-Pen-Testing/assets/114191684/a3237be1-cf4e-4d7a-8355-058c37eea103)
