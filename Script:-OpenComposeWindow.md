Open a new compose window with a certain subject.

## Script

```javascript
let subject = this.mVariables[0];

var url = encodeURI("mailto:?Subject=" + subject);
this.mWindow.open(url, "_self", "chrome,extrachrome,menubar,resizable,scrollbars,status,toolbar");
```

## Usage

Open a new compose window withthe subject. `hi there`:

```
[[SCRIPT=OpenComposeWindow|Hi there]]
```
