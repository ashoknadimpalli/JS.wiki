## Arrays

Arrays are similar to matrices and very essential part of the regular programming challenges.

```
// Creating arrays : Two ways to create an array

const numbers = [1,23,45,78,56,46,29,94];
console.log(numbers);

const numbers2 = new Array(37,47,83,52,37,36);
console.log(numbers2);
// Array of strings
const fruit = ['Apple','Strawberry','Banana','Orange','Pear']
console.log(fruit);
// Array of mixed datatype values
const mixed = [22,'Apple',null,undefined,true,{a:1,b:2}, new Date()];
console.log(mixed);


let val;

// Array Length
console.log('Length of array Numbers');
val = numbers.length;
console.log(val);

//Check if the below variable holds an array
console.log('Checking if the variable contains an array ');
val = Array.isArray(numbers);
console.log(val);

//Get single value
console.log('Extracting the value in the 4th position of an array ');
val = numbers[3];
console.log(val);

//Get single value
console.log('Extracting the value in the 0th position of an array ');
val = numbers[0];
console.log(val);

// Insert into an array, which is actually replacing the value in a specified position
console.log('Inserting a value in the 3rd position of an array ');
console.log(numbers);
numbers[2] = 100;
console.log(numbers);

// Index of a value in the array

console.log('Index of a value in teh array');
val = numbers.indexOf(78);
console.log(val);

// Mutating arrays
//Add numbers to the end
console.log('Adding numbers to the end');
numbers.push(250);
console.log(numbers)

//add numbers to the front
console.log('Add numbers to the front');
numbers.unshift(120);
console.log(numbers);

// Take off numbers from the undefined
console.log(' Remove numbers at the end of the array');
numbers.pop();
console.log(numbers);

// Take off numbers from the front of the arrays
console.log(' Remove numbers at the front of the array');
numbers.shift();
console.log(numbers);

// Splice values from the array
console.log('Splice values from the array, in the below example remove values between prosition 1 and position 3');
numbers.splice(1,3);
console.log(numbers);

// Reverse numbers in an array
console.log('Reverse the numbers in an array');
numbers.reverse();
console.log(numbers);

// Concatenate arrays
console.log('Concatenating two arrays');
val = numbers.concat(numbers2);
console.log(val);

// Sorting arrays
console.log('Sorting array of strings ');
val = fruit.sort();
console.log(val);
console.log('Sorting array of numbers ');
val = numbers.sort();
console.log(val);

```