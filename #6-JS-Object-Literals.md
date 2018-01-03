```
const person = {
firstName: 'Aryans',
lastName: 'Varma',
age: 55,
email: 'hahaha@email.com',
hobbies: ['bowling','cycling','swimming'],
address: {
city: 'Lalaland',
state: 'Lala'
},
getBirthYear: function(){
return 2017-this.age;
}
}
let val;

val = person;
console.log(val);

val = person.firstName;
console.log(val);

val = person.lastName;
console.log(val);

val = person.age;
console.log(val);

val = person.email;
console.log(val);

val = person.hobbies;
console.log(val);

val = person.hobbies[2];
console.log(val);

val = person.address;
console.log(val);

val = person.address.state;
console.log(val);

val = person.address.city;
console.log(val);

val = person.getBirthYear();
console.log(val);

```

