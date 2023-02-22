The mysql module supports [MySQL](http://www.mysql.com/), and uses its [prepared statement](http://dev.mysql.com/tech-resources/articles/4.1/prepared-statements.html) API. This allows SQL queries with parameters to be constructed safely without the risk of [SQL injection](http://en.wikipedia.org/wiki/SQL_injection) vulnerabilities.

# Sconescript Interface
In addition to the standard module interface, it also has the following:

## Properties

Name	Type	Descripion
profile-name	[Profile](https://www.sconemad.com/sconeserver/modules/mysql/Profile/) object	Access mysql profile object by name

## Methods

### add ( name : String, database : String, username : String, password : String) [Admin]
Adds a database access profile with the specified name.
The database argument can be simply a database name, if it resides on the local machine, or a string in the form "host:database" or "host:port:database" if it is remote.
The username and password strings are used to login to the database.

# Example

```
[In config file]
# Setup database connection profile
mysql.add("myprofile","database","username","password");
```

In this example the database contains a table called websites, which contains some website links.

```
[In sconesite script]
# Create a query that will select website details for a given category
ref query = mysql.myprofile.Query("SELECT name,url FROM websites WHERE category = ?");

# Use this to get all news sites
query.exec("News");

# Fetch and print out each result
while (query.next_result()) {

  ref result = query.result;
  print(result.name + " : " + result.url + "\n");

}
```
