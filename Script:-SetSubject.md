Set subject dynamically, for example based on the current subject or any other Quicktext variable.

## Script

```javascript
let subject = this.mVariables[0];

if (this.mWindow.document.getElementById('msgSubject')) {
  this.mWindow.document.getElementById('msgSubject').value = subject;
}
```

## Usage

Adding "RE: " to the current Subject:

```
[[SCRIPT=setSubject|RE: [[SUBJECT]]]]
```
