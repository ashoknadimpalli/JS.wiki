## Variables

Variables are very useful for storing values and eventually utilizing them within the program at the user's discretion.

```

Examples of variable usage in JS
Name is a string variable 
age is numeric variable 

var name= 'Ashok';
var age=55;
console.log(name+' is '+age+' years old.')

```

***

## DataTypes

Datatypes define the type of value that can be assigned to a variable. For eg z = 2 implies that z variable contains a numeric value. Similarly lastname = 'Aryans' implies that lastname contains a string value.

_Primitive Datatype used in Javascript are as seen below_ : 

**Numbers**: Integers , Floating point numbers for decimals.

**String**: Sequence of characters used for text.

**Boolean**: Variables with only two states "True"/"False"

**Undefined**: No value assigned to the variable yet.

**Null**: Non-existant  

JavaScript is dynamically typed, which means the variables assumes different datatypes based on the value assigned to it at various intervals within the program. Let us review the below example where we assign a string to variable n and eventually assign a number to the variable n. The "_typeof_" function provides us the datatype of the variable n.

```
var n = "Hello World!"
console.log('The value of n before being assigned to integer 25 is :' + n)
console.log(typeof n)

var n = 25;
console.log('The value of square of n after being assigned to integer 25 is :' + n * n)
console.log(typeof n)