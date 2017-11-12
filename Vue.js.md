## Overview

> Fairly similar in concepts to Polymer, so will probably refer to explanations of concepts in Polymer section

## Templating

There are two ways of accessing data:

* Mustache syntax: `{{variable}}` - used when binding data inside template property or real HTML
* `${variable}` - used when binding data anywhere else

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

> See observers in Polymer

### Special Hooks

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