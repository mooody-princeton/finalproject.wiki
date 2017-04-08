1. Clone this repository: https://github.com/mooody-princeton/finalproject (one-time) 
2. Install MongoDB, Node, npm (one-time)
3. On command line, navigate to 'mooody' folder
4. Initialize dependencies with `npm install` (one-time)
5. `npm install [package name] --save` the following packages: jsonwebtoken, express-jwt, passport, and passport-local (one-time)
6. In another tab or window, run Mongo with `mongod`
7. In another tab or window, run Node with `npm start`
8. In web browser, navigate to http://localhost:3000/


***

IMPORTANT! As of April 8, mooody now requires a single-document collection named "socialmood" in the database to run. So, right after you do "npm install", but BEFORE you do "npm start" and "mongod", make sure you do the following:
1) Open a shell terminal. Doesn't matter what directory you're in. Open the Mongo shell by typing:
`mongo`
2) Assuming that we're all still using the "news" database (see app.js), open this database by typing:
`db = new Mongo().getDB('news');`
3) Now, we're going to insert one document with DUMMY VALUES (this will change very soon when I finish the implementation) into a new collection called "socialmood", by doing the following:
`db.socialmood.insert({happy:14, sad:10, angry:6})`
4) Write the following to make sure the collection was indeed created with the single document:
`db.socialmood.find()`
5) It all is well, you can now exit the Mongo shell by simply typing:
`quit()`