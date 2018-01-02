## Strings Methods

When we are using strings in a program we might have to perform various operations on the strings such a s Concatenation, Appending, calculating the length of the string etc. The below example shows the various common activities and how they can be performed using the string methods.

```

const firstName = 'Aryans';
const lastName = 'Star';

let val;

// Concatenation

val = firstName + ' ' + lastName;
console.log(val);
// Append

val = firstName +"'s lastname is "+lastName;
console.log(val);

//Escaping

val = firstName + '\'s batting style is awesome and I cant\'t wait to bowl him an over and test my skills'
console.log(val)

//Length

console.log(firstName.length);

// Method Concat

val = firstName.concat(' ', lastname);
console.log(val);

// indexOf : provides us the position of the char in the string

val = firstName.indexOf('y');
console.log(val);

val1 = 'Aryansys';
console.log(val1.lastIndexOf('y'));

// Extract a character based on the position within a string

val = firstName[2];
console.log(val);

// change Case 

val = firstName.toUpperCase();
console.log(val);
val = firstName.toLowerCase();
console.log(val);


// Length of a string

console.log(firstName.length);


// Character at a particular location 

val = firstName.charAt('2');
console.log(val)

val = firstName.charAt(firstName.length -1);
console.log(val)

// Substring 

val = firstName.substring(0,4);
console.log(val)

// Split the string based on a delimiter

var str = 'ISA*00* *00* *ZZ*ENH9999 *ZZ*80882 *120430*1144*^*00501*200000031*1*P*:,GS*HC*ENH9999*80882*20120430*1144*69*X*005010X222A1,ST*837*0534*005010X222A1,BHT*0019*00*3920394930206*20120428*1615*CH,NM1*41*2*HAPPY HEALTH PLAN*****46*ENH9999,PER*IC*MICAH THOMAS*TE*5555552222,NM1*40*2*EDSCMS*****46*80882~HL*1**20*1';
console.log(str.split(','));

```

