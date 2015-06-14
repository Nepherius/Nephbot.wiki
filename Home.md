Welcome to the Nephbot wiki!

# Nephbot

## How To:

#####Prerequisites:

[Node js](https://nodejs.org/)
[MySQL](http://dev.mysql.com/doc/refman/5.6/en/linux-installation.html)

Installation :

1. Setup MySQL Database:

LOGIN
> `mysql -u root -p`

Create DB
> `CREATE DATABASE IF NOT EXISTS `nephbot` ;`

Add User
> `CREATE USER 'nephbot'@'localhost' IDENTIFIED BY 'nephbot;`

> `GRANT ALL PRIVILEGES ON `nephbot`.* TO 'nephbot'@'localhost' IDENTIFIED BY 'nephbotpwd';`  - CHANGE nephbotpwd'

Exit DB

> `quit`

You can read more [here.](https://dev.mysql.com/doc/refman/5.1/en/adding-users.html)


2. Create a directory where Nephbot will reside:

> `mkdir nepbhot`

> `cd nephbot/`

3. Download Nephbot:

> wget https://github.com/Nepherius/Nephbot/archive/master.zip

4. Unzip the files:

> unzip Nephbot-master

5. Install the required dependencies:

> npm install

6. Start the bot and enter the required details:

> node start.js
