#Client Side Xss (nodejs)
* npm install js-htmlencode
or 
* Modify - package.json 
Under "dependencies"
Add - "js-htmlencode": "^0.3.0",

Declare 
* var htmlEncode = require('js-htmlencode').htmlEncode;
* var htmlDecod e = require('js-htmlencode').htmlDecode;

Use 
* htmlEncode(data);
* htmlDecode(data);

#
var htmlEncode = require('js-htmlencode').htmlEncode;
var htmlDecode = require('js-htmlencode').htmlDecode;
 
export class XssHelper{

     XssEncode(value:any):any{
        if(value!=null){
            return htmlEncode(value);
        }
        return value;
    }
     XssDecode(value:any):any{
        if(value!=null){
            return htmlDecode(value);
        }
        return value;
    }
   
}

https://www.npmjs.com/package/js-htmlencode



other way of using '

external load 
import "js-htmlencode";



import { htmlDecode, htmlEncode } from 'js-htmlencode';

export class XssHelper {

    public static XssEncode(value: any): any {
        if (value != null) {
            return htmlEncode(value);
        }
        return value;
    }
    public static XssDecode(value: any): any {
        if (value != null) {
            return htmlDecode(value);
        }
        return value;
    }

}


