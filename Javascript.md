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

Take caution when checking `hasOwnProperty` vs `attribute === undefined` because the object may define the property and leave it empty if it is not a dynamic object.

`if ("undefined" === typeof variable) {`

### Locality

- forgetting to declare variables: global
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

## Arithmetic

Be careful with string arithmetic.

```javascript
'4' - '2' // subtraction works great
> 2
'2' - '4' // even negatives
> -2
'4' + '4' // addition is actually concatenation
> "44"
'4' - '2' + '2'
> "22"
'4' - '2' + parseInt('2') // use parseInt as often as possible. Preferably all the time.
> 4
```