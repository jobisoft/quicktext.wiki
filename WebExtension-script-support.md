This document applies to Quicktext v6.6 or later.

## Internal Scripts

Quicktext scripts can be created internally in the Quicktext settings window in the _scripts_ tab:

<p align="center">
<img width="800" height="519" alt="test-script" src="https://github.com/user-attachments/assets/51130510-0c34-48f5-837c-ced778732503" />
</p>

Once you have created an internal script with the name "TestScript" you can call it in one of your templates:

```
[[SCRIPT=TestScript]]
```

Quicktext scripts are written using the Javascript language, and whatever you return is going to be inserted instead of the SCRIPT tag. A simple script example:

```
var date = new Date();
if (date.getHours() < 12)
  return "Good morning";
else
  return "Good afternoon";
```

## External Scripts

Internal scripts are currently still supported in Manifest V2, but not in the new standard Manifest V3. Quicktext will support Manifest V2 (and internal scripts) as long as possible. The alternative approach, which is compatible with Manifest V3, is to use an external script Add-on, which hosts and executes the scripts. You might want to try out the [Quicktext Community Scripts Add-on](https://addons.thunderbird.net/addon/quicktext-community-scripts/), which includes popular scripts maintained by the community.

The `CSCRIPT` tag will use a script from the installed *Quicktext Community Scripts Add-on*. To include the [AddRecipients](https://github.com/jobisoft/quicktext-community-scripts/blob/main/scripts/AddRecipients.mjs) script:

```
[[CSCRIPT=AddRecipients|to|user@inter.net]]
```

A list of all scripts available in the *Quicktext Community Scripts Add-on* can be found in the [GitHub repository of the community script Add-on](https://github.com/jobisoft/quicktext-community-scripts/tree/main/scripts).

This repository also serves as a blueprint for custom script Add-ons. Clone it, add custom scripts and modify its [`id`](https://github.com/jobisoft/quicktext-community-scripts/blob/main/manifest.json#L10) to something unique. Execute your own scripts via the `ESCRIPT` tag by specifying your unique Add-on id :

```
[[ESCRIPT=something.unique@my.custom.scripts|AwesomeFunction|to|user@inter.net]]
```

This will execute `AwesomeFunction('to','user@inter.net')`, a function provided by the custom scripts Add-on whose `id` is `something.unique@my.custom.scripts`.

## Passing variables to scripts

If you want to use variables, you can call your template with:

```
[[SCRIPT=TestScript|myvar]] 
```

To get the `myvar`-value in the script, access the `variables` array:

```
var variable = this.quicktext.variables[0];
return variable;
```

You can use as many variables as you want. To go through all variables you can do this:

```
let vars = [];
for (let variable of this.quicktext.variables) {
  vars.push(variable);
}
return vars.length;
```

### Example script using variables

Since you can use tags recursively, the above example script can be extended to:

```
var date = new Date();
if (date.getHours() < 12)
  return "Good morning " + this.quicktext.variables[0];
else
  return "Good afternoon " + this.quicktext.variables[0];
```

Call it in your template like so:

```
[[SCRIPT=TestScript|[[TO=firstname]]]]
```

## Using WebExtension APIs

External scripts can use all documented methods of [Thunderbird's WebExtension APIs](https://webextension-api.thunderbird.net/en/stable/) via the `browser.*` namespace. Internal scripts can only use the APIs and methods exposed through the `this` object:

<p align="center">
  <img src="https://github.com/user-attachments/assets/aeaa0ef6-4beb-4df3-9bd7-64651c99ba6b">
</p>

> **Note**: All methods of the compose API, which are exposed via `this.compose.*` are automatically acting on the currently active compose window, and you must not specify the first `tabId` parameter.

## Advanced usage

You can also access all the values that you would get by using the tags. There are two types of functions that you can use: 

```
await this.quicktext.getTag(tagname, parameter1, parameter2, ...); 
```

and 

```
await this.quicktext.processTag(tagname, parameter1, parameter2, ...); 
```

with the tag name in lowercase. The get-function is what Quicktext uses to process the tags, so the function needs the same variables as the tag does. For a tag like `[[TO=firstname]]` you would get the same value in a script by calling:

```
let firstname = await this.quicktext.getTag("to", "firstname");
```

The process-function will provide access to the entire dataset. You can dump it into the console by calling:
 
```
console.log(JSON.stringify(await this.quicktext.processTag("to")));
```

Most process-functions don't need any variables but some do. You will have to try (we do not know).

### Detecting a cancelled input

The `[[INPUT]]` tag opens a prompt. By default a cancelled prompt (Cancel, `Esc`, or closing the window) returns the same empty string `""` as pressing OK with an empty field, so a script cannot tell the two apart.

To distinguish them, pass a trailing options object with `nullOnAbort: true`. A cancelled prompt then resolves to `null` instead of `""`, mirroring the native `window.prompt()` (`null` = cancel, `""` = OK with empty input):

```
let answer = await this.quicktext.getTag("input", "Message", "text", { nullOnAbort: true });
if (answer === null) {
  // the user cancelled the prompt
} else {
  // the user pressed OK; answer may be "" (empty) or the entered text
}
```

The options object must be the **last** argument and is recognised because it is an object (all tag variables are plain strings). Without it, the legacy behaviour is unchanged. If you prefer an exception over a `null` check, throw it yourself:

```
let answer = await this.quicktext.getTag("input", "Message", "text", { nullOnAbort: true });
if (answer === null) throw new Error("Input cancelled");
```

### Executing other scripts

It is also possible to execute another script by calling:

```
var output = await this.quicktext.getTag("script", "GoodMorning", "John")
```

`GoodMorning` is the script name, `John` is the first parameter for the script.