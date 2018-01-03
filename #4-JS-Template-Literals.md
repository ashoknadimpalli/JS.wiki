## Template Strings Examples

```
const name = "Aryans";
const age = 55;
const job = "web developer";
const city = "DC";
let html_wo_template_strings;
let html_w_template_strings;

// without template strings (es5)

html_wo_template_strings = '<ul><li> Name: '+ name + '</li><li> Age :'+ age + '</li><li> Job:'+
job + '</li><li> City: '+ city + ' </li></ul>';

document.body.innerHTML = html_wo_template_strings;

html_wo_template_strings = '<ul>'+
       '<li> Name: '+ name + '</li>' +
       '<li> Age :'+ age + '</li>' +
       '<li> Job:'+job + '</li>' +
       '<li> City: '+ city + ' </li>' +
       '</ul>';
document.body.innerHTML = html_wo_template_strings;

// with template literals

html_w_template_strings = `
      <ul>
        <li> Name: ${name} </li>
        <li> Age: ${age} </li>
        <li> Job: ${job} </li>
        <li> City: ${city} </li>
      </ul>
`;

document.body.innerHTML = html_w_template_strings;


```