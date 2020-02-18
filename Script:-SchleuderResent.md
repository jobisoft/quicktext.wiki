If you are working with schleuder mailing list, it's sometime when answering people to re-add all the `x-resent: email@domain.tld`.

## Script

```javascript
// Get the mail body (see https://github.com/thundernest/quicktext/wiki/Script:-GetMailBody)
text = this.mQuicktext.get_script(["GetMailBody"])

var resentLines = text.match(/Resent: .*\n/g)
var fromLines = text.match(/From: .*\n/g)
var toLines = text.match(/To: .*\n/g)
var ccLines = text.match(/Cc: .*\n/g)

var headerLines = []

if (resentLines != null) { headerLines = headerLines.concat(resentLines) }
if (fromLines != null) { headerLines = headerLines.concat(fromLines[0].split(",")) }
if (toLines != null) { headerLines = headerLines.concat(toLines[0].split(",")) }
if (ccLines != null) { headerLines = headerLines.concat(ccLines[0].split(",")) }

var resentEmails = []
var elem
var email
for (elem in headerLines) {
   if (headerLines[elem] == null) { continue };

   // Match all possible email in the string
   emails = headerLines[elem].match(/\S+@\S+\.\S+/g)
   if (emails == null) { continue };

   emails = emails.map(sanitizeMail)

   for (email in emails) { 
       resentEmails.push("x-resent: ".concat(emails[email]))
   }
}
return resentEmails.join("\n")

function sanitizeMail(value) {
   return value.replace(/</g, '').replace(/>/g, '').replace(/"/g,'')
}
```