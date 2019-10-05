# Making a Web Service

Web services are important for designing interactive web pages using Javascript. A web service takes an input and returns an output. An example of an input could be information for updating a user profile. An example of an output could the results of a song search. The input is typically supplied by a web page in response to a user clicking a button. A web service runs on a server. A web page runs in the user's web browser. The more buttons you add to an interactive web page, the more commands you need to implement in the web service.

This tutorial provides an introduction to making a web service using Node.js. It shows you how to setup a new project in [WebStorm](https://www.jetbrains.com/webstorm/) and develop the service using a web framework called [Express](https://expressjs.com/).

## Setting Up Your Development Environment

Make sure your development environment is setup according to the article [here](home).

## Creating a New Project in Web Storm

Run WebStorm.

### Creating a New Project For The First Time
If you haven't created a project before in WebStorm, you will see this page:

![Welcome](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/webstorm-welcome.PNG)

Click _Create New Project_.

### Creating another New Project

If you have created a new project before, WebStorm will automatically open the last project you worked on.

To create a new project, click File > Project …

### Setting up New Project

At _New Project_, select _Node.js. In the _Location_ box, name the project _nodejs-workshop-tutorial_ as shown below:

![New Project 1](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/webstorm-new-project1.PNG)

Click _Create_.

If you see a popup that says "Windows Defender Firewall has blocked some features of this app", allow WebStorm to access Private and Public networks.

If you see a popup that asks if you want to open the project in the same window or new window, click _New Window_.

![New Project 3](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/webstorm-new-project3.PNG).

You should see your new project:

![New Project 4](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/webstorm-new-project4.PNG)

## Locating Your Project Files

Select and right-click _nodejs-workshop-tutorial_ node in the project menu. Click _Show in Explorer_. You should see a folder called _nodejs-workshop-tutorial_. This is your _Project Folder_.

Enter the folder. You should see these files:

![New Project 5](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/webstorm-new-project5.PNG)

We call the location of the files within the folder the _Project Folder's Root_.

The _.idea_ folder contains WebStorm project settings. The _package.json_ file contains Node Package Manager (NPM) settings. NPM makes extending your project with other people's code easy.

We'll add more files to the folder later.

## Adding Express.js

To save time writing a web service, we will use a web framework by a project called [Express](https://expressjs.com/). According to the project:

> Express provides a thin layer of fundamental web application features, without obscuring Node.js features that you know and love

In WebStorm, select and right-click _nodejs-workshop-tutorial_ node in the project menu. Click _Open in Terminal_.

You should see a terminal at the bottom of WebStorm. In the terminal, enter:

`npm install express --save`

Notice the npm command updates the _package.json_ file.

## Creating the app.js file

Create a new file in the _Project Folder's Root_ called app.js. To do this in WebStorm, select and right-click _nodejs-workshop-tutorial_ node in the project menu. Click New > JavaScript File.

![App.js File](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/webstorm-new-project7.PNG)

In the file add these lines:

```js
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => res.send('Hello World!'));

app.listen(port, () => console.log(`Example app listening on port ${port}!`));
```

This is enough code to create our first app. The app acts as a web service. 

## Running and Understanding the app.js File

To _run_ your app.js file, go to Webstorm, right-click your app.js file and click _Run 'app.js'_. If you point your web browser to the url:

http://localhost:3000

You should see **hello world** as the output. The url called the _server root url_.

We'll discuss what each line does.

```js
const express = require('express');
```

The `require` keyword loads the _express_ module into a constant called _express_. A module is a package of reusable javascript code.

The _express_ constant holds a [function](https://expressjs.com/en/api.html#express) exported by the _express_ module.

>Note: At the time of writing, Node.js is transitioning from using `require` to `import` for loading a module. The `import` keyword is experimental and not enabled by default so we will not tell Node.js to load modules that way. For more information about the `import` keyword, click [here](https://nodejs.org/api/esm.html#esm_introduction)

We call the _express_ constant like a function to create an [app](https://expressjs.com/en/api.html#app) object.

```js
const app = express();
```

Our app will listen to port 3000 for web requests by web browsers.

```js
const port = 3000;
```

In the statement below, we use the app's [get](http://expressjs.com/en/api.html#app.get.method) function to make our app listen for HTTP [GET](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods) requests at '/' or the _server root url_. Each time you view the _server root url_ in a web browser, the browser sends a GET request.

```js
app.get('/', (req, res) => res.send('Hello World!'));

/* the statement below also does the same thing: */

/*

app.get('/', function(req, res) { 
  res.send('Hello World!') 
});

*/
```

The statement uses the [arrow function](https://learnersbucket.com/tutorials/es6/fat-arrow-function/) to compactly write a [function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/function) expression. 

The _get_ function takes two parameters called the _path_ and the _callback_ in that order. The [path](http://expressjs.com/en/api.html#path-examples) is a string and can contain wildcards. The _callback_ is a function we design. Callbacks are like tasks. Node.js will run a task when the time is right. Our callback expects two parameters. The _req_ parameter means request and _res_ parameter means response. The [request](http://expressjs.com/en/api.html#req) and [response](http://expressjs.com/en/api.html#res) parameters are passed to our function by _Express_ whether we need them or not. Notice we use the response parameter to send information back to the web browser.

We call [listen](http://expressjs.com/en/api.html#app.listen) with the port number to start the web service:

```js
app.listen(port, () => console.log(`Example app listening on port ${port}!`));
```

The second parameter of listen is a callback function we design. In this function, we just log an event to the console.

## Extending the web service

Let's extend the web service with two methods called _/hello_ and _/goodbye_. At the bottom of app.js, add this lines:

```js
app.get('/hello', function(req, res) { 
  res.send('Hello World!') 
});

app.get('/goodbye', function(req, res) { 
  res.send('Goodbye!') 
});
```

Change the '/' GET method to this:
```
app.get('/', function(req, res) { 
  res.send('Welcome to our web service!') 
});
```

Stop and run the _app.js_ file again in WebStorm. You can see your new GET methods here:

http://localhost:3000/hello

http://localhost:3000/goodbye

## Summary

* You learned how to setup an Integrated Development Environment called WebStorm.
* You created a web service with _/hello_ and _/goodbye_ GET methods.
