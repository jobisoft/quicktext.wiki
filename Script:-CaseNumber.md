This script adds a reference prefix+number in front of the current subject and adds reference text to body:
## Script
```javascript
let prefix = this.mVariables[0];

var subjectField = this.mWindow.document.getElementById('msgSubject');

var curDate = new Date();

var yyyy = curDate.getFullYear().toString();
var yy = yyyy.substr(2,2);
var mm = (curDate.getMonth() + 1).toString();
if (mm.length < 2) mm = "0" + mm;
var dd = curDate.getDate().toString();
if (dd.length < 2) dd = "0" + dd;
var hh = curDate.getHours().toString();
if (hh.length < 2) hh = "0" + hh;
var nn = curDate.getMinutes().toString();
if (nn.length < 2) nn = "0" + nn;
var myTimestamp = yyyy + "-" + mm + "-" + dd + " @ " + hh + ":" + nn;
var myNum = yy + mm + dd + hh + nn;

var caseID = prefix + "-" + myNum;
var oldSubject = "";
var newSubject = "";

if (subjectField)
{
  oldSubject = subjectField.value;
  newSubject =  "[" + caseID + "] " + oldSubject;
  subjectField.value = newSubject;
}

return "Reference number: " + caseID + "\n";
```

## Usage

Using this script in your template: 
```
[[SCRIPT=CaseNumber|AREF]]
```
where AREF can be any other prefix.
Result in this case will be for your subject for example: [AREF-2001311245]