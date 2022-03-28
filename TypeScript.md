# What is TypeScript?
TypeScript is a language that is a superset of JavaScript. JavaScript syntax is therefore legal TypeScript.

To run TypeScript in a browser, it needs to be transpiled into JavaScript with the TypeScript compiler (tsc). In this case, tsc creates a new .js file based on the .ts code, which you can use any way you could use a JavaScript file

https://www.typescriptlang.org/docs/
https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
https://www.typescriptlang.org/docs/handbook/2/classes.html
https://www.typescriptlang.org/docs/handbook/2/functions.html
https://www.typescriptlang.org/docs/handbook/2/modules.html



## Transpiler
Transpilers, or source-to-source compilers, are tools that read source code written in one programming language and produce the equivalent code in another language. Languages you write that transpile to JavaScript are often called compile-to-JS languages, and are said to target JavaScript.

![https://github.com/Santoshmali/Concepts/blob/main/typescript.png](https://github.com/Santoshmali/Concepts/blob/main/typescript.png)

## Babel
Babel is the dominant JavaScript transpiler with hundreds of plugins to transform or polyfill your JavaScript code in whatever ways you want before running in a host environment.

Babel is a JavaScript compiler.

Babel is a toolchain that is mainly used to convert ECMAScript 2015+ code into a backwards compatible version of JavaScript in current and older browsers or environments. 

https://babeljs.io/docs/en/

## A Static Type Checker
Detecting errors in code without running it is referred to as static checking. Determining what’s an error and what’s not based on the kinds of values being operated on is known as static type checking.

## Union Types
A union type is a type formed from two or more other types, representing values that may be any one of those types.

function printId(id: number | string) {

  console.log("Your ID is: " + id);

}

https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types


## null Vs undefined

Both are primitive values in JavaScript,
Example:

let x;          //undefined

let y = null;   //null

So when variable is not yet initialized its "**undefined**" and if its initialized with null value then its "null".


## Tutorials

https://www.typescriptlang.org/docs/handbook/asp-net-core.html



## tsconfig.json

The presence of a tsconfig.json file in a directory **indicates** that the directory is the **root of a TypeScript project** . The tsconfig.json file specifies the root files and the **compiler options required to compile the project**.

https://www.typescriptlang.org/docs/handbook/tsconfig-json.html



