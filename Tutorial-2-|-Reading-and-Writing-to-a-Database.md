# Reading and Writing to a Database

You created a web service with /hello and /goodbye GET methods. In this tutorial, you'll create a database and a table for an app. You will create a module that can insert, update, select, and delete rows of the table.

## Setup

You will be implementing a database using [sqlite](https://github.com/mapbox/node-sqlite3).

Install sqlite using the npm command. You may use the WebStorm terminal for this.

`npm install sqlite3 --save`

In the _node_modules_ folder of your project, you should see a _sqlite3_ folder.

## Designing the Database

Design an app that lists members in UH Makers. The design involves designing a database. The database admin on your team has determined the database will need just a _members_ table. The table design and test data is given below:

### members

| id | name | email |
| - | - | - |
| 1 | Clark | clark@uh.edu |
| 2 | Goku | goku@uh.edu |
| 3 | Saitama | saitama@uh.edu |

The database admin will provide you the _sql_ code to create and manage the database. You must use the _sqlite3_ module to run the code and process the _sql_ results for information the app needs.

## Creating the Database

Design a [module](https://nodejs.org/api/modules.html) that has functions for creating and managing the database. Managing the database involves inserting, updating, selecting, and deleting data. The module should mainly manage the _members_ table. If you extend the database with new tables, you should create new modules to manage those tables. This implements [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns). Modules that interact with the database are called Database Access Objects (DAO).

Create a file called _MembersDao.js_ in the root of the project folder. The file should look like this:

```js
let sqlite3 = require("sqlite3");

module.exports.dbFilePath = "db.sqlite";
module.exports.db = null;

// In this design, we use module.exports to make dbFilePath and db public. 
// This means outside code can read and write to those variables.
//
// If we wanted to make dbFilePath and db private, we would define them like so:
// 
// let dbFilePath = "db.sqlite"
// let db = null
```

You'll be using _sqlite3_ to interact with the sqlite module you installed. You'll be creating the database at the location pointed by _dbFilePath_. According to _dbFilePath_, the location will be the root of the project folder and the file name will be "db.sqlite". You'll be using _db_ to manage the [database](https://github.com/mapbox/node-sqlite3/wiki/API#database) connection.

You'll anticipate outside code will read or write to _dbFilePath_ and _db_ so you attach those variables to _module.exports_. The code outside the module can access the variables like so:

```js
let memberDao = require("MemberDao")
console.log(memberDao.dbFilePath) // prints the database file path
```

Add a _createDatabase_ function to MembersDao.js that takes no parameters and returns no value. The function should perform the following actions:

* create a database at the location pointed by _dbFilePath_ using [sqlite3.Database](https://github.com/mapbox/node-sqlite3/wiki/API#new-sqlite3databasefilename-mode-callback)
* print an error message using [console.error](https://developer.mozilla.org/en-US/docs/Web/API/Console/error)
* save the database connection to _db_

The _createDatabase_ function should be assigned to _module.exports_ so your main code can call the function directly.

The function should look like this:

```js
module.exports.createDatabase = function() {
    module.exports.db = new sqlite3.Database(module.exports.dbFilePath, (err) => {
        if (err) {
            console.error('Could not connect to database', err)
        }
    })
};
```

Using _module.exports_ in your code only makes sense if you're designing the file to be a Node.js module. This is what you're doing above. Properties you assign to _module.exports_ can be read, written, or called by code that [require](https://nodejs.org/en/knowledge/getting-started/what-is-require/) your module.

The _sqlite3.Database_ function creates a connection to the database. The function takes _dbFilePath_ and an optional error handling function as parameters. The _sqlite3.Database_ function returns a [database](https://github.com/mapbox/node-sqlite3/wiki/API#database) connection which we store in _db_.

## Creating the Table

Add a _createTable_ function to _MemberDao.js_ that takes no parameters and returns a [Promise](https://medium.com/dev-bits/writing-neat-asynchronous-node-js-code-with-promises-32ed3a4fd098). The function should perform the following actions:

* create the _members_ table discussed in _Designing the Database_ using [db.run](https://github.com/mapbox/node-sqlite3/wiki/API#databaserunsql-param--callback)
* _reject_ the promise if a database error occurs and give an error message as the reason
* _resolve_ the promise if no error occurs and give a success message as the reason.

The database admin has given you the _sql_ code to create the table below:

```sql
CREATE TABLE IF NOT EXISTS members (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT
    )`
```

The _createTable_ function should be assigned to _module.exports_.

The function should look like this:

```js
module.exports.createTable = function() {
    let sql = `
    CREATE TABLE IF NOT EXISTS members (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT
    )`;

    let params = [];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.run(sql, params, function (err) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                let result = "Success!";

                resolve(result);
            }
        });
    });

    return promise;
};
```

You want to use Promises because using the _sqlite3_ module often requires you to write asynchronous code that is characteristically messy to read. Promises can make that code [neater](https://medium.com/dev-bits/writing-neat-asynchronous-node-js-code-with-promises-32ed3a4fd098). Asynchronous code is typically implemented with callback functions. Asynchronous code, compared to synchronous code, does not [block](https://nodejs.org/de/docs/guides/blocking-vs-non-blocking/) your whole app from running while the code is being evaluated. This code can give your app a tremendous speed advantage but it can be clumsy to write without promises. In this tutorial, you'll be integrating the results of the callback functions into promises. You want to use the promise system so sequential logic can be implemented easier.

The promise above that takes a _executor_ callback function as a parameter. The _executor_ expects expects two parameters called _resolve_ and _reject_. The Promise system automatically passes these parameters to the function.

In the _executor_, the _db.run_ function takes the _sql_ code, an empty _params_ array, and a callback function as parameters. The _sqlite3_ module runs your callback function after running the _sql_ code. The _resolve_ and _reject_ parameters are used to update the status of the promise and give a reason for the status. The reason can be an integer, a string, an array, or object.

Promises lets us write sequential logic and error handling like so:

```js
const MemberDao = require('./MemberDao.js');

MemberDao.createTable()
    .then(function(result) { console.log(result); }) // prints "Success!"
    .catch(function(result) { console.log(result); }); // prints an error from sqlite3
```

Above, the sequential logic and error handling are implemented using a [promise chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises#Chaining) of _then_ and _catch_ functions.

## Setting up Automatic Database and Table Creation

Call _createDatabase_ and _createTable_ when the _MemberDao.js_ module is loaded. In the _MemberDao.js_ file, add lines like this:

```js
module.exports.createDatabase();
module.exports.createTable();
```

Make app.js _require_ the MemberDao.js module. The _app.js_ file should look like this:

```js
const express = require('express');
const app = express();
const port = 3000;
const MemberDao = require('./MemberDao.js');

app.get('/', (req, res) => res.send('Hello World!'));

app.listen(port, () => console.log(`Example app listening on port ${port}!`));

app.get('/hello', function(req, res) {
    res.send('Hello World!')
});

app.get('/goodbye', function(req, res) {
    res.send('Goodbye!')
});
```

Test your changes by running _app.js_ in WebStorm. You should see no errors in the terminal and a _db.sqlite_ file created in the project folder.

## Inserting Data

Add an _insert_ function to _MemberDao.js_ that takes the member _name_ as a parameter and returns a Promise. The function should perform the following actions:

* insert a member using the _name_ and [db.run](https://github.com/mapbox/node-sqlite3/wiki/API#databaserunsql-param--callback)
* _reject_ the promise if a database error occurs and give an error message as the reason
* _resolve_ the promise if no error occurs and give a _member object_ as the reason

The _member object_ should have this format:

```js
{
  id: 0 // the new member id. the database automatically creates the id
}
```

The database admin has provided the _sql_ code for adding a member below:

```sql
INSERT INTO members (name) VALUES (?)
```

The '?' symbol is known to the _sqlite3_ module as placeholders. Your function must fill in the placeholder above with the member's name.

The _insert_ function should be assigned to _module.exports_.

The function should look like this:

```js
module.exports.insert = function(name) {
    let sql = 'INSERT INTO members (name) VALUES (?)';

    let params = [name];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.run(sql, params, function (err) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                let result = { id: this.lastID };

                resolve(result)
            }
        });
    });

    return promise;
};
```

In the code above, the _params_ array is used to fill in the placeholder in the _sql_ code. This array passed to _db.run_. If there was no placeholders in the _sql_ code, you would leave the _params_ array empty. If there were multiple placeholders in the _sql_ code, you would add many items in the _params_ array.

The _id_ for the _member object_ is obtained from _this.lastID_. The value of _this.lastID_ is the latest id inserted into the database. The value is automatically set by the _sqlite3_ module. Accessing _this.lastID_ only makes sense when you're writing code inside the callback function defined in the third parameter of _db.run_.

Next, add an _insertTestData_ function to _MemberDao.js_ that takes no parameters and returns no value. The function should populate the _members_ table with the test data discussed in _Designing the Database_. The function should be assigned to _module.exports_.

The function should look like this:

```js
module.exports.insertTestData = function() {
    module.exports.insert("Clark");
    module.exports.insert("Goku");
    module.exports.insert("Saitama");
};
```

## Selecting Data

### Selecting One Row

Add a _select_ function to _MemberDao.js_ that takes the member _id_ as a parameter and returns a Promise. The function should perform the following actions:

* _reject_ the promise if a database error occurs and give an error message as the reason
* _resolve_ the promise if no error occurs and give a _row_ object as the reason where _row_ is the member we want to select

The database admin has given you the _sql_ code to select a member from the database below:

```sql
SELECT * FROM members WHERE name = ?
```

The _select_ function should be assigned to _module.exports_.

The function should look like this:

```js
module.exports.select = function(id) {
    let sql = 'SELECT * FROM members WHERE id = ?';

    let params = [id];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.get(sql, params, function (err, row) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                resolve(row)
            }
        });
    });

    return promise;
};
```

We use the [db.get](https://github.com/mapbox/node-sqlite3/wiki/API#databasegetsql-param--callback) function to select one row from the _sql_ results and discard the rest. Since we designed our _sql_ code to get one result, no other results will be discarded.

Notice _db.get_ takes three parameters like _db.run_. The third parameter is a callback function that expects an error and _row_ parameter. The _row_ is an object and is our _sql_ result. The _sqlite3_ module will run your callback function and supply the two parameters after it processes your _sql_ code.

### Selecting All Rows

Add a _selectAll_ function to _MemberDao.js_ that takes no parameters and returns no values. The function should perform the following actions:

* _reject_ the promise if a database error occurs and give an error message as the reason
* _resolve_ the promise if no error occurs and give an array of _row_ objects as the reason where the array is all the members we want to select

The database admin has given the _sql_ code to select all the members below:

```sql
SELECT * FROM members
```

The _selectAll_ function should be assigned to _module.exports_.

The function should look like this:

```js
module.exports.selectAll = function() {
    let sql = 'SELECT * FROM members';

    let params = [];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.all(sql, params, function (err, rows) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                resolve(rows)
            }
        });
    });

    return promise;
};
```

We use the [db.all](https://github.com/mapbox/node-sqlite3/wiki/API#databaseallsql-param--callback) function to select all rows from the _sql_ results. In the code above, _rows_ is an array of objects and is our _sql_ results.

## Updating Data

Add an _update_ function to _MemberDao.js_ that takes the member _id_ and _name_ as parameters and returns a Promise. The function should perform the following actions:

* locate the member by _id_ and update the _name_ using [db.run](https://github.com/mapbox/node-sqlite3/wiki/API#databaserunsql-param--callback)
* _reject_ the promise if a database error occurs and give an error message as the reason
* _resolve_ the promise if no error occurs and give a _member object_ as the reason

The _member object_ should represent the updated member and have this format:

```js
{
  id: 1,
  name: 'john doe'
}
```

The database admin has given the _sql_ code to update a member below:

```sql
UPDATE members SET name = ? WHERE id = ?
```

The _update_ function should be assigned to _module.exports_.

The function should look like this:

```js
module.exports.update = function(id, name) {
    let sql = 'UPDATE members SET name = ? WHERE id = ?';

    let params = [name, id];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.run(sql, params, function (err) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                let result = {
                    id: id,
                    name: name
                };

                resolve(result)
            }
        });
    });

    return promise;
};
```

The _sql_ code has two placeholders so the _params_ array has two items for _id_ and _name_. The order of the items matter.

## Deleting Data

Add a _remove_ function to _MemberDao.js_ that takes the member _id_ as a parameter and returns a Promise. The function should perform the following actions:

* locate the member by id in the database and delete the member using [db.run](https://github.com/mapbox/node-sqlite3/wiki/API#databaserunsql-param--callback)
* _reject_ the promise if a database error occurs and give an error message as the reason
* _resolve_ the promise if no error occurs and give a _member object_ as the reason

The _member object_ should represent the deleted member and have this format:

```js
{
  id: 1
}
```

The _remove_ function should be assigned to _module.exports_.

The function should look like this:

```js
module.exports.remove = function(id) {
    let sql = 'DELETE FROM members WHERE id = ?';

    let params = [id];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.run(sql, params, function (err) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                let result = {
                    id: id
                };

                resolve(result)
            }
        });
    });

    return promise;
};
```
## Testing the Code

You must test the code before developing the code more. A software engineer on your team has written tests for the _insert_, _select_, _update_, _remove_ methods you implemented. The tests use [Mocha](https://mochajs.org/) to make writing tests easier.

A typical test has three parts called [arrange, act, and assert](https://hackernoon.com/a-crash-course-on-testing-with-node-js-6c7428d3da02) where the test

* arranges the preconditions and necessary inputs
* acts on or runs the code to be tested, and
* assert the expected results have occurred

We won't cover how to create a test in this tutorial but we'll learn how to run one.

First, install Mocha. To do this in WebStorm, open a terminal and run this command:

```bash
npm install mocha --save
```

Second, create a _tests_ folder at the root of the project and copy all the test files from [here](https://github.com/ieee-uh-makers/nodejs-workshop) into this folder.

Third, edit your _package.json_ file and make your _scripts_ section look like the json fragment below:

```
  "scripts": {
    "test": "mocha ./test"
  },
```

Finally, run the tests. To do this in WebStorm, open a terminal and run this command:

```
npm run test
```

You should see output like this:

```
C:\Users\user\WebstormProjects\nodejs-workshop-tutorial>npm run test

> nodejs-workshop-tutorial@1.0.0 test C:\Users\user\WebstormProjects\nodejs-workshop-tutorial
> mocha ./test

  MemberDaoTest
    #insert
      √ should insert a member
    #select
      √ should select a member
      √ member should have an id property
    #selectAll
      √ should select all members
    #update
      √ should update a member
    #remove
      √ should remove a member

  6 passing (228ms)

C:\Users\user\WebstormProjects\nodejs-workshop-tutorial>
```

## Final Code Review

The code discussed on this page is given below so you can check your work.

<details>
  <summary>app.js</summary>
  <p>

```js
const express = require('express');
const app = express();
const port = 3000;
const MemberDao = require('./MemberDao.js');

app.get('/', (req, res) => res.send('Hello World!'));

app.listen(port, () => console.log(`Example app listening on port ${port}!`));

app.get('/hello', function(req, res) {
    res.send('Hello World!')
});

app.get('/goodbye', function(req, res) {
    res.send('Goodbye!')
});
```
  </p>
</details>

<details>
  <summary>MemberDao.js</summary>
  <p>

```js
let sqlite3 = require("sqlite3");

module.exports.dbFilePath = "db.sqlite";
module.exports.db = null;

module.exports.createDatabase = function() {
    module.exports.db = new sqlite3.Database(module.exports.dbFilePath, (err) => {
        if (err) {
            console.error('Could not connect to database', err)
        }
    })
};

module.exports.createTable = function() {
    let sql = `
    CREATE TABLE IF NOT EXISTS members (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT
    )`;

    let params = [];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.run(sql, params, function (err) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                let result = "Success!";

                resolve(result);
            }
        });
    });

    return promise;
};

module.exports.insert = function(name) {
    let sql = 'INSERT INTO members (name) VALUES (?)';

    let params = [name];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.run(sql, params, function (err) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                let result = { id: this.lastID };

                resolve(result)
            }
        });
    });

    return promise;
};

module.exports.insertTestData = function() {
    module.exports.insert("Clark");
    module.exports.insert("Goku");
    module.exports.insert("Saitama");
};

module.exports.select = function(id) {
    let sql = 'SELECT * FROM members WHERE id = ?';

    let params = [id];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.get(sql, params, function (err, row) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                resolve(row)
            }
        });
    });

    return promise;
};

module.exports.selectAll = function() {
    let sql = 'SELECT * FROM members';

    let params = [];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.all(sql, params, function (err, rows) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                resolve(rows)
            }
        });
    });

    return promise;
};

module.exports.update = function(id, name) {
    let sql = 'UPDATE members SET name = ? WHERE id = ?';

    let params = [name, id];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.run(sql, params, function (err) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                let result = {
                    id: id,
                    name: name
                };

                resolve(result)
            }
        });
    });

    return promise;
};

module.exports.remove = function(id) {
    let sql = 'DELETE FROM members WHERE id = ?';

    let params = [id];

    let promise = new Promise(function(resolve, reject) {
        module.exports.db.run(sql, params, function (err) {
            if (err) {
                console.error('Error running sql ' + sql);
                console.error(err);
                reject(err);
            } else {
                let result = {
                    id: id
                };

                resolve(result)
            }
        });
    });

    return promise;
};

```
  </p>
</details>

## Summary

* You installed the _sqlite3_ module for Node.js
* You created a Node.js module and used _module.exports_ to make functions publicly accessible
* You used Promises to write Asynchronous code
* Your module can create a database and a table
* Your module can insert, update, select, and delete rows of a table
* You ran tests that use a Javascript test framework called Mocha