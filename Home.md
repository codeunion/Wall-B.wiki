## Wall-B; A Social Network for Parodies

You've tangoed with twitter and sang with sinatra; now you get to disco with [databases][database]. Almost every single web application is backed with some kind of database; and so is Wall-B!


### What's this "Sqlite" thing?!
Sqlite is a database program that stores the database in a single file on your computer. This database is interacted with using [SQL][sql]. 

Once you've created a few walls from the web interface; try creating a `scratch.rb` with the following:

```
require 'sqlite3'
# This is a gem for interacting with sqlite3 databases. Here's the docs: http://rdoc.info/github/luislavena/sqlite3-ruby


db = SQLite3::Database.new "development.db" 
# The argument you pass in should match the .db file that was created in 
# your project directory when you ran the app.

puts db.execute "select * from walls"
# HOLY WOW! An array of arrays. It's a bit of a pain to read though...

db.results_as_hash = true
puts db.execute "select * from walls"
# EVEN BETTER! An array of hashes! Now we can see what data is in which column!

# Let's see what else we can do:

puts db.class # This tells us what `datatype` the `db` variable is. Look familiar? (See line 2!)
# If we want to figure out what this class does; we should check the docs! http://rdoc.info/github/luislavena/sqlite3-ruby/SQLite3/Database
# Phew, that's a bit overwhelming! All those methods! The ones we care about most are:
# * `execute`
# * `table_info`
# * `query`
# We'll stick with those!

puts db.table_info('walls')
# What does this.. I mean... what? Is that an array of column definitions! That's kind of cool
```

As you can see, the `sqlite3` gem is pretty sweet! It lets you manipulate databases!

![Ermagherd! Dayterbases!](https://pbs.twimg.com/media/BqChyxYIIAIR0Ho.png:large)


### What's this DataMapper thing?!
DataMapper is a tool that makes it easy to define [database schemas][database-schemas] and interact with them directly. 

Start with the following scratch.rb; then try to use the [datamapper getting started documentation](http://datamapper.org/getting-started.html) to create a "todo" database that has both a `Task` and a `Category` model. The `Category` should "have many" `Task`s and the `Task` should "belong to" a `Category`.

Good luck!

```
require 'data_mapper'
require 'sqlite3'
DataMapper.setup(:default, "sqlite:scratch.db")

# Fill in your models here

DataMapper.finalize
DataMapper.auto_upgrade!

# Do stuff with your models!
```
﻿[database]:https://github.com/codeunion/web-fundamentals/wiki/Glossary#database
﻿[database-schemas]:https://github.com/codeunion/web-fundamentals/wiki/Glossary#schema-database
[relational-database]:https://github.com/codeunion/web-fundamentals/wiki/Glossary#relational-database
﻿[sql]:https://github.com/codeunion/web-fundamentals/wiki/Glossary#sql-structured-query-language
