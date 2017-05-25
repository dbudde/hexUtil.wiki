**hexUtil** is a ColdFusion based utility component for converting hexadecimal numbers to decimal and vice versa. Below you will find a list of available methods and descriptions of what they do.

## Methods

### decimalToHex(number) - returns string
Converts a decimal based number to a hexadecimal string representation.

#### Arguments
* **number** - (numeric / required) The decimal number to convert to hexadecimal.

#### Usage
    <cfset hex = hexUtil.decimalToHex(255) />
    
    <cfscript>
        hex2 = hexUtil.decimalToHex(510);
    </cfscript>
<br>


### hexCharToDecimal(char) - returns numeric
Converts a hex based character to it's decimal based value (0 - 15).

#### Arguments
* **char** - (string / required) A single hexadecimal character to be converted.

#### Usage
    <cfset value = hexUtil.hexCharToDecimal("5") />
    
    <cfscript>
        value2 = hexUtil.hexCharToDecimal("B");
    </cfscript>
<br>


### hexToDecimal(hexValue) - returns numeric
Converts a hex based value to an decimal based value.

#### Arguments
* **hexValue** - (string / required) A hexadecimal string to be converted.

#### Usage
    <cfset value = hexUtil.hexToDecimal("FF00FF") />
    
    <cfscript>
        value2 = hexUtil.hexToDecimal("BC14BC");
    </cfscript>
<br>


### isHex(hexValue) - returns boolean
Determines whether the *hexValue* argument is a hexadecimal string.

#### Arguments
* **hexValue** - (string / required) A string to be test whether it is hexadecimal.

#### Usage
    <cfset isHexValue = hexUtil.isHex("FF00FF") />
    
    <cfscript>
        isHexValue2 = hexUtil.isHex("BC14BC");
    </cfscript>
<br>
