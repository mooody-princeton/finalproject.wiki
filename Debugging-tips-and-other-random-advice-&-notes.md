- **DEBUGGING:** You can use curl http://localhost:3000/posts on the command line to examine the contents of your database. Useful for debugging. I used this to check if my data was being created and stored as I had intended; helped me narrow down the source of the error (was it due to the back-end not having the data it should have VS was it due to the front-end not extracting and using the back-end data correctly).

- **NOTE:** When changing schemas (i.e. when updating models), you need to abort your server and launch it again using npm start. While views are automatically updated upon a page refresh, models can't.

- **NOTE:** If you screw up with Git and want to revert back to an older commit, use:
`git push -f origin last_known_good_commit:branch_name`
   - Example: `git push -f origin commitnumber:master`

- **NOTE:** If you want to clear the local database to start anew, do this:
   1) Launch the Mongo shell by typing `mongo` in your command line
   2) `db = new Mongo().getDB(INSERT_DATABASE_NAME_HERE)`
   3) `db.dropDatabase()`