In UDS application only logged in user will able to access the application features. We are using Google 2 Factor Authentication in the login process. After login a user can perform the following action:

- **[Home](#home)**
   - Database listing
   - View database details
     - Create Backup
     - Restore Backup
     - Backup Interval
   - Drop database
- **[Create Database](#create-database)**  
- **[Logs](#logs)**
- **[Database Reports](database-reports)**
- **[Postgres Logs](#postgres-logs)** 


## Home

Home page is basically a user dashboard where all databases are listed which are created by our app. 

A user can view the details of the database by click on the database name it will redirect you to a new page where you can see the 3 types of database users.

A user can also create a backup of the database, restore a database m 

A user can also delete the database.

## Create Database

A User can enter the desired name of the database which he/she want to create with the database we create 3 types of Users for that database.

 - Super User:- Who has the **full access** to the database and able to create role and permissions.
 - App User:- Who has only access to **INSERT, UPDATE, DELETE, SELECT**. 
 - Readonly User:- Who has only access to **SELECT** operations.  


    