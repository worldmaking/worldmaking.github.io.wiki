# Writing Node.js modules in C/C++ ("native modules")

Overview:
- make project folder as a git repo
- as a Node.js module, it is defined for `npm` in a `package.json` file
- write C++ code against the Node.js API
- build it with `node-gyp` via definitions in a `binding.gyp` file
- test it / wrap it with a `index.js` file

## N-API, AKA Node.js C API, "napi" or "node_api.h"

[The API reference docs are here](https://nodejs.org/api/n-api.html#n_api_napi_get_global) -- but they are really a reference, and not a good place to learn from initially.

[There is an official repository of examples here](https://github.com/nodejs/abi-stable-node-addon-examples/)

[Here's a quick tutorial on the `napi` API](https://hackernoon.com/n-api-and-getting-started-with-writing-c-addons-for-node-js-cf061b3eae75)

## Why use N-API?

There are several different APIs for developing native (i.e. C/C++) Node.js modules. Until recently, the recommended API was called [`nan`](https://github.com/nodejs/nan), however this C++ API does not guarantee stability. But nowadays it is recommended instead to use the [`napi`](https://nodejs.org/api/n-api.html) API, which does guarantee ABI stability. There is also a C++ wrapper of this API, with the confusingly-similar name of [`node-addon-api`](https://github.com/nodejs/node-addon-api). 

### Starting a new module project:

Assuming a module called "addon":

```bash
mkdir addon
cd addon
git init
npm init
npm install --save bindings
npm install --save-dev node-gyp
```

Edit the `package.json` to include `"gypfile": true`

Create a `binding.gyp` file (the code below assumes module name is "addon"):

```javascript
{
    "targets": [{
        "target_name": "addon",
        "sources": [ "addon.cpp" ],
        "defines": [],
        "cflags": ["-std=c++11", "-Wall", "-pedantic"],
        "include_dirs": [],
        "libraries": [],
        "dependencies": [],
        "conditions": [
            ['OS=="win"', {}],
            ['OS=="mac"', {}],
            ['OS=="linux"', {}],
        ],
    }]
}
```

## Binding.gyp 

https://gyp.gsrc.io/docs/InputFormatReference.md