# Polymer

> The first framework that uses the web components API. It comes with a shim to help your application work with browsers that do not yet support it

## Building Components

General layout of a web component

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
        <div></div>
        <imported-component></imported-component>
    </template>
    <script></script>
</dom-module>
```

## Data Binding

`[[One-way data binding]]`

`{{Two-way data binding}}`