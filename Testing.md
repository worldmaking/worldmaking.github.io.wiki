For test-driven development, we are using the node module [jest](https://www.npmjs.com/package/jest) or see doc at [https://jestjs.io/](https://jestjs.io/)

An [example](https://github.com/worldmaking/gotlib/blob/master/__tests__/deltas.test.js) of its usage in the gotlib library (used in mischmasch). 

Note that when developing your tests, its useful to have the --watch parameter set in the cli arg, as this causes jest to run a test on the specified file each time you save it, (similar to what [nodemon](https://www.npmjs.com/package/nodemon) does) i.e. 
```shell
jest --watch __tests__/deltas.test.js
```
