Toggles signing (GPG) of messages. A script by [araujorm](https://github.com/araujorm) contributed in [#346](../issues/346).

## Script

Scriptname: ToggleSignMessage

```javascript
let type = this.mVariables[0];

var win = this.mWindow;

if ( type == null ||
     (type == "on" && !win.gSendSigned) ||
     (type == "off" && win.gSendSigned) ) {
  win.toggleGlobalSignMessage();
}
```

## Usage

Toggles current state of signing (GPG) messages.

```
[[SCRIPT=ToggleSignMessage]]
```

Set signing (GPG) messages to: "on"

```
[[SCRIPT=ToggleSignMessage|on]]
```

Set signing (GPG) messages to: "off"
```
[[SCRIPT=ToggleSignMessage|off]]
```

araujorm states: An example follows that I find useful to report spam to a certain service. My identity (GPG) signs messages but default, but the signature attachment could be misinterpreted by that service since they want us to attach the message (forwarded as an attachment). So I made this quicktext template to quickly fill the From and To fields, while also disabling the GPG signing of that message when forwarding a spam message as an attachment. Hope it is useful to somebody else.

```
[[SCRIPT=Identity|setIdentity|id1]][[SCRIPT=ToggleSignMessage|off]][[SCRIPT=RemoveRecipients|all]][[SCRIPT=AddRecipients|to|spam-report@service-address.domain]]
```
