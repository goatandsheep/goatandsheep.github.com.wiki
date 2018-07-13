> The first framework that uses the web components API. It comes with a shim to help your application work with browsers that do not yet support it

## Environment

1. `npm install -g polymer-cli`

## Setup

1. `polymer init`
2. `polymer serve`

## Building Components

### General layout of a web component

```html
<link rel="import" href="path/to/imported-component.html">

<dom-module id="custom-element">
    <template>
        <style>
            :host {
                /* styling of custom-element, same as div#custom-element */
                display: inline-block;
            }
        </style>
        <slot>The stuff between the opening and closing tags of the custom element goes here.</slot>
        <div></div>
        <imported-component></imported-component>
    </template>
    <script>
    class IconToggle extends Polymer.Element {
      static get is() {
        return "custom-element";
      }
      static get properties() {
        // notify: identify changes as events
        // reflectToAttribute: make two-way binding work
        return {
          sampleProperty: {
            type: String,
            notify: true,
            reflectToAttribute: true,
            value: "default value"
          },
        }
      }
      constructor() {
        super();
      }
    }
    customElements.define(IconToggle.is, IconToggle);
  </script>
</dom-module>
```

### General usage of web components

```html
<custom-element sample-property="chunky wunky"></custom-element>
```

### Observers

Can be used as a setter

```javascript

class XCustom extends Polymer.Element {

  static get is() {return 'x-custom'; }

  static get properties() {
    return {
      active: {
        type: Boolean,
        // Observer method identified by name
        observer: '_activeChanged'
      }
      _active: {
        type: Boolean
      }
    }
  }

  // Observer method defined as a class method
  _activeChanged(newValue, oldValue) {
    this.set('_active', newValue);
  }
}

```

### Computed properties

> a special type of property that lets you save a function as a property, while still having an attached observer

Generic use:

```javascript

properties.computedProperty = {
    type: Type,
    computed: "computedFunction(inputs)"
};
computedFunction(inputs) {
    return computedProperty;
}

```

Can be used as a getter:

```javascript

class XCustom extends Polymer.Element {

  static get is() {return 'x-custom'; }

  static get properties() {
    return {
      active: {
        type: Boolean,
        computed: '_getter(_active)'
      }
      _active: {
        type: Boolean
      }
    }
  }

  // Observer method defined as a class method
  _getter(property) {
    return property;
  }
}

```

* Can be used to clean data from input fields before submitting to the server.
* Takes no memory

## Data Binding

> Read more on the [documentation page](https://www.polymer-project.org/2.0/docs/devguide/data-binding)

`[[ One-way data binding ]]` (1DB): takes first value it is assigned to, permanently

`{{ Two-way data binding }}` (2DB): changes value when model changes

Note: this only changes when the pointer changes, i.e. if you are pointing to an object or array and change values within it, you'll need to either manually fire the observer or have observers on the sub-properties if you want it to go off. Otherwise, nothing will happen upon changes within an object or array.

Properties go down, events go up.

**Bubbling**: event up one layer

To send changes to a property up, you need to set `notify: true`

You can also send an event up on-event, e.g. `{{property::event}}`

### Characteristics

* Attributes:
    * 1DB: `<a href$="[[hostProperty]]">`
    * 2DB: `<a href$="{{hostProperty}}">`
* Properties:
    * 1DB: `<my-element my-property="[[hostProperty]]">`
    * 2DB: `<my-element my-property="{{hostProperty}}">`
* Javascript - `camelCase`
    * HTML - `hyphen-delimited`
    * Note: it is case-sensitive and will interpret `cameLcase` as `came-Lcase`

## Cloning

When you need to know about sub-property changes and you cannot put observers on them, you need cloning. For example, when you're working with multiple instances of an app-storage element that controls the same key in localstorage, you cannot bubble the sub-property changes up from localstorage. What you need is **cloning**.

```javascript

var temp = this.data
temp.property = newVal
this.set('data', temp)

```

It works because it replaces the entire object, which notifies the other components. However, it's fairly expensive, so use sparingly.

## Iron-input

`allowedPattern`: accepted set of *characters*; use the HTML5 `pattern` attribute instead for regex

## Styling

Inserting styles into the shadow DOM:

[documentation](https://www.polymer-project.org/2.0/docs/devguide/style-shadow-dom)

## Events

Handling events is simple:
```html
<custom-element on-event-name="callback"></custom-element>
<script>
callback() {
  // handle event
  console.log(event)
}
</script>
```

Property events: if `propertyName` changed, it bubbles an event named `property-name-changed`

## Polymer 3

Importing components:

```typescript
import { Component } from '@angular/core';
import '@polymer/paper-checkbox/paper-checkbox';
import '@polymer/paper-input/paper-input';
@Component({
   selector: 'app-root',
   template: `
      <paper-input label="Hello from Polymer" ironControl [(ngModel)]="value"></paper-input>
      <paper-checkbox [checked]="checked" (checked-changed)="checked = $event.detail.value"></paper-checkbox>`
})
export class AppComponent {
   value: string;
   checked: boolean;
}
```