> React and React-Native for beginners

* [introduction to React.js and Redux.js](https://chriscates.ca/learn): (coming soon)
* Hint: make sure you have both server-side AND client-side rendering. Server-side rendering is crucial for when search engine crawlers examine your site

## Windows Setup

[Partly stolen from this](https://facebook.github.io/react-native/docs/android-setup.html#content)

1. Find your Windows version (32/64-bit)
2. Download [node.js](https://nodejs.org/en/download/) for your respective version.
3. Open command prompt ([more on cmd here](/r/hackitmac/wiki/cmd)) and acquaintance yourself with `node.js`. It will be the thing running your server. You can install packages, i.e. components that other people have coded, by typing the command `npm install -g <package_name>` and pressing `ENTER`.
4. Install git
5. Install [SourceTree](https://www.sourcetreeapp.com/) (or another git client). During the setup process, choose "Run Git from Windows Command Prompt"
6. [Look more into git](https://www.reddit.com/r/hackitmac/wiki/git) if you don't know about it

### Android

6. Install the latest version of [Java Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
7. Download [Android SDK (you'll probably want Android Studio)](https://developer.android.com/sdk/installing/index.html)
8. [Follow the rest of the tutorial on the page as is](https://facebook.github.io/react-native/docs/android-setup.html#define-the-android-home-environment-variable). It is recommended that if you have an Android device, you develop through that directly instead of with an emulator.
9. [Download react-native-cli]


### Web

4. In cmd, change directory to your project folder ([howto](http://ss64.com/nt/cd.html)).
5. Download the following packages:
    1.  [gulp](https://github.com/gulpjs/gulp) `npm install --global gulp`: 
    2.  [browserify](http://browserify.org/) `npm install -g browserify`: helps you use npm packages on your pages.
5. Download

## React-Redux

# 

- objects:
    - state: 1 single state tree
        - describes many objects
        - each has own index
- action:
    - `index`: which object is changed
    - `type`: "STRING_DESCRIPTION"
- `props`: react properties
- v0.14 —> v15
- `.jsx`
    - javascript file
    - injects `html` onto pages
    - needs to be **transpiled** to `.js`
- webpack: configuration of your project
  - bundles all front/back-end packages into `bundle.js`
  - specify location of `bundle.js`
  - inherits `package.json`
  - pretty standard: just follow the basic config of existing sample webpack file


- Packages:
    - react.js:
        - [udemy intro](https://www.udemy.com/react-basic-in-just-1-hour/learn/v4/t/lecture/5042064)
    - redux.js:
        - [text introduction](https://www.sitepoint.com/how-to-build-a-todo-app-using-react-redux-and-immutable-js/)
        - [video series](https://egghead.io/lessons/javascript-redux-react-counter-example#/tab-discuss)
        - located in `package.json`
        - `devDependencies` vs `dependencies`
        - to call something from another javascript file, you need to use `require(<file_name)` or `require(<package_name>)`
    - immutable.js
    - react-router
    - babel: javascript compiler for javascript version es6 = es2015
- questions:
    - How to identify different urls?
- render must render **one** element; put multiple elements inside a single `div` if necessary
- initialize function is called `render`
- Inserting components: `<component_name attribute1="value1" />`
    - inheritance: just like attribute
        - `inherited_function={this.props.function_being_inherited}`
    - Numerical values: `attribute={value}`
- **pure functions**:
    - return value is dependent only on value of inputs
    - don't rely on network / database calls
    - two equivalent calls will always have the same predictable response
    - Doesn't override the variable that is passed through it; sends new value
    - *redux functions must be pure*
- **reducer function**:
    - Inputs: previous state, action
    - Output: next state
    - *pure*
    - different reducer for each component
- **dispatcher**: sends action to reducer
    - maps action to a state change
- CDNs are great, but make sure you setup a webpack  config file to make sure you have all the package requirements
- Redux functions: binds redux
    - `createStore`: creates `store` object
        - es6: `const { createStore } = Redux;`
    - `store.getState()`: returns current state object
    - `store.dispatch( { type: 'ACTION_TYPE' } )`: dispatches actions
    - `store.subscribe()`: tells things to change when the state has changed, such as the UI
        - e.g. `store.subscribe(() => { document.body.innerText = store.getState()}; });`
        - `store.subscribe(a_function)`
        - calling it a second time unsubscribes
    - specifies which reducer to use
- **Reducer**: specifies what the affect is on the state when an action is called

## Convert HTML to React

1. Copy the body of your `page.html`

2. Make a folder for components and stick it in a file called `page.jsx` between this:

   var Demo = React.createClass({

   ```
   render: function () {
   	return (
   ```

and that:

```
		);
	}
});
```

3) Change `class` to `className`, `f` to `htmlf`

4) Add a `/` at the end of all tags that don't have closing tags because it renders XML. This makes the tag something called a **Self-closing tag**. Some examples include:

- input