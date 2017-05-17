Validate is the main function of the module.
After requiring the module you can call the validate function:

```javascript
const hyvalidate = require('hyvalidator').validate;
let variable,rule;

hyvalidate(variable,rule);
```

the rule object is built using a factory bundled with the module
(See Rule Documentation, Link in the Side Bar)