# Integrating a Database into a Web Service

You created a database and a table. You also created a module with functions to insert, update, select, and delete rows of the table. In this tutorial, you'll integrate the functions into a web service. The tutorial will refer to the service as a web API.

## Designing an Web API

Design an [Remote Procedural Call (RPC) style Web API](https://blog.jscrambler.com/rpc-style-vs-rest-web-apis/) where data read requests are processed with GET handlers and data change requests are processed with POST handlers. In this design, a request to update or delete data is considered a data change request. The API must be able to process the [query string](https://en.wikipedia.org/wiki/Query_string) of a GET request for parameters supplied by the user. The API must be able to process the body content of a POST request for JSON encoded parameters supplied by the user.

The API methods to be implemented are documented in _Adding Data_, _Selecting Data_, _Updating Data_, and _Removing Data_.

Information on the types of HTTP requests, including GET and POST, can be found [here](https://www.w3schools.com/tags/ref_httpmethods.asp).

Note: You can design an API where reads and changes are processed only GET handlers but that is not conventional. According to [Wikipedia](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods):

>The GET method requests a representation of the specified resource. Requests using GET should only retrieve data and should have no other effect.

## Setup

At the top of _app.js_ file, require the MemberDao module you created earlier like this:

```js
const MemberDao = require('./MemberDao.js');
```

Add the _app.use_ line below and make sure it comes after the line where the _app_ variable is defined:

```js
const app = express();

// ...

app.use(express.json());
```

The app.use loads feature where incoming requests (except for GET requests) are parsed for JSON data. The feature is provided by [express.json](https://expressjs.com/en/api.html#express.json).

## Adding Data

In the _app.js_ file, use [app.post](https://expressjs.com/en/api.html#app.post.method) to process a POST request at the path _/addMember_.

You must be able to process the request for JSON encoded parameters in the request body. The request must supply an _id_ parameter. This is the member id to select from the database.

The server should return a JSON formatted response with the structure below

```js
{
  resource: [ ... ], // an object representing the row that was added.
                     // the object should at least possess an 'id' property

  status: "good",    // possible values are 'good' or 'bad'

  statusDetails: "Row inserted."
}
```

The code should look like this:

```js
    let result = {
        resource: null,
        status: "good",
    };

    let name = req.query.name;

    MemberDao.insert(id)
        .then(function(dbResult) {
            result.resource = {
                id: dbResult.insertId,
                name: name
            };
            result.statusDetails = "Row inserted.";

            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened while inserting the row.";

            res.send(result);
        });
```

## Selecting Data

### Selecting One Row

In the _app.js_ file, use [app.get](https://expressjs.com/en/api.html#app.get.method) to process a GET request at the path _/getMember_.

You must be able to process the request for a query string. The you must process the string for a query parameter called _id_. This is the member id to select from the database.

The server should return a JSON formatted response with the structure below

```js
{
  resource: { ... }, // possible values are a row object on success or null on failure
  status: "good",    // possible values are 'good' or 'bad'
  statusDetails: "Row found."
}
```

The code should look like this:

```js
app.get('/getMember', function(req, res) {
    let result = {
        resource: null,
        status: "good",
    };

    let id = req.query.id;

    MemberDao.select(id)
        .then(function(row) {
            if (row) {
                result.resource = row;
                result.statusDetails = "Row found."
            } else {
                result.resource = null;
                result.status = 'bad';
                result.statusDetails = "Row not found."
            }
    
            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened during the search.";

            res.send(result);
        });
});
```

The [res.send](https://expressjs.com/en/api.html#res.send) function converts the object into a JSON string and ends the response so you don't use [res.write](https://nodejs.org/api/http.html#http_response_write_chunk_encoding_callback) and [res.end](https://expressjs.com/en/api.html#res.end) as shown below:

```js
let json = JSON.stringify(result);
res.write(json); // writes data
res.end(); // ends the response
```

You can test the API method by opening http://localhost:3000/getMember?id=1 in a web browser. You may changed the _id_ query parameter to whatever you want it to be.

### Selecting Many Rows

In the _app.js_ file, use [app.get](https://expressjs.com/en/api.html#app.get.method) to process a GET request at the path _/getMembers_.

The server should return a JSON formatted response with the structure below

```js
{
  resource: [ ... ], // possible values are an array of row objects on success or null on failure
  status: "good",    // possible values are 'good' or 'bad'
  statusDetails: "Row found."
}
```

The code should look like this:

```js
app.get('/getMembers', function(req, res) {
    let result = {
        resource: null,
        status: "good",
        statusDetails: ""
    };

    MemberDao.selectAll()
        .then(function(rows) {
            result.resource = rows;
            result.statusDetails = "Search completed.";

            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened during the search.";

            res.send(result);
        });
});
```

You can test the API method by opening http://localhost:3000/getMembers in a web browser.

## Updating Data

In the _app.js_ file, use [app.get](https://expressjs.com/en/api.html#app.post.method) to process a POST request at the path _/updateMember_.

You must be able to process the request for JSON encoded parameters in the request body. The request must supply an _id_ parameter. This is the member id to update in the database.

The server should return a JSON formatted response with the structure below

```js
{
  resource: [ ... ], // an object representing the row that was updated.
                     // the object should at least possess an 'id' property

  status: "good",    // possible values are 'good' or 'bad'

  statusDetails: "Row updated."
}
```

The code should look like this:

```js
app.post('/updateMember', function(req, res) {
    let result = {
        resource: null,
        status: "good",
    };

    let row = req.body;

    MemberDao.update(id, name)
        .then(function(dbResult) {
            result.resource = row;
            result.statusDetails = "Row updated.";

            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened during the row update."

            res.send(result);
        });
});
```

## Deleting Data

In the _app.js_ file, use [app.post](https://expressjs.com/en/api.html#app.post.method) to process a POST request at the path _/removeMember_.

You must be able to process the request for JSON encoded parameters in the request body. The request must supply an _id_ parameter. This is the member id to remove from the database.

The server should return a JSON formatted response with the structure below

```js
{
  resource: [ ... ], // an object representing the row that was added.
                     // the object should at least possess an 'id' property

  status: "good",    // possible values are 'good' or 'bad'

  statusDetails: "Row removed."
}
```

The code should look like this:

```js
app.get('/removeMember', function(req, res) {
    let result = {
        resource: null,
        status: "good",
    };

    let row = req.body;

    MemberDao.remove(row.id)
        .then(function(dbResult) {
            result.resource = row;
            result.statusDetails = "Row inserted.";

            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened while inserting the row.";

            res.send(result);
        });
});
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

app.use(express.json());

app.get('/', (req, res) => res.send('Hello World!'));

app.listen(port, () => console.log(`Example app listening on port ${port}!`));

app.get('/hello', function(req, res) {
    res.send('Hello World!')
});

app.get('/goodbye', function(req, res) {
    res.send('Goodbye!')
});

app.get('/addMember', function(req, res) {
    let result = {
        resource: null,
        status: "good",
    };

    let name = req.query.name;

    MemberDao.insert(id)
        .then(function(dbResult) {
            result.resource = {
                id: dbResult.insertId,
                name: name
            };
            result.statusDetails = "Row inserted.";

            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened while inserting the row.";

            res.send(result);
        });
});

app.get('/getMember', function(req, res) {
    let result = {
        resource: null,
        status: "good",
    };

    let id = req.query.id;

    MemberDao.select(id)
        .then(function(row) {
            if (row) {
                result.resource = row;
                result.statusDetails = "Row found."
            } else {
                result.resource = null;
                result.status = 'bad';
                result.statusDetails = "Row not found."
            }

            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened during the search.";

            res.send(result);
        });
});

app.get('/getMembers', function(req, res) {
    let result = {
        resource: null,
        status: "good",
        statusDetails: ""
    };

    MemberDao.selectAll()
        .then(function(rows) {
            result.resource = rows;
            result.statusDetails = "Search completed.";

            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened during the search.";

            res.send(result);
        });
});

app.post('/updateMember', function(req, res) {
    let result = {
        resource: null,
        status: "good",
    };

    let row = req.body;

    MemberDao.update(id, name)
        .then(function(dbResult) {
            result.resource = row;
            result.statusDetails = "Row updated.";

            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened during the row update."

            res.send(result);
        });
});

app.get('/removeMember', function(req, res) {
    let result = {
        resource: null,
        status: "good",
    };

    let row = req.body;

    MemberDao.remove(row.id)
        .then(function(dbResult) {
            result.resource = row;
            result.statusDetails = "Row removed.";

            res.send(result);
        })
        .catch(function(error) {
            result.resource = null;
            result.status = 'bad';
            result.statusDetails = "A database error happened while removing the row.";

            res.send(result);
        });
});
```
  </p>
</details>

## Summary

* You enabled the [express.json](https://expressjs.com/en/api.html#express.json) feature so the body content of POST requests is automatically parsed for JSON data.
* You implemented API methods for adding, selecting, updating, and deleting data.
* You used [req.query](https://expressjs.com/en/api.html#req.query) to process GET for user supplied parameters.
* You used [req.body](https://expressjs.com/en/api.html#req.body) to POST requests for user supplied parameters.
* You returned the user of the api a result object that a consistent, predictable structure and information for debugging.