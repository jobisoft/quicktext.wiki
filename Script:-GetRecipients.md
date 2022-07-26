Get recipients of the mail in a list. (similar to what `[[TO=fullname]]` and `[[TO=email]]` returns)

## Script (Thunderbird 102 or newer)

```javascript
let result       = "";


let toRow       = this.mWindow.document.getElementById("addressRowTo");
let toAddresses = toRow.getElementsByAttribute("emailAddress", "*");

for(let toAddress of toAddresses) {
  result += "To: " + toAddress.getAttribute("label") + "\r\n";
}


let ccRow       = this.mWindow.document.getElementById("addressRowCc");
let ccAddresses = ccRow.getElementsByAttribute("emailAddress", "*");

for(let ccAddress of ccAddresses) {
  result += "CC: " + ccAddress.getAttribute("label") + "\r\n";
}


let bccRow       = this.mWindow.document.getElementById("addressRowBcc");
let bccAddresses = bccRow.getElementsByAttribute("emailAddress", "*");

for(let bccAddress of bccAddresses) {
  result += "BCC: " + bccAddress.getAttribute("label") + "\r\n";
}


let replyToRow       = this.mWindow.document.getElementById("addressRowReply");
let replyToAddresses = replyToRow.getElementsByAttribute("emailAddress", "*");

for(let replyToAddress of replyToAddresses) {
  result += "Reply to: " + replyToAddress.getAttribute("label") + "\r\n";
}


return result;
```

## Usage

Get recipient list:

```
[[SCRIPT=GetRecipients]]
```

Returns:

```
To: John Doe <john.doe@example.com>
To: Jane Doe <jane.doe@example.com>
CC: test1@example.com
BCC: test2@example.com
Reply to: Test <test@example.com>
```
