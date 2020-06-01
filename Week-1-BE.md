# Research node.js

**What is node.js?**  
Normally javascript runs in the browser. With node.js, you can run javascript on your computer. You can build a web server with express.  
In node.js you do not write code for your application, but you write javascript code to serve your application. 

Until 2009 javascript was only working in browsers, with a javascript engine. Ryan Dahl came up with the idea of node. He took chromes V8 javascript engine and embedded it to a javascript version on computer instead of in the browser. 

>Node is not a programming language!!!

Node works just like a restaurants waiter. A waiter serves table 1, then goes to the kitchen. While the kitchen is preparing the meal of table 1, the waiter can serve table 2. So, 1 single javascript thread can serve multiple requests. 

console (and other js standard objects) = global (available everywhere)
All those global objects are filed in the window. But with node, you do not use the word window, but you use the word global. 
Var and functions are not added to the global objects. This means: var and functions are not available outside the file in which they are written. 

Every file inside a node application is considered a module. Every node application has a main module. 

How to make var or functions global:
`module.exports.[var or function name] = [var or function name]`

Then in the file you want to use your now global var or function:
`require('./[filename])`

Programming with Mosh. (2018). Node.js Tutorial for Beginners: Learn Node in 1 Hour | Mosh [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=TlB_eWDSMt4