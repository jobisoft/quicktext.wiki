A growing collection of useful Quicktext scripts, feel free to contribute.

# Combine nickname and firstname to one variable

If anyone wants to use the nickname variable, he is limited on it:

* He usually has not a nickname for all of his contacts. As an ugly workaround he could fill the missing nicknames with the firstnames in the address book.
* When not doing so, he is only able to use a template with the nickname variable on persons with a nickname. He can't address a mixed group of firstnames and nicknames or a group with firstnames only using this template.

Further information can be found in the [issue 122](https://github.com/thundernest/quicktext/issues/122).

## Script: **TOnickname**

```
var data = this.mQuicktext.process_to(mVariables);

// use name if nickname is not available
if(typeof data['nickname'] == 'undefined') {
  data['nickname'] = [];
}
for(var i = 0; i < data['firstname'].length; i++) {
  if(typeof data['nickname'][i] == 'undefined') {
    data['nickname'][i] = data['firstname'][i];
  }
}

if(typeof data['nickname'] != 'undefined') {
  if(mVariables.length < 1) mVariables[0] = ", ";
  return data['nickname'].join(mVariables[0].replace(/\\n/g, "\n").replace(/\\t/g, "\t"));
} else return "";
```

## Usage:

Assuming you want to write an email to your good friends Samuel (nickname Sam) and David (no nickname).

Using the normal template `Hello [[TO=firstname|, hello ]],` would resolve to: `Hello Samuel, hello David,`

Using the script template `Hello [[SCRIPT=TOnickname|, hello ]],` would resolve to: `Hello Sam, hello David,`
