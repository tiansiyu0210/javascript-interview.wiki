Welcome to the JavaScript-interview wiki!

1 [question github repo 1](https://github.com/lydiahallie/javascript-questions/blob/master/README.md)

2 [questions 2](https://medium.com/@nupoor_neha/javascript-front-end-interview-questions-1cbc5e32792b)

3 [Top 85 JavaScript Interview Questions & Answers](https://www.guru99.com/javascript-interview-questions-answers.html)



* [setInterval()](https://www.w3schools.com/jsref/met_win_setinterval.asp)

* [spread operator](https://www.geeksforgeeks.org/javascript-spread-operator/)

* [reduce()](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)

* [this](https://medium.com/tech-tajawal/javascript-this-4-rules-7354abdb274c)

* [prototypal inheritance](https://medium.com/@kevincennis/prototypal-inheritance-781bccc97edb)

* [What are the pros and cons of extending built-in JavaScript objects?](https://lucybain.com/blog/2014/js-extending-built-in-objects/)

* [null, undefined or undeclared](https://medium.com/@rlynjb/js-interview-question-what-s-the-difference-between-a-variable-that-is-null-undefined-or-bf7233cef1c2)

* [closure](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-closure-b2f0d2152b36)

* [Map vs. ForEach](https://codeburst.io/javascript-map-vs-foreach-f38111822c0f)

* [Call vs apply](http://hangar.runway7.net/javascript/difference-call-apply)

* [Bind](https://www.smashingmagazine.com/2014/01/understanding-javascript-function-prototype-bind/)

  [Bind 2](https://juejin.im/post/5afbee096fb9a07ac363a750)

* [attribute vs. property](https://lucybain.com/blog/2014/attribute-vs-property/)

* [same-origin policy](https://lucybain.com/blog/2014/same-origin-policy/)

* [ == vs ===](https://stackoverflow.com/questions/359494/which-equals-operator-vs-should-be-used-in-javascript-comparisons/38856418#38856418)

* [Ternary Operators](https://dev.to/iandavid/ternary-operators-in-javascript-4inl)

* [Mutable and Immutable](https://howtocreateapps.com/mutable-and-immutable-types-in-javascript-with-examples/)

* [Four Ways to Immutability in JavaScript](https://dev.to/glebec/four-ways-to-immutability-in-javascript-3b3l)

* [Promises and Why Async/Await Wins the Battle](https://medium.com/better-programming/javascript-promises-and-why-async-await-wins-the-battle-4fc9d15d509f)

* [IIFE](https://juejin.im/post/5c2f4c8a518825255d2957d1)

* [What is the difference between window, screen, and document in Javascript?](https://stackoverflow.com/questions/9895202/what-is-the-difference-between-window-screen-and-document-in-javascript)

* [Windows](https://developer.mozilla.org/zh-CN/docs/Web/API/Window)

* [Screen](https://developer.mozilla.org/en-US/docs/Web/API/Screen)

* [What is the difference between sessionstorage, localstorage and Cookies?](https://www.quora.com/What-is-the-difference-between-sessionstorage-localstorage-and-Cookies)



## Coding 

`0.1 + 0.2 == 0.3 // false`

`(0.1 + 0.2).toFixed(12) == 0.3 //true`

 How would you make this work?

```
var add = function(x) {
    return function(y) { return x + y; };
}
```


```
var name = [ "john" ];
name.unshift( "charlie" );
name.unshift( "joseph", "Jane" );
console.log(name);
//[" joseph "," Jane ", " charlie ", " john "]
```




