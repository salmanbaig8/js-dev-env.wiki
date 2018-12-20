why lint?
Enforce Consistency ie. curly brace position, confirm/alert, Trailing commas, Globals, evals.
Avoid mistakes i.e. Extra paranthesis, Overwriting function, Assignment conditional, Missing default case in switch, debugger/console.log.

{
  "root": true,  -> tells its the project root, not to search for other eslint files
  "extends": [
    "eslint:recommended",
    "plugin:import/errors",
    "plugin:import/warnings"
  ],
  "parserOptions": {
    "ecmaVersion": 7,
    "sourceType": "module"
  },
  "env": {
    "browser": true,
    "node": true,
    "mocha": true
  },
  "rules": {
#overriding eslint
  }
}

0: off , 1:warning, 2:error

in package.json file
 "lint": "esw webpack.config.* src buildscripts", -> eslint watch src and builscripts package

// eslint-disable-line no-console ignore warning
