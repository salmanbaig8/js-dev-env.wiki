Assertion : Declare what u expect

Unit tests should run when we save, Rapid feedback, Facilitates TDD(test driven development)

Diff b/w 
unit test: Test a small unit, often single function, fast, Run upon on save, 
Integration test: Test multiple units, often involves clicking and waiting, slow, oftend run on demand or in QA

Framework:Mocha, Assertion lib:chai, Helper lib:JSDOM, Where to run tests:Node, Where to place tests:alongside, when to run tests: upon save.

// Register babel to transpile before our tests run.
require('babel-register')();

// Disable webpack features that Mocha doesn't understand.
require.extensions['.css'] = function() {};  ->> anything with .css treat it as empty function

Reporter: progress reporter for clean reports
    "test": "mocha --reporter progress buildScripts/testSetup.js \"src/**/*.test.js\""

// test case
describe('index.html', () => {
    it('should say hello', (done) => {
        const index = fs.readFileSync('./src/index.html', "utf-8");  // reading index.html and storing in index const
        jsdom.env(index, function(err, window) {
            const h1 = window.document.getElementsByTagName('h1')[0]; // get the 1st h1 tag from index.html
            expect(h1.innerHTML).to.equal("Hello World!");
done(); // asynchronous calls to stop 
            window.close(); // inner browser to test --window
        });
    });
});    
