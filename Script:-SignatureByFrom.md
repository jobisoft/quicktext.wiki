If you don't use the signature function in Thunderbird or have several occasions where you want to change the signature depending on the chosen sending address afterwards you can insert the corresponding signature with this script e.g.

* From address is: example@work.com
  * -> use a work signature
* From address is: example@private.com
  * -> use a private signature

So this script makes sense if you use more than one sending e-mailaddress.

## Script

```javascript
// Read the e-mailaddress in FROM header to variable emailaddress
var emailaddress = this.mVariables[0];

// Depending on e-mailaddress return signature
switch (emailaddress) {
    case "example1@work.com":
    case "example2@work.com":
        return
            "Kind Regards\n" + 
            "\n" +
            "Your Name\n" +
            "\n" +
            "\n" +
            "\n" +
            "--\n" +
            "Your Firm\n" +
            "Address1\n" +
            "Address2\n" +
            "Address3\n" +
            "Country\n" +
            "\n" +
            "Phone: ...\n" +
            "Web: ...\n" +
            "E-Mail: ..."
        break;

    case "example@private.com":
        return
            "Kind Regards\n" +
            "\n" +
            "Your Name";
        break;

    case "another@mail.com":
        return "Greetings...";
}
```

## Usage

Using this script anywhere in your template would append the custom signature depending on the corresponding e-mailaddress:

```
[[SCRIPT=SignatureByFrom|[[FROM=email]]]]
```
