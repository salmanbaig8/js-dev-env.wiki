Babel: Transpiles the latest version of javascript to ES5, Leverage full Js ecosystem, No type defs annotations required, Es6 imports are statically analyzable.
TypeScript: Superscript of Javascript, enhanced autocompletion, safer refactoring, clearer intent, supports Es5 and Es6
Elm:compiles down to Js, clean syntax, immutable data structures, friendly errors, all errors are compile time errors, interops with js.

Alternate when used with babel:
var chalk = require('chalk'); or import chalk from 'chalk';

const port = 3000;

 "prestart": "babel-node buildScripts/startMessage.js",
    "start": "npm-run-all --parallel security-check open:src",
    "open:src": "babel-node buildScripts/srcServer.js",
