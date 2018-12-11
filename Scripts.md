"scripts": {
      "prestart": "node buildScripts/startMessage.js",
      "start": "node buildScripts/srcServer.js",
      "security-check": "nsp check",
      "share": "lt --port 3000"
  },

npm run security-check

  "scripts": {
      "prestart": "node buildScripts/startMessage.js",
      "start": "npm-run-all --parallel security-check open:src",
      "open:src": "node buildScripts/srcServer.js",
      "security-check": "nsp check",
      "localtunnel": "lt --port 3000",
      "share": "npm-run-all --parallel open:src localtunnel"
  },
npm start -s 
npm run share