Quicktext script are created in the Quicktext settings window in the _scripts_ tab. 

![](https://user-images.githubusercontent.com/5830621/40065203-7dfb9d2c-5861-11e8-9987-dcf9d8f0e9c5.png)

Once you have created a script with the name "TestScript" you can call it in one of your templates via

```
[[SCRIPT=TestScript]]
```

Quicktext scrips are written using the Javascript language, and what ever you return is going to be inserted instead of the SCRIPT tag.

### Example script

A simplest script would be something like:

```
var date = new Date();
if (date.getHours() < 12)
  return "Good morning";
else
  return "Good afternoon";
```

### Passing variables

If you want to use variables, you can call your script with 

```
[[SCRIPT=TestScript|myvar]] 
```

To get the myvar-value in the script, access the mVariables array:

```
var variable = this.mVariables[0];
return variable;
```

You can use as many variables as you want. To go through all variables you can do this:

```
var vars = [];
for (var i = 0; i < this.mVariables.length; i++)
  vars.push(this.mVariables[i]);
return vars.length;
```

### Example script using variables

Since you can use tags recursively, the above example script can be extended to:

```
var date = new Date();
if (date.getHours() < 12)
  return "Good morning " + this.mVariables[0];
else
  return "Good afternoon " + this.mVariables[0];
```

Call it in your script like so:

```
[[SCRIPT=TestScript|[[TO=firstname]]]]
```
