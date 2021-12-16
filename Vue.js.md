## Overview

> Fairly similar in concepts to Polymer, so will probably refer to explanations of concepts in Polymer section

## Templating

There are two ways of accessing data:

* Mustache syntax: `{{variable}}` - used when binding data inside template property or real HTML
* `${variable}` - used when binding data anywhere else

### Slots

#### Component creation

```html
<template>
<slot name="hi">optional default view</slot>
</template>
```

#### Component usage

```html
<component>
<template #hi v-slot:hi>
stuff that goes into the slot for the component being used
</template>
</component>
```

#### Scoped slots

Passing data from the parent (slot user) to the component. Bind to data in component

```html
<span>
  <slot v-bind:user="user">
    {{ user.lastName }}
  </slot>
</span>
```

## Components

```javascript
let numberCounter = Vue.component('numberCounter', {
    template: `
    <div>
        <div>Count: {{this.count}}</div>
        <button class="vue-btn" @click="increment">Increment by {{addNum}}</button>
    </div>
    `,
    data() {
        return {
            count: 0
        }
    },
    methods: {
        increment() {
            this.count += this.addNum
        }
    },
    props: {
        addNum: {
            type: Number,
            default: 1
        }
    }
})
```

```html
<div id="app">
<number-counter v-bind:add-num="5"></number-counter>
</div>
```

You can also use [lit-html](https://github.com/PolymerLabs/lit-html) when you're coding to get syntax highlighting within the template by tagging with the word `html` before the backtick:

```javascript
{
template: html`
    <div>
        <div>Count: {{this.count}}</div>
        <button class="vue-btn" @click="increment">Increment by {{addNum}}</button>
    </div>
    `
}

```
However, make sure you remove the tag before you run the code.

## Hooks

`created` will be ran on load, e.g.

```javascript
let app = new Vue({
    el: '#app',
    data: {
    },
    created() {
        alert(`The time is ${Date.now().toLocaleString()}`)
    }
})
```

`mounted` will be run after it renders

`modified` is like an observer that observes all properties in a component, i.e. it runs if any properties are changed

## HTML Properties

### Bound Properties

> I don't know the proper name of these, but when you bind to an attribute, regardless of whether or not it's a custom element or regular element, you need to treat it differently and don't feel like you need to use moustache notation for that

* DO: `<div href="https://google.com"></div>`
* DON'T: `<div href="{{link}}"></div>`
* DO: `<div :href="link"></div>`

### Special Attributes

> Vue comes with some special HTML properties that act as DOM modifiers. One thing to remember about these modifiers is that they don't require mustache syntax-they can be accessed directly as javascript values.

#### V-Bind

> value of a `props` property

* Full: `v-bind:<propName>="<value>"`
* Short-hand: `:<propName>="<value>"`

#### V-For

> loop through array

* `<div v-for="<indexName> in <array>" :key="<indexName.id>"></div>`
* `<div v-for="(<indexName>, index) in <array>" :key="index"></div>`

[Modifying array in v-for](https://vuejs.org/v2/guide/list.html#Replacing-an-Array)

#### Others

`v-if="<Boolean>"`: run after the `v-for`, displays if `true`

`v-model="<data>"`: value of a `data` property

[Lazy loading](https://alexjoverm.github.io/2017/07/16/Lazy-load-in-Vue-using-Webpack-s-code-splitting/)

Passing unlisted props to children:

```html
<input v-bind="$attrs" >
```

## Props vs Data

* `props` are bound from the parent and read-only within the child
* `data` is defined within component and modifiable within the component

## Routing

### Setting up routes

In `main.js`:

```javascript
const routes = [
  { path: '/data/:type' }
]
```

To be predictable, redirect all `/data/:type/` to `/data/:type`

### Accessing Routes Data

```javascript

data() {
  return {
    type: this.$route.params.type
  }
}
```

## Filters

`<vue-comp :prop="'index' | jsonObj" />`

sets the value of the prop to the value of `jsonObj` at `index`.

## Vuex

> A central store of global information for your application

## Prettier

```json
{
  "overrides": [
    {
      "files": "*.html",
      "options": {
        "parser": "vue"
      }
    }
  ]
}

```

## Hints

* For watchers, if you run special functions on changes, you don't want to run it when the initial value is set, so it's a good thing to sometimes only run the functions when an old value exists. If you have components that potentially modify data, put them underneath any components in the template that use it otherwise it won't be wired with the initial value