#Client Side Xss (nodejs)
* npm install js-htmlencode
or 
Modify - package.json 
Under "dependencies"
Add - "js-htmlencode": "^0.3.0",

declare 
* var htmlEncode = require('js-htmlencode').htmlEncode;
* var htmlDecod e = require('js-htmlencode').htmlDecode;

//Using 
* htmlEncode(data);
* htmlDecode(data);


https://www.npmjs.com/package/js-htmlencode