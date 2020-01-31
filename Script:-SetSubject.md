

This script allows to combine nickname and firstname into one placeholder, using the firstname as fallback if the nickname is not defined.

## Script

```javascript
let subject = this.mVariables[0];

if (this.mWindow.document.getElementById('msgSubject')) {
  this.mWindow.document.getElementById('msgSubject').value = subject;
}
```

## Usage

Assuming you want to write an email to your good friends Samuel (nickname _Sam_) and David (no nickname).

Using this script in your template: 

```
Hello [[SCRIPT=ToNickname|, hello ]],
```

would resolve to: 

```
Hello Sam, hello David,
```
