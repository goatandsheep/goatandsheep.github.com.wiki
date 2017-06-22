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

### Memory Location

When you assign a variable to another, you're generally just making a copy of the value, but when you assign a variable to the same object, it copies the reference to the value, not just the value.

That means you cannot do:

```javascript
const solid.rock = "foo"
solid.rock = "bar" 
```

but you **can** do:

```javascript
const solid = {
rock = "foo"
}
solid.rock = "bar"
```

It is better to check if the value of an attribute is `undefined` rather than `hasOwnProperty` because the object may use the property for something if it is not a dynamic object.

### Locality

- `let`: private
- `var`: public

## Arrow Functions

```javascript
(inputVars) => valueReturned // generic
var answer = (a,b) => a * b // example returns a * b
```

## for-loop

Use `let` in your for-loops because `var` makes the variable accessible outside the loop.

```javascript
for (let i = 0; i < nums.length; i++)
{
console.log(i)
}
```
