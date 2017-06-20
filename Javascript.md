## Overloading

```
function load()
{
  var var0 = arguments[0];
  var var1 = arguments[1];
}

load(1,2);
```

## Files

* `map`: help with debugging

## Promises

- `promise.resolve(<Promise or value or function>)`

## Closures

- when you assign a variable to another, you're generally just making a copy of the value, but when you assign a variable to the same object, it copies the reference to the value, not just the value.

**Locality**: 

- `let`: private
- `var`: public

## Arrow Functions

```javascript
(inputVars) => valueReturned // generic
var answer = (a,b) => a * b // example returns a * b
```