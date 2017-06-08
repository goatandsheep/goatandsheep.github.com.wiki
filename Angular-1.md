This is also known as **AngularJS**

## Closures

- when you assign a variable to another, you're generally just making a copy of the value, but when you assign a variable to the same object, it copies the reference to the value, not just the value.

## Modules

- Can only be compiled after the library has been loaded, so 

## Controllers

- All controllers included must be included in the div necessary

```html
<div ng-app="myApp" ng-controller="myCtrl">Fun</div>
```

OR

```html
<div ng-app="myApp">
    <div ng-controller="myCtrl">
        Fun
    </div>
</div>
```

- Child controllers receive a snapshot of the parent scope, unless they use `{{$parent.value}}` instead of just `{value}`

## Filters

> modify data

### Types

> Built with internationalization in mind and are coherent with locale

- **Uppercase**: Converts text to uppercase
- **Lower**: Converts text to lowercase
- **Currency**: Formats text as a currency
- **Filter**: 
- **OrderBy**: 

## Services

### Built-in

- `$location`: think `window.location`
  - `.absUrl()`
- `$http`:
  - `.get(<url>)`: promise
    - `.then(function(response){response.data})`

## Custom

```javascript
// create service
app.service('<name>', function() {
  this.<func1> = function(<inputs>) {
    return stuff
  }
})
// use service
app.controller('<name>', function($scope, <name>) {
    $scope.<newName?> = <name>.<func1>(<inputs>);
});
```



## Promises

- `promise.resolve(<Promise or value or function>)`

**Locality**: 

- `let`: private
- `var`: public