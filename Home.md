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
