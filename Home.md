# Welcome to the Javascript-use-of-apply- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-call-methods-with-call-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-variadic-functions-and-arguments-/wiki)
***
:closed_book:
The Javascript [_**apply**_](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Function/apply) method is similar to the method [_**call**_](https://github.com/Incrementis/Javascript-call-methods-with-call-/wiki).
The big difference is the ability of _**apply**_ to take an array of different numbers of arguments:

```javascript
function manyArguments(a,b,c,d)
{
    return a + b + c + d;
}

//Outputs 10
manyArguments.apply(this,[1,2,3,4]); 
```

This could be important for the use of [_variadic_ functions](https://en.wikipedia.org/wiki/Variadic_function) or also known as [_variable-arity_ functions](https://www.webopedia.com/TERM/A/arity.html).
An example for a variadic function could be one which calculates the sum of a series of numbers:

```javascript

//Variadic Function
function calculateSum(listOfNumbers)
{
    var sum = 0;
  
    for(var i = 0; i < listOfNumbers.length; i++)
    {
        sum += listOfNumbers[i];
    }
  
    return sum;
}

//Outputs 6
calculateSum([1,2,3]);
```


With the use of _**arguments**_ and _**apply**_, the function _**calculateSum**_ could be written and called like follows:


```javascript

//Variadic Function - no parameter(s)
function calculateSum()
{
    var sum = 0;
  
    //"arguments" is an implicit local variable 
    //which handles the arguments of its function
    for(var i = 0; i < arguments.length; i++)
    {
        sum += arguments[i];
    }
  
    return sum;
}

//Outputs 6
calculateSum.apply(null, [1,2,3]);

```
:closed_book:
The [_**null**_](https://developer.mozilla.org/en-US/docs/Glossary/Null) receiver in _**calculateSum.apply**_ could also be replaced by an object, keyword [_**this**_](https://github.com/Incrementis/Javascript-a-little-bit-about-this-/wiki)(see first code listing) or by [primitive values](https://github.com/Incrementis/Javascript-object-and-primitive-strings-/wiki).

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-use-of-apply-/blob/master/wiki_images/Figure1.jpg)

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files(folders "**wiki_images**" and "**PaintNET**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.

The "**PaintNet**" folder contains a .pdn file which can be opened and altered with [PaintNET](https://paint-net.en.softonic.com/) for simple picture editing.