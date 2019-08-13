# Creating a Starter Web App using Vue.js

You created an web API for inserting, selecting, updating, and deleting data from a database. In this tutorial, you will create a starter web app that you'll extend in later tutorials. Your app will eventually use the web API you created.

This tutorial has been adapted from Angular 2's [Tour of Heroes](https://angular.io/tutorial) app.

## Designing the user interface

Design the user interface using a framework called Vue.js and a set of [responsive](https://www.smashingmagazine.com/2011/01/guidelines-for-responsive-web-design/) components from [BootstrapVue](https://bootstrap-vue.js.org/).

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

### Translating Javascript Code

The `npm run serve` command translates ECMAScript2016+ code into code compatible with older browsers using _Babel_ prior to serving the app. The translated code is not permanently stored on your computer after the _serve_ command ends. You want a permanent copy of the translated code that you can serve with Node.js.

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

### Serving Static Files with Node.js

Configure Node.js to use [express.static](https://expressjs.com/en/starter/static-files.html) to serve static files in the _/www/dist_ folder. In your _app.js_ file, add the _app.use_ line below the line where _app_ is defined:

```js
const app = express();

// ...

app.use(express.static('www/dist'));
```

Test your changes by opening http://localhost:3000/ in a web browser. Your web browser should automatically load an _index.html_ at that path and succeed. You should see your Vue.js template app welcome you again.

### Displaying a List

Display all the members in the database when the web browser loads the page at http://localhost:3000/. This is the _home_ page.

In WebStorm, navigate to _/www/components_. Right-click the _/www/components_ node and click _New > Vue Component_. When prompted for a name, call the component _Members_.

You should have a new component like this:

```js
<template>
    
</template>

<script>
    export default {
        name: "Members"
    }
</script>

<style scoped>

</style>
```

### List members with v-for

In the template section of the new component, make the following changes:

* Add a &lt;h2&gt; at the top
* Below it add an HTML unordered list &lt;ul&gt;)
* Insert an &lt;li&gt; within the &lt;ul&gt; that displays properties of a member.
* Add CSS classes for styling (you'll add the CSS styles soon).

Make it look like this:

```js
<template>
    <h2>Our Members</h2>

    <ul>
        <li>
            <span class="badge">{{ member.id }}</span> {{ member.name }}
        </li>
    </ul>
</template>

<script>
    export default {
        name: "Members"
    }
</script>

<style scoped>
    .badge { }
</style>
```

That shows one member. To list them all add a `v-for` to the `<li>` to iterate through the list of members:

```js
<li v-for="member in members">
```

The [v-for](https://vuejs.org/v2/guide/list.html) is a View.js directive for rendering a list of items based on an array.

The syntax is as follows:

* `li` is the host element
* `members` holds the members list from the _script_ section of the component.
* `member` holds the current member object for each iteration through the list.