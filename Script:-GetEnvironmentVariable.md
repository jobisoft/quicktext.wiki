Get environment variable from the system. Possible variables are `USERNAME`, `COMPUTERNAME`, `HOMEPATH` and `TEMP`.

## Script

Scriptname: GetEnvironmentVariable

```javascript
let type = this.mVariables[0];

try {
  var environment = Cc["@mozilla.org/process/environment;1"].getService(Ci.nsIEnvironment);
  return environment.get(type);
} catch (e) {
  return("Error Ci.nsIEnvironment.get(" + type + "): " + e);
}
```

## Usage

Get environment variable `USERNAME`:

```
[[SCRIPT=GetEnvironmentVariable|USERNAME]]
```

Get environment variable `COMPUTERNAME`:

```
[[SCRIPT=GetEnvironmentVariable|COMPUTERNAME]]
```

Get environment variable `HOMEPATH`:

```
[[SCRIPT=GetEnvironmentVariable|HOMEPATH]]
```

Get environment variable `TEMP`:

```
[[SCRIPT=GetEnvironmentVariable|TEMP]]
```

## Script for subsequent variables

Scriptname: GetDocumentpath

```javascript
var computername = this.mQuicktext.process_script(['GetEnvironmentVariable', 'COMPUTERNAME']);

var documentpath = '';
if(computername == "computer1") documentpath = 'C:\Documents\';
if(computername == "computer2") documentpath = 'D:\Important\Documents\';

return documentpath;
```

## Usage for subsequent variables

```
[[SCRIPT=GetDocumentpath]]
```
