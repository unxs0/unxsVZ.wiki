## How-to Setup a Google Cloud MySQL Backed Google Sheet

Not as easy at it sounds.

### Big Picture

 1. Create a Google Cloud SQL Instance
 1. Make sure that Google Apps Scripts network addresses can access the new SQL instance.
 1. Make sure that your Linux command line server IP can access the new SQL instance.
 1. Create a Google Sheet.
 1. From the sheet Tools, Script Editor, create a script with diverse functions.
 1. After granting access to your sheets. Run one or more functions in the script. Check logs and your sheet.

### Basic Example Google Script

Needs to be edited for your specific use.

```
// Replace the variables in this block with real values.
var address = 'database_IP_address';
var rootPwd = 'root_password';
var user = 'user_name';
var userPwd = 'user_password';
var db = 'database_name';

var root = 'root';
var instanceUrl = 'jdbc:mysql://' + address;
var dbUrl = instanceUrl + '/' + db;

// Create a new database within a Cloud SQL instance.
function createDatabase() {
  var conn = Jdbc.getConnection(instanceUrl, root, rootPwd);
  conn.createStatement().execute('CREATE DATABASE ' + db);
}

// Create a new user for your database with full privileges.
function createUser() {
  var conn = Jdbc.getConnection(dbUrl, root, rootPwd);

  var stmt = conn.prepareStatement('CREATE USER ? IDENTIFIED BY ?');
  stmt.setString(1, user);
  stmt.setString(2, userPwd);
  stmt.execute();

  conn.createStatement().execute('GRANT ALL ON `%`.* TO ' + user);
}

// Create a new table in the database.
function createTable() {
  var conn = Jdbc.getConnection(dbUrl, user, userPwd);
  conn.createStatement().execute('CREATE TABLE entries '
      + '(guestName VARCHAR(255), content VARCHAR(255), '
      + 'entryID INT NOT NULL AUTO_INCREMENT, PRIMARY KEY(entryID));');
}

// Write one row of data to a table.
function writeOneRecord() {
  var conn = Jdbc.getConnection(dbUrl, user, userPwd);

  var stmt = conn.prepareStatement('INSERT INTO entries '
      + '(guestName, content) values (?, ?)');
  stmt.setString(1, 'First Guest');
  stmt.setString(2, 'Hello, world');
  stmt.execute();
}

// Write 500 rows of data to a table in a single batch.
function writeManyRecords() {
  var conn = Jdbc.getConnection(dbUrl, user, userPwd);
  conn.setAutoCommit(false);

  var start = new Date();
  var stmt = conn.prepareStatement('INSERT INTO entries '
      + '(guestName, content) values (?, ?)');
  for (var i = 0; i < 500; i++) {
    stmt.setString(1, 'Name ' + i);
    stmt.setString(2, 'Hello, world ' + i);
    stmt.addBatch();
  }

  var batch = stmt.executeBatch();
  conn.commit();
  conn.close();

  var end = new Date();
  Logger.log('Time elapsed: %sms for %s rows.', end - start, batch.length);
}

// Read up to 1000 rows of data from the table and log them.
function readFromTable() {
  var conn = Jdbc.getConnection(dbUrl, user, userPwd);

  var sheet = SpreadsheetApp.getActiveSheet();
  var start = new Date();
  var stmt = conn.createStatement();
  stmt.setMaxRows(1000);
  var results = stmt.executeQuery('SELECT * FROM entries');
  var numCols = results.getMetaData().getColumnCount();

  while (results.next()) {
    var rowString = '';
    for (var col = 0; col < numCols; col++) {
      rowString += results.getString(col + 1) + '\t';
    }
    Logger.log(rowString);
    sheet.appendRow(['cLabel', rowString]);
  }

  results.close();
  stmt.close();

  var end = new Date();
  Logger.log('Time elapsed: %sms', end - start);
}

```

These networks are where the Google Apps Scripts connect to the SQL database from:

```
64.18.0.0/20
64.233.160.0/19
66.102.0.0/20
66.249.80.0/20
72.14.192.0/18
74.125.0.0/16
173.194.0.0/16
207.126.144.0/20
209.85.128.0/17
216.239.32.0/19
```

### Additional Improvements

You can use Google Sheets custom functions to interact with the SQL database. This involves extensive knowledge of Google Apps Scripts and Google Sheets programming.

Here is an article that provides some insight and a very simple example: http://www.mousewhisperer.co.uk/drivebunny/talking-to-the-server-from-apps-scripts-html-service/

### Command Line Setup of MySQL
 
Connect as root user using the instance password, create a database and then a user with access. For example:

```
[root@unxs hydrocarbon]# mysql -h 35.188.90.148 -u root -p
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 346
Server version: 5.7.14-google-log (Google)

Copyright (c) 2000, 2013, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> create database futures;
mysql> grant all on futures.* to futures identified by 'somepassword';
```

### Initial Import of CSV data

 1. Convert CSV data to SQL using an online service like http://www.convertcsv.com/csv-to-sql.htm.
 1. From a Linux server command line that is on a network that can access the SQL instance run the SQL created above.

```
[root@unxs2 hydrocarbon]# mysql -h 35.188.90.148 -u root -p futures < data.sql
```

### Resources

 1. JDBC service (Java Database Connectivity technology). In Apps Script, the JDBC service supports Google Cloud SQL. https://developers.google.com/apps-script/guides/jdbc
 1. More on scripting for Google Sheets. https://developers.google.com/apps-script/guides/sheets and https://developers.google.com/apps-script/guides/sheets/functions
