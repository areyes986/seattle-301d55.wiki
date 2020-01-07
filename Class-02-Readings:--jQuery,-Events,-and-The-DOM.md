## What is JQuery?  
It is a JS file.  First you need to add the jQuery script to your html. Usually included before the closing `body` tag. Then you add another js file that has jQuery selectors and methods. 

**Finding elems using css selectors:** 
Syntax: `$('elem.class')`

## Why use it?
Makes coding simpler. 
1. Simple Selectors - Uses css style selectors, mostly already familiar with front-end devs. It's fast, more accurate, and uses less code. 
2. Less code - it is simpler to loop through elements, add/remove elements, fade in/out, and event handlers.
3. Browser Compatibility - we do not need to write cross-border fallback code!

 **Looping**

_**Implicit Iteration**_ is when you have the ability to update all elems in the JQ selection.  When the selector returns more than one elem, we can update them all with one method and a loop isn't needed.

**Chaining** to use more than one JQ method, use a dot notation to separate. Place each method in a new line to make it easier to read. If one method doesn't work, they all will not work either and methods that get info from DOM cannot be chained.

**`.ready()`** checks when your page is ready for code.  
Syntax example: `$(document).ready(function() { //script// });` / Short-hand: `$(function(){ //script// });`

**Getting Element Content**
`.html` and `.text()` can retrieve and update content of the elements. 


