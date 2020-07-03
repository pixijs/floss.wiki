The package **[ts-node](https://npmjs.com/ts-node)** can be used to run test that are authored with TypeScript. 

The follow code is added first before loading any of your TypeScript tests, generally the start of `test/index.js`.

```js
// support requiring TypeScript files
require('ts-node').register({
    project: __dirname + '/tsconfig.json', // or path to your tsconfig
    transpileOnly: true, // speeds up imports
});

// require() tests here!
```

Then simply invoke floss normally:

```bash
floss -p test/index.js
```