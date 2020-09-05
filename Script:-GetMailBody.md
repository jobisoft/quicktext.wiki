Sometimes, you want to perform action based on some item(s) present(s) in the body of the mail. For now, Quicktext has no shortcut to access it. Here is a short script that return you the body in plaintext format.

## Script

`GetMailBody`
```javascript
var editor = this.mWindow.gMsgCompose.editor;
var text = editor.outputToString('text/plain', 0) // use 'text/html' to get formatted content
return text
```

## Usage

Then, you can now use it to retrieve the body text in any other script:

`MyWonderfulScript`
```javascript
text = this.mQuicktext.get_script(["GetMailBody"])

//process the text string as you wish
```

An example for use with schleuder mailing list is explain here: <a href="https://github.com/thundernest/quicktext/wiki/Script:-SchleuderResend">Script: SchleuderResend</a>.