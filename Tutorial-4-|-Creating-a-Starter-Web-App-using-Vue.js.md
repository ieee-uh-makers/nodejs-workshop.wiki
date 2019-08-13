# Creating a Starter Web App using Vue.js

You created an web API for inserting, selecting, updating, and deleting data from a database. In this tutorial, you will create a starter web app that you'll extend in later tutorials. Your app will eventually use the web API you created.

This tutorial has been adapted from Angular 2's [Tour of Heroes](https://angular.io/tutorial) app.

## Designing the User Interface

Design the user interface using a framework called [Vue.js](https://vuejs.org/).

The code for the interface can be written in [ECMAScript 2016](https://www.ecma-international.org/ecma-262/7.0/) (a recent version of Javascript). However, the code must be translated into code compatible with older browsers that do not support this version of ECMAScript. [Babel](https://babeljs.io/) can be used as the translator.

## Installing Vue.js

In WebStorm, right-click the _root folder_ of your project and click _Open in Terminal_.

Create a new Vue.js project in the directory _www_.

```sh
npx @vue/cli create www
```

The `npx` tool was included in your installation of `npm` which was done in the first tutorial. The `npx` tool makes it easy to run commands from packages you download. If it can't find the package it will download the package and run the command without installing the package globally.

If prompted for a _preset_, select the default one (for babel/eslint).

This will install a Vue.js template app in the _www_ directory that you can customize and extend.

To see what the app looks like, enter these commands into the terminal:

```sh
cd www
npm run serve
```

The terminal will invite you to open http://localhost:8080/ in your web browser. You should see your app welcoming you as shown below:

![New App](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/vue-newapp.PNG)

## Integrating Vue.js app with Node.js

The `npm run serve` command uses the [serve](https://www.npmjs.com/package/serve) package instead of your Node.js code to serve the app over the network but it won't serve your web API. You want Node.js serve the app and the API so you don't have to maintain two web servers. You must integrate the Vue.js app with Node.js.

## Translating Javascript Code

The `npm run serve` command translates ECMAScript 2016+ code into code compatible with older browsers using _Babel_ prior to serving the app. The translated code is not permanently stored on your computer after the _serve_ command ends. You want a permanent copy of the translated code that you can serve with Node.js.

Use the _vue-cli-service_ command to translate the Vue.js app code and have it include debugging information:

```sh
npx vue-cli-service build --mode development
```

The _vue-cli-service_ uses Babel by default to translate the code. You must run this command every time you make a change to your Vue.js app.

If you wanted to translate the code to a version where debugging information is not important but saving disk space is then run this command:

```sh
npx vue-cli-service build
```

Both translations create a _/www/dist_ folder with static or fixed-content files you need Node.js to serve. You should see an _index.html_ file in the folder. This is the main file the web browser needs to load.

## Serving Static Files with Node.js

Configure Node.js to use [express.static](https://expressjs.com/en/starter/static-files.html) to serve static files in the _/www/dist_ folder. In your _app.js_ file, add the _app.use_ line below the line where _app_ is defined:

```js
const app = express();

// ...

app.use(express.static('www/dist'));
```

Test your changes by opening http://localhost:3000/ in a web browser. Your web browser should automatically load an _index.html_ at that path and succeed. You should see your Vue.js template app welcome you again.

## Vue Components

The page you're viewing is the root view instance. The instance is controlled by a _component_ called called _App.vue_. 

_Components_ are a fundamental building block of Vue applications. They display data on the screen, listen for user input, and take action based on that input.

Components are made up of three sections called _template_, _script_, and _style_. 

## Making Changes to the App

### Updating the App title

Open the _/www/public/index.html_ file and replace the contents of the `<title>` section with 'IEEE UH Makers Portal'.

```html
<title>IEEE UH Makers Portal</title>
```

Open the _/www/src/App.vue_ file.

In the _template_ section, remove the line containing the `HelloWorld` tag. Make the section look like this:

```vue
<template>
  <div id="app">
    <img alt="Vue logo" src="./assets/logo.png">
    <h1>{{ title }}</h1>
  </div>
</template>
```

In the _script_ section, make the following changes:

* Remove the `import HelloWorld` line
* Remove the `HelloWorld` component from the _components_ array
* Add a _data_ function to the default export that returns an object

Make the section look like this:

```vue
<script>
export default {
  name: 'app',
  data: function() {
    return {
      title: 'IEEE UH Makers Portal'
    }
  },
  components: {
  }
}
</script>
```

The double curly braces in the template section are Vue's [text interpolation syntax](https://vuejs.org/v2/guide/syntax.html). The syntax puts the value of the title inside the `h1` tag.

### Managing the App Styles

Use the _style_ section in your _App.vue_ component to set application-wide styles.

Open the /www/src/components/HelloWorld.vue file. Copy the styles over  to the _style_ section in the _App.vue_ file. The _style_ section in the _App.vue_ file should look like this:

```vue
<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

h3 {
  margin: 40px 0 0;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  display: inline-block;
  margin: 0 10px;
}

a {
  color: #42b983;
}
</style>
```

### Testing Your Changes

Open a terminal at _/www_ using WebStorm and run:

```bash
npx vue-cli-service build --mode development
```

Re-run _/app.js_ and open http://localhost:3000/ in your web browser. You should see this:

![Updated App](https://github.com/ieee-uh-makers/nodejs-workshop/blob/master/wiki-assets/vue-newapp2.PNG)

## Final Code Review

The code discussed on this page is given below so you can check your work.

<details>
  <summary>/app.js</summary>
  <p>

```js
const express = require('express');
const app = express();
const port = 3000;
const MemberDao = require('./MemberDao.js');

app.use(express.json());

app.use(express.static('www/dist'));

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

<details>
  <summary>/www/src/App.vue</summary>
  <p>

```vue
<template>
  <div id="app">
    <img alt="Vue logo" src="./assets/logo.png">
    <h1>{{ title }}</h1>
  </div>
</template>

<script>
export default {
  name: 'app',
  data: function() {
    return {
      title: 'IEEE UH Makers Portal'
    }
  },
  components: {
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

h3 {
  margin: 40px 0 0;
}

ul {
  list-style-type: none;
  padding: 0;
}

li {
  display: inline-block;
  margin: 0 10px;
}

a {
  color: #42b983;
}
</style>

```
  </p>
</details>

<details>
  <summary>/www/public/index.html</summary>
  <p>

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,initial-scale=1.0">
    <link rel="icon" href="<%= BASE_URL %>favicon.ico">
    <title>IEEE UH Makers Portal</title>
  </head>
  <body>
    <noscript>
      <strong>We're sorry but www doesn't work properly without JavaScript enabled. Please enable it to continue.</strong>
    </noscript>
    <div id="app"></div>
    <!-- built files will be auto injected -->
  </body>
</html>
```
  </p>
</details>

## Summary

* You created an initial app structure the `vue/cli` command.
* You learned how to translate modern ECMAScript code to code compatible with older browsers
* You learned that Vue components display data.
* You used the double curly braces of interpolation to display the app title.