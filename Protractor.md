> An end-to-end tester that uses Chrome

## Tips

* Make sure your version of chrome on the browser is the same as that of protractor:
    * `./node_modules/.bin/webdriver-manager update`

## Installation

`npm install -g protractor`

## Running

setup a `conf.js file`

### With Selenium

1. Make sure you have `seleniumAddress: 'http://localhost:4444/wd/hub',` in your `conf.js`.
2. Run `webdriver-manager start`
3. Run `protractor conf.js`

### Without Selenium

Remove `seleniumAddress: 'http://localhost:4444/wd/hub',` from your `conf.js`. You now use a remote Selenium server.