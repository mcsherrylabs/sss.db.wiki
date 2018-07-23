## Why? (V DRAFT)

There exists Doobie for pure functional access, scalike for basic jdbc wrapping and [everything in between](https://medium.com/@takezoe/database-access-libraries-in-scala-7aa7590aa3db). 

## Why sss.db?

sss.db began life several years ago (< 2015) when Doobie was unheard of and Slick was by far the most commonly used idiom for relational db access and it felt very unnatural, I wanted comfortable easy access to large  simple tables.

```
Db()
.table("employees")
.find(name -> "Alan")
```

Or 

```
val db = Db()
val allDomainObjs = for {
      name <- tableNames // salary tables are named after each month!
      table = db.table(name)
      rows <- table.toPaged(300)
      row  <- rows
      if(row[Long](salaryCol) > 100000)
    } yield (row -> Domain(row))
```

So sss.db is the result of adding the minimum amount of functionality needed at the time and it's evolved on a unique path to support blockchain applications in particular the manipulation of Blobs and byte arrays. 

## Query

Provide the database instance with a SELECT statement to which a where clause can be added and a raft of read 
only operations are instantly available 

```

def select(sql: String): Query 

val query = db.select("SELECT name, age from EMPLOYEE")

``` 

filter, find, foreach, flatMap, apply, get and many more are all available on the query instance. Query provides an imperfect but useful bridge between the world of sql resultsets and the FilterMonadic trait (via Seq).

## View 
A View extends a Query and also provides some utility methods such as count and max.

## Table
A Table is an update-able view. So to make life simple create views (update-able as per the rules of relational databases) and use them from sss.db allowing the database to do the heavy lifting. Note that an update-able View can be retrieved as a table in order to update it.

