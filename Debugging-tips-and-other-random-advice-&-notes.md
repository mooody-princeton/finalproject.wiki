- **ADVICE:** Random articles about MEAN stack web dev topics that I've found useful:
   - Angular promises: http://www.dwmkerr.com/promises-in-angularjs-the-definitive-guide/
   - Angular headers: http://spaghetti.io/cont/article/how-to-set-headers-in-angular-http/13/1.html#.WOgHwVPysxc
   - Express routing: https://expressjs.com/en/guide/routing.html
   - Mongoose basics: http://mongoosejs.com/docs/
   - JavaScript callback functions: http://javascriptissexy.com/understand-javascript-callback-functions-and-use-them/

- **NOTE:** When changing schemas (i.e. when updating models) and when changing routes in ExpressJS, you need to abort your server and launch it again using npm start. While views are automatically updated upon a page refresh, models and wiring can't. If your models were changed (i.e. you changed the schemas), it would be best if you wipe your database and start afresh, because new documents and old documents don't always mish-mash well together (different indices, could lead to querying errors, etc.).

***

**_DATABASES_**

- **NOTE:** MongoDB terminology:
   - Schema is an object that defines the structure of any documents that will be stored in your MongoDB collection; it enables you to define types and validators for all of your data items.
   - Model is an object that gives you easy access to a named collection, allowing you to query the collection and use the Schema to validate any documents you save to that collection. It is created by combining a Schema, a Connection, and a collection name.
   - A collection is just a bunch of documents (one post = one document, all posts are found in one collection).

- **DEBUGGING:** You can use curl http://localhost:3000/posts on the command line to examine the contents of your database. Useful for debugging. I used this to check if my data was being created and stored as I had intended; helped me narrow down the source of the error (was it due to the back-end not having the data it should have VS was it due to the front-end not extracting and using the back-end data correctly).

- **NOTE:** If you want to clear the local database to start anew, do this:
   - Launch the Mongo shell by typing `mongo` in your command line
   - `db = new Mongo().getDB(INSERT_DATABASE_NAME_HERE)`
   - `db.dropDatabase()`

- **NOTE:** A database is essentially just a bunch of collections (a bunch of Excel spreadsheets, if you will). You can manipulate the database through code, but you can also do so manually through the Mongo shell, as evidenced above. For example, you can examine the names of your collections, manually add/remove/update documents, etc.

- **NOTE:** In Mongoose, collection names are whatever first parameter you pass in the mongoose.model() function, uncapitalized, then with a "s" appended at the end.

***

**_GIT_**

- **NOTE:** If you screw up with Git and want to revert back to an older commit: 
   - Use `git push -f origin last_known_good_commit:branch_name`
   - Example: `git push -f origin commitnumber:master`