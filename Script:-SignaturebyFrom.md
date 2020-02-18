Intro
-----
If you don't use the signature function in tb or have several occasions where you want to change the signature depending on the chosen sending address afterwards you can insert the corresponding signature with this script e.g.

* From address is: example@work.com -> signaturetext for work
* From address is: example@private.com -> signaturetext for private

So this script makes sense if you use more than one sending e-mailaddress.

Template
--------
Make a template named kr and put this line in the template:

`[[SCRIPT=kr|[[FROM=email]]]]`

-> Save

Script
------
Make a script named kr and put in the following lines with your corresponding e-mailaddress. 

<pre><code>// Read the e-mailaddress in FROM header to cmail
var cmail = this.mVariables[0];

// Depending on e-mailaddress return signature
switch (cmail) {
case "example1@work.com": case "exmple2@work.com":
return "Kind Regards\n\nYour Name\n\n\n\n--\nYour Firm \nAddress1 \nAddress2 \nAddress3 \nCountry \n \nPhone: \nWeb: \nE-Mail:"
break;
case "example@private.com":
return "Kind Regards\n\nYour Name";
break;
case "another@mail.com":
return "Greetings...";

}</code></pre>

-> Save




