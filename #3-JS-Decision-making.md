## Decision Making -- If Else

Decision to adopt a particular process is an integral part of any activity. If Else condition supports this process and provides an output based on a given criteria being satisfied. If Else command validate the condition and execute the sequence of conditions if the condition holds true.

```

var name = 'John'
var age = 26
var isMarried = 'yes'

if(isMarried == 'yes') {
console.log( name + ' is married!') }
else {
console.log(name + ' is not married yet')}

```

The above program checks whether the isMarried variable has a value of yes, if the condition is true it prints the person is married and if the condition fails, it prints the person is not married yet. Within the condition we see that the value in the variable isMarried is being compared with the string 'yes' on the right hand side using the double equals to symbol "==" . Good practice is to use the "===" so that exact literal is being compared. Let us use the below example to understand.

```
var age = 26

console.log('Using the double equals to in condition')

if(age == '26') {
console.log( 'Number 26 being compared to a string 26 in quotes  and is equal' ) }

if(age == 26) {
console.log('Number 26 being compared to a Number 26 and is equal')}

console.log('Using the triple equals to in condition')

if(age === '26') {
console.log( 'Number 26 being compared to a string 26 in quotes  and is equal' ) }
else if(age === 26) {
console.log('Number 26 being compared to a Number 26 and is equal')}

```

***

## Decision Making -- Boolean Logic

There are 3 operators that could be used in the conditional statements as seen below.

a) And (&&)

b) OR (||)

c) NOT (!)


```
var age = 26

console.log('Age is : '+age)
console.log('Checking the AND operator')

if(age >= 20 && age <=30) {
console.log('Eligible for writing the Entrance test')}
else { console.log('Not Eligible for writing the Entrance test')
}


var age = 19
console.log('Age is : '+age)
console.log('Checking the OR operator')

if(age < 20 || age > 30) {
console.log('Not Eligible for writing the Entrance test')}
else { console.log('Eligible for writing the Entrance test')
}


var age = 25
console.log('Age is : '+age)
console.log('Checking the OR operator')
if(age < 20 || age > 30) {
console.log('Not Eligible for writing the Entrance test')}
else { console.log('Eligible for writing the Entrance test')
}

var age = 31
console.log('Age is : '+age)
console.log('Checking the OR operator')
if(age < 20 || age > 30) {
console.log('Not Eligible for writing the Entrance test')}
else { console.log('Eligible for writing the Entrance test')
}


var age = 25
console.log('Age is : '+age)
console.log('Checking the NOT operator')
if (!(age < 20)) {
console.log('Eligible for writing the Entrance test')}
else { console.log('Not Eligible for writing the Entrance test')
}

```

***

## Decision Making: Case Statement

Switch case provides the same functionality as if else statements. The below examples will provide the details and also the syntax.

```

var n = 1;

switch (n) {
        case 1:
               console.log('One');
               break;
         case 2:
               console.log('Two');
               break;
         case 3:
               console.log('Three');
               break;
}

```  
                 




