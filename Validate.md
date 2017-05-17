Validate is the main function of the module.
After requiring the module you can call the validate function:

```javascript
const hyvalidate = require('hyvalidator').validate;
let variable,rule;

hyvalidate(variable,rule);
```

the rule object is built using a factory bundled with the module
(See Rule Documentation, Link in the Side Bar)


In case there's an error in the value provided, The validate method will return an Array containing all the errors.

```javascript
const hyvalidate = require('hyvalidator').validate;
let variable="ILoveToutou@IReallyDo";
let rule;

console.log(hyvalidate(variable,rule));
```
If there are Errors, the output would be something like this
```bash
["This Variable is expected to be an Email",
"This Varible's length should be lower than 10"]
```
If there are no errors, Validate will return null
```bash
null
```
> See more about the Rule factory in the Rules Documentation