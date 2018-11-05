## Browser Events

Focus:

* focus
* blur
* focusin
* focusout

## Browser Storage

* LocalStorage: simple key-value storage, default on all browsers
* IndexedDB: NoSQL local DB available everywhere except Safari, Opera
* WebSQL: Safari's only advanced DB

[PouchDB](https://pouchdb.com): abstraction layer across IndexedDB and WebSQL that works on more browsers than one or the other. Also works on Cordova and Node.js. Syntax similar to CouchDB.

## Caps lock detection:

```javascript
document.addEventListener('keydown', (event) => {
    let caps = event.getModifierState && event.getModifierState('CapsLock');
    console.log(caps);
});
```

## CORS

* `Access-Control-Allow-Headers`: wildcard is not acceptable input