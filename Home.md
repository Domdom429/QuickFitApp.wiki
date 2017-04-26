# The design of the database
# In the following application three database tables are being used to function with the application.

A user table exists which contains id , name , surname , username , password and weight.
The following table is used in use of the login and validation for login when checking for usernames aswell as used for profile and storage of personal macros created within the application.

A macros table exists which contains id , protein , carbs , fat , calories.
The following table is used in the main window to allow for the saving of personal macros to the database and then imported into the user personal profile page for easy access

A food table exists which contains id , name , quantity , protein , carbs , fat and calories.
The following table is not used in the application because the application hasnt been developed to a far enough stage to utilize it. It is for the use of a food diary where the user can input his daily food and track his caloric intake for the day with the food he eats using the macro calculator.

Drop database if exists mydb;
create database mydb CHARACTER SET utf8 COLLATE UTF8_GENERAL_CI;
Use mydb;

Show tables;     
Drop table if exists users;     
CREATE TABLE users (     
	id INT NOT NULL AUTO_INCREMENT,     
	name varchar(30) NOT NULL,     
	surname varchar(30) NOT NULL,     
	username varchar(30) NOT NULL,     
	password varchar(30) NOT NULL,     
	weight varchar(30) DEFAULT '0',     
	PRIMARY KEY (id)     
);     
     
Drop table if exists macros;     
CREATE TABLE macros (     
	id INT NOT NULL,     
	protein INT NOT NULL,     
	carbs INT NOT NULL,     
	fat INT NOT NULL,     
	calories INT NOT NULL     
);     
     
Drop table if exists foods;     
CREATE TABLE foods (     
	id INT NOT NULL,     
	name varchar(30) NOT NULL,     
	quantity INT NOT NULL,     
	protein INT NOT NULL,     
	carbs INT NOT NULL,     
	fat INT NOT NULL,     
	calories INT NOT NULL,     
	PRIMARY KEY (id)     
);     
     
     
ALTER TABLE macros ADD CONSTRAINT macros_fk0 FOREIGN KEY (id) REFERENCES users(id);     
ALTER TABLE foods ADD CONSTRAINT foods_fk0 FOREIGN KEY (id) REFERENCES users(id);     
     
# The use of Java      
# This application utilizes Java heavily and uses four window forms of java to function.     
These contain the login page, the main menu page , the register page and the profile page.     
     
# Login Page

![loginPage](https://cloud.githubusercontent.com/assets/14885586/25435180/1e0db890-2a87-11e7-89c8-2dbe6a5156ed.png)

     