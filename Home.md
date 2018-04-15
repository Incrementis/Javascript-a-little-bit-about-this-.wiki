# Welcome to the Javascript-a-little-bit-about-this- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-function-method-constructor-call-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-higher-order-functions-/wiki)
***

Note that this projects code was completely developed with the help of a browser([google chrome](https://www.google.com/chrome/browser/desktop/index.html)) and its [debugging tools](https://developer.chrome.com/devtools)(press F12 in google chrome). That is why, the global object, mentioned in this wiki, will relate to [_**window**_](https://www.w3schools.com/jsref/obj_window.asp).

In Javascript [_**this**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/this) refers to the context in which the keyword is used. For example:

```javascript
console.log(this);//Outputs the global object
```
A context comes with an object and it is important not to confuse the context with [scope](https://www.w3schools.com/js/js_scope.asp). They have both different meanings. In a nutshell, scope is function-based while context is object-based.

&#x1F4D9;One way to create a new context is to define an object. For example:

```javascript
var newContext = 
{
   attribute: function()
   {
       alert(this);      //Outputs [object Object]
       console.log(this);//Outputs more details of the object/context
   }
}

//Call
newContext.attribute();
```
The object _**newContext**_ exists in the context of the global object _**window**_, and offers now itself as a subcontext.
With that, _**newContext**_ should be able to have access in its own context. For example:

```javascript
var newContext = 
{
   attribute: function()
   {
       alert(this);                 //Outputs [object Object]
       alert(this.anotherAttribute);//Outputs "Hello World"
   },
   anotherAttribute: "Hello World"
}

//Call
newContext.attribute();
```
&#x1F4D9;Another way to create a new context is to use the keyword [_**new**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/new). For example:

```javascript
function anyFunction() 
{
    console.log(this);
}

anyFunction();    //Outputs global object as context
new anyFunction();//Outputs anyFunction as context
```
If _**new**_ is not used while calling _**anyFunction**_, its context will be global.

Regarding keyword _**this**_, [strict mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode) could be an option to help the developer to minimize failures by converting mistakes into errors.
For example:
```javascript
function anyFunction() 
{
    "use strict";
    /*
      Outputs "Hello undefined" if strict mode is not used.
      With strict mode: 
      "Uncaught TypeError: Cannot read property 'world' of undefined
      at anyFunction"
   */
    console.log("Hello " + this.world);
}

//Not using keyword "new" is the mistake.
anyFunction();
```

## Content
After loading "**index.html**" in a browser and activating both "_Function_" buttons, the content should be as seen in the picture below.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-a-little-bit-about-this-/blob/master/wiki_images/Figure1.jpg)

The right section shows the result by using google chromes debugging console area. It contains the information which is called by _**console.log**_. It is highly recommended to understand the keyword _**this**_ to narrow the search for issues in future code.

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.
