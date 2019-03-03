https://app.pluralsight.com/library/courses/js4cs/table-of-contents

# JavaScript Basics
- C# dynamic keyword
- Closures - C# lambda closures, 
- arrays (really more of a collection, than just an array in JavaScript) - push(), pop(), shift(), unshift(), indexOf(), lastIndexOf(), slice(), splice(), concat()
- JavaScript function is like Func<> in C#, build up objects with function properties to create 'classes'

# JavaScript Functions
- parameter lists are a 'suggestion' in JavaScript - any parameters not passed are set to undefined, there is no function overloading. You can also pass more parameters to a function than is specified in the function definition
- *arguments* object is available in a function as an array
- all functions return a value.  if a function returns no value explicitly, it returns *defined*
- a function is an Object that has properties and member functions - e.g. *length* property or call *toString()*
- define anonymous function (no function name is specified)
- *this* keyword: applies to the owner of the function.  *bind()* lets you change the owner
- closures - work in the same way as in C#
- scope - different than C# (in C# scope is defined by brackets, in JavaScript brackets **do not** define a scope - the only thing that defines a scope in JavaScript is a *function*
- namespaces (*the global pollution problem*) - define anonymous self-executing functions to define scope and protect the global namespace:
```
(function() {
  var count = 0;
  var max = 10;

  function printSomething(){
    alert("print something");
  }
})();
```
(the anonymous function is wrapped in brackets and then executed immediately with a further set of brackets)

Also define namespaces as follows:
```
var WilderMinds = WilderMinds || {};
WilderMinds.Models = WilderMinds.Models || {};
```

Using these two concepts together:

```
(function(ns) {
  var currentDate = new Date();

  ns.currentTime = function(){
    return currentDate;
  };
})(window.WilderMinds = window.WilderMinds || { });

//function has been added to the WilderMinds namespace which is defined in the global scope
```

- Summary: functions are central to JavaScript; big differences between C# and JavaScript functions; closures, scoping, 'this' and namespaces can tame JavaScript

# Object-oriented JavaScript

