# Welcome to the Javascript-use-of-apply- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

***

The Javascript [_**apply**_](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Function/apply) method is similar to the method [_**call**_](https://github.com/Incrementis/Javascript-call-methods-with-call-/wiki).

The big difference is the ability of apply to take an array of arguments.

This is important for example [_variadic_ functions](https://en.wikipedia.org/wiki/Variadic_function) or also known as [_variable-arity_ functions](https://www.webopedia.com/TERM/A/arity.html).
An example for a variadic function could be one which calculates the sum of a series of numbers:

```javascript

//Variadic Function
function calculateSum(listOfNumbers)
{
    var sum = 0;
  
    for(var i = 0; i < listOfNumbers.length; i++)
    {
        sum+=listOfNumbers[i];
    }
  
    return sum;
}

//Outputs Sum
calculateSum([1,2,3]);

```



STILL IN WORK!!!
