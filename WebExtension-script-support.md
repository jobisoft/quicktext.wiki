Quicktext scripts are either created internally in the Quicktext settings window in the _scripts_ tab, or in an external script add-on. Many useful scripts are available in the [Quicktext Community Script Add-on](https://addons.thunderbird.net/de/thunderbird/addon/quicktext-community-scripts/), which also serves as a base for custom script add-ons.

## Internal Scripts

![](https://user-images.githubusercontent.com/5830621/40065203-7dfb9d2c-5861-11e8-9987-dcf9d8f0e9c5.png)

Once you have created an internal script with the name "TestScript" you can call it in one of your templates:

```
[[SCRIPT=TestScript]]
```

Quicktext scripts are written using the Javascript language, and what ever you return is going to be inserted instead of the SCRIPT tag. A simple script would be something like:

```
var date = new Date();
if (date.getHours() < 12)
  return "Good morning";
else
  return "Good afternoon";
```

## External Scripts

_TBD_

## Passing variables to scripts

If you want to use variables, you can call your template with:

```
[[SCRIPT=TestScript|myvar]] 
```

To get the myvar-value in the script, access the variables array:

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

Call it in your script like so:

```
[[SCRIPT=TestScript|[[TO=firstname]]]]
```
## Using WebExtension APIs

External scripts can use all documented methods of [Thunderbird's WebExtension APIs](https://webextension-api.thunderbird.net/en/stable/).

## Advanced usage

You can also access all the values that you would get by using the tags. There are two types of functions that you can use: 

```
await this.quicktext.getTag(tagname, parameters); 
```

and 

```
await this.quicktext.processTag(tagname, parameters); 
```

with the tagname in lowercase. The get-function is what Quicktext uses to process the tags so the function needs the same variables as the tag does. It takes an array of variables, so for a tag like `[[TO=firstname]]` you would get the same value in a script by calling:

```
let firstname = await this.qicktext.getTag("to", ["firstname"]);
```

The process-function will provide access to the entire dataset. You can dump it into the console by calling:
 
```
console.log(JSON.stringify(await this.quicktext.processTag("to")));
```

Most process-functions don't need any variables but some do. You will have to try (we do not know).

### Executing other scripts

It is also possible to execute another script by calling:

```
var output = await this.quicktext.getTag("script",["GoodMornig", "John"])
```

`GoodMorning` is the scriptname, `John` is the first parameter.