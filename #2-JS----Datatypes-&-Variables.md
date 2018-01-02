## Variables

Variables are very useful for storing values and eventually utilizing them within the program at the user's discretion. To declare a variable we use the var command. 

```

Examples of variable usage in JS
Name is a string variable 
age is numeric variable 

var name= 'Ashok';
var age=55;
console.log(name+' is '+age+' years old.');

```

In the above examples, we are assigning a value to a variable. We could just initialize a variable as well as shown below.

```

var n;
console.log(n);

```

Variables defined by a user can contain letters, numbers, _, $. Make sure that the variables are not starting with a number. Best to start a variable with a letter.

```
// Best ways to define a variable is to use a camel case or an underscore.

var firstName= "Aryans"; //camel case
var first_name = "Aryans"; // Underscore

/* Recommended to use a pascal case in Object Oriented programing while initializing constructors, class */

var FirstName = "Aryans";

```
_**let**_ and _**const**_ keywords can be used when declaring variables. _**Let**_ is similar to the usage of the keyword variable as seen in the below example.

```

let name;
console.log(name);
name = "Aryans";
console.log(name);
name = "Game";
console.log(name);

```

_**Const**_ keyword is generally used when we would like to make a variable value constant.

```

const name = "Aryans";
console.log(name);

name = "Sara";

```
The above program will result in an error as the name was assigned a value of "Aryans" and later on it is being changed to Sara, which defies the basic property of keeping the variable value constant throughout the program.

***

## DataTypes

Datatypes define the type of value that can be assigned to a variable. For eg z = 2 implies that z variable contains a numeric value. Similarly lastname = 'Aryans' implies that lastname contains a string value.

_Primitive Datatype used in Javascript are as seen below_ : 

**Numbers**: Integers , Floating point numbers for decimals.

**String**: Sequence of characters used for text.

**Boolean**: Variables with only two states "True"/"False"

**Undefined**: No value assigned to the variable yet.

**Null**: Non-existant  

**Symbols**

JavaScript is dynamically typed, which means the variables assumes different datatypes based on the value assigned to it at various intervals within the program. Let us review the below example where we assign a string to variable n and eventually assign a number to the variable n. The "_typeof_" function provides us the datatype of the variable n.

```
const name = "Aryans";
console.log('Datatype of name is '+ typeof name);

const age = 55;
console.log('Datatype of age is '+ typeof age);

const holdsStocks = null;
console.log('Datatype of holdsStocks is '+ typeof holdsStocks );

let holdsBonds;
console.log('Datatype of holdsBonds is '+ typeof holdsBonds );

const mastersDegree = true;
console.log('Datatype of mastersDegree is '+ typeof mastersDegree);

const hobbies = ['biking','bowling'];
console.log('Datatype of hobbies is '+ typeof hobbies);


```

***

## Type Conversion

We encounter scenarios which require us to convert the datatype. For example if you would like to get the length of the number using the length function, it would result in undefined because length function is applicable only for strings. The below example helps us understand the TyepConversion scenarios.

```
let val;

//Number to string 

val = 555;

console.log(val);
console.log(typeof val);
console.log(val.length);
console.log(String(val).length);

val = String(5);

console.log(val);
console.log(typeof val);
console.log(val.length);

// Boolean to string 

val = true;
console.log(val);
console.log(typeof val);
console.log(val.length);
console.log(String(val));
console.log(typeof String(val));
console.log(String(val).length);

// Alternate ways to turn a number or a boolean to a string

val = (5).toString();
console.log(val);
console.log(typeof val);
console.log(val.length);
val = (true).toString();
console.log(val);
console.log(typeof val);
console.log(val.length);

//String to Number

val = Number('5')
console.log(val);
val = Number(true);
console.log(val);
val = Number(false);
console.log(val);
val = Number(null);
console.log(val);
val = Number('hello');
console.log(val);
val = Number([1,2,3]);
console.log(val);

// Extracting Integer/Float of a string

val = parseInt('100.54')
console.log(val);
val = parseFloat('100.54')
console.log(val);

```
***

**Math Object**

Objects have properties and methods. Methods are similar to functions. Please find the list of commonly used properties and Methods for the Math Object.

```

// Math Object Properties

val = Math.PI;
console.log(val);

val = Math.E;
console.log(val);


//Math Object Methods

val = Math.round(10.35);
console.log(val);

val = Math.ceil(10.56);
console.log(val);

val = Math.floor(10.36);
console.log(val);

val = Math.abs(-3);
console.log(val);

val = Math.pow(8,2);
console.log(val);

val = Math.min(2,33,4,5,666,77,88);
console.log(val);

val = Math.max(2,33,4,5,666,77,88);
console.log(val);

val = Math.random();
console.log(val);


```