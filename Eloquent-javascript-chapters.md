## Chapter 11

**Processor** = part of the computer that carries all the steps, that makes up our programs.

**Synchronous programming** = things happen one at a time.

**Asynchronous programming** = multiple things happen at the samen time.

#### Patterns to deal with asynchronous events:

**Callbacks:**
You make one function with parameters (x,y). You can callback those functions with; for example: 

```const mom = functionName; mom(5,10)```

You can basically make a function, which you reference in another function.

**Promises:**
3 states:
1. pending (default state)
2. fulfilled (when your promise is ready)
3. rejected (when something goes wrong)

A promise has 1 argument with 2 arguments (callbacks)

**Async-await**

If you work with this you can 'try, catch'. 

try: consts
catch: errors

## Chapter 13

HTTP = HyperText Transfer Protocol

HTTP treats the network as a stream like device into which you can put bits and have them arrive at the correct destination in the correct order. 

The listening computer = server
The connecting computer = client

## Chapter 14

We call a data structure a tree when it has a branching structure, has no cycles, and has a single, well defined root.

Node type can say 2 things:
1. Is it a HTML element? (node type 1)
2. Is it a text node (node type 3)
Node types gives a value. 

Recursion = function that calls itself. 

## Chapter 15

Polling = any time between a key being pressed and a program noticing that event, will cause the software to feel unresponsive: most programmers prefer to avoid it. 

An event is registered with an object such as:
* window (handler for the whole window)
* button (handler for a button only)

You can use multiple click events, but only one onclick event in your node.

If you have more than one event, the most specific event gets to go first. Propagate means that it'll work outwards from the most specific event. 

Mouse clicks and motion.

## Chapter 18

fetch = interface through which browser javascript can make HTTP requests. 

Calling fetch returns:
* status code
* headers

input types:
* text
* password
* checkbox
* radio
* file
* etc..

Select files contain options. 

`LocalStorage` object can be used to store data in a way that survives page reloads. 