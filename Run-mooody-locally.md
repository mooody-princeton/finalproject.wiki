**Getting started (AS OF APRIL 30, ALSO REFER TO LINDY'S INSTRUCTIONS BELOW)**

1. Clone this repository: https://github.com/mooody-princeton/finalproject (one-time) 
2. Install MongoDB, Node, npm (one-time)
3. On command line, navigate to 'mooody' folder
4. Initialize dependencies with `npm install` (one-time)
5. `npm install [package name] --save` the following packages: jsonwebtoken, express-jwt, passport, and passport-local (one-time)
6. In another tab or window, run Mongo with `mongod`
7. In another tab or window, run Node with `npm start`
8. In web browser, navigate to http://localhost:3000/

***

**AS OF APRIL 30, SKIP THIS SECTION AND PLEASE REFER TO LINDY'S INSTRUCTIONS BELOW**

IMPORTANT! As of April 8, mooody now requires a single-document collection named "socialmood" in the database to run. So, right after you do "npm install" and "mongod" (really important that you do mongod; can't open the database if you don't set a connection through mongod), but BEFORE you do "npm start", make sure you do the following:
1) Open a shell terminal. Doesn't matter what directory you're in. Open the Mongo shell by typing:
`mongo`
2) Assuming that we're all still using the "news" database (see app.js), open this database by typing:
`db = new Mongo().getDB('news')`. Next, drop the database: `db.dropDatabase()`.
3) Open the database again: `db = new Mongo().getDB('news')`. Now, we're going to insert one document into a new collection called "socialmood" (with default values of 1 for every mood, so we never get an awkward empty chart), by doing the following:
`db.socialmood.insert({happy:1,angry:1, sad:1})`
4) Write the following to make sure the collection was indeed created with the single document:
`db.socialmood.find()`
5) It all is well, you can now exit the Mongo shell by simply typing:
`quit()`

***

**Running locally with Sendgrid 4/30/17**

*REMEMBER TO LOG OUT FIRST*

1) Download Xiao's sendgrid.env that contains the API key.
2) Place this file in the `finalproj` folder, outside of `mooody`.
3) Run `mongod`.
4) In a separate window, run `mongo`.
5) Get the mooody database: `db = new Mongo().getDB('news')`. Next, drop the database: `db.dropDatabase()`. Then, create a new mooody database: `db = new Mongo().getDB('news')`. Finally, insert the socialmood document: `db.socialmood.insert({happy:1, relaxed:1, couldbebetter:1, stressed:1, angry:1, sad:1})`. Verify that the collection was created with a single document: `db.socialmood.find()`. If all is well, exit: `quit()`.
6) In the terminal window you will be running NPM in, `cd` to the `finalproj` folder. In that window, type `source ./sendgrid.env`. Make sure that the environment variable was set correctly: `echo $SENDGRID_API_KEY`. You must do this step every time you open a new Terminal window in which you want to run NPM. `cd` into the `mooody` folder and run `npm start`.
7) Optional: Before starting the server, change the toEmail in `index.js` to your own email to receive all the verification codes for testing purposes.

**Running locally with Sendgrid and mLab**
1) Make sure the .env files for Sendgrid and mLab are in the `mooody` folder.
2) Run `source ./filename.env` for both files.
3) Run `npm start`.