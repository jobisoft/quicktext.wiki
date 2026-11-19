This document applies to Quicktext v6.6 or later.

## Table of Contents

<table>
<tr>
<td><a href="#alert"><code>ALERT</code></a></td>
<td><a href="#att"><code>ATT</code></a></td>
<td><a href="#attachment"><code>ATTACHMENT</code></a></td>
</tr>
<tr>
<td><a href="#clipboard"><code>CLIPBOARD</code></a></td>
<td><a href="#counter"><code>COUNTER</code></a></td>
<td><a href="#cursor"><code>CURSOR</code></a></td>
</tr>
<tr>
<td><a href="#date"><code>DATE</code></a></td>
<td><a href="#from"><code>FROM</code></a></td>
<td><a href="#header"><code>HEADER</code></a></td>
</tr>
<tr>
<td><a href="#image"><code>IMAGE</code></a></td>
<td><a href="#input"><code>INPUT</code></a></td>
<td><a href="#orgatt"><code>ORGATT</code></a></td>
</tr>
<tr>
<td><a href="#orgheader"><code>ORGHEADER</code></a></td>
<td><a href="#script"><code>SCRIPT</code></a></td>
<td><a href="#selection"><code>SELECTION</code></a></td>
</tr>
<tr>
<td><a href="#subject"><code>SUBJECT</code></a></td>
<td><a href="#text"><code>TEXT</code></a></td>
<td><a href="#time"><code>TIME</code></a></td>
</tr>
<tr>
<td><a href="#to"><code>TO</code></a></td>
<td><a href="#url"><code>URL</code></a></td>
<td><a href="#version"><code>VERSION</code></a></td>
</tr>
<tr>
<td><a href="#vfsfile"><code>VFSFILE</code></a></td>
</tr>
</table>

### `ALERT`

`[[ALERT=body]]`

Show an alert with the given body. Parsing of the template will continue without waiting for the alert to be dismissed.

<table>
<tr><td><i> body </i></td><td> [required] </td><td> The body of text that appears in the alert.</td></tr>
</table>

Examples:

`[[ALERT=Do not forget to inform our CEO. Do it NOW!]]`

***
### `ATT`

`[[ATT=type|separator]]`

Return the filename of each attachment and optional also its size.

<table>
<tr><td><i> type </i></td><td> [optional] </td><td> A type of <b>name</b> (default) just returns the name and <b>full</b> also returns the file size of each attachment. The type <b>modified</b> returns the last modified date of each attachment as unix epoch timestamp. (see #352)</td></tr>
<tr><td><i> separator </i></td><td> [optional] </td><td> If there are several attachments, this string is used for separating them. Default is ", ". Other examples are "\n" or ",\n". </td></tr>
</table>

Examples:

`[[ATT]]` `[[ATT=full]]`

***

### `ATTACHMENT`

`[[ATTACHMENT=mode|source|name]]`

Attach a file from the template's associated storage or a remote resource as an attachment.

<table>
<tr><td><i> mode </i></td><td> [required] </td><td> Sets the source mode: <b>VFS</b> (the template's associated storage) or <b>URL</b> (remote resource). VFS mode is only available for templates in a storage location, not for imported or managed templates.</td></tr>
<tr><td><i> source </i></td><td> [required] </td><td> A path in the associated storage (VFS mode) or the URL of a remote resource (URL mode). </td></tr>
<tr><td><i> name </i></td><td> [optional] </td><td> A custom filename for the attachment. Defaults to the leaf name of the source path. </td></tr>
</table>

Examples:

`[[ATTACHMENT=VFS|/quicktext/attachments/document.pdf]]` `[[ATTACHMENT=URL|https://example.com/file.zip]]`

***

### `CLIPBOARD`

`[[CLIPBOARD=type]]`

Gets the current clipboard.

<table>
<tr><td><i> type </i></td><td> optional </td><td> The type of the requested clipboard variant. Supported values are: <ul><li><b>plain</b> - Insert the plain text variant (default)</li><li><b>html</b> - Insert the html variant, even if that means to insert visible html code (for example when the template is a text template or the current composer is a plaintext composer).</li><li><b>auto</b> - Insert the html variant if possible, falls back to <b>plain</b> to prevent inserting visible html code.</li></ul></td></tr>
</table>

***

### `COUNTER`

`[[COUNTER]]`

Returns a counter that increase every time it gets inserted. Could be used to get unique numbers. It will return the same number, if used multiple times within the same template.

***

### `CURSOR`

`[[CURSOR]]`

Place the cursor at this location after inserting template.

***

### `DATE`

`[[DATE=type]]`

Gets the current date.

<table>
<tr><td><i> type </i></td><td> optional </td><td> The type may be <b>short</b> (default), <b>long</b> or <b>monthname</b>. The actually inserted value depends on the language of your OS. </td></tr>
</table>

Examples:

`[[DATE]]` `[[DATE=long]]`

***

***

### `FROM`

`[[FROM=type]]`

Gets the value from the from-field. First it tries to get the value from the address book. If that is not possible, it tries to parse the mail address.

<table>
<tr><td><i> type </i></td><td> [required] </td><td> The type may be <b>email</b>, <b>firstname</b>, <b>lastname</b>, <b>fullname</b>, <b>displayname</b>, <b>nickname</b>, ... </td></tr>
</table>

A full list of all allowed attributes can be found [here](https://searchfox.org/comm-central/rev/97fafb8294c5f9c9c65d33888a03f89a10b0b19e/mailnews/addrbook/modules/VCardUtils.jsm#310-349).

Examples:

`[[FROM=firstname]]` `[[FROM=fullname]]`

***

### `HEADER`

`[[HEADER=name|value]]`

Adds a header to the mail. Currently supported are
* to
* cc
* bcc
* reply-to

Examples:

`[[HEADER=bcc|user@inter.net]]`

***

### `IMAGE`

`[[IMAGE=mode|source|type]]`

Gets the content of an image file and places it inline into the email. Can only be used in HTML templates. Use the <a href="#attachment"><code>ATTACHMENT</code></a> tag to add an image file as an attachment.

<table>
<tr><td><i> mode </i></td><td> [required] </td><td> Sets the source mode: <b>VFS</b> (the template's associated storage) or <b>URL</b> (remote resource). VFS mode is only available for templates in a storage location, not for imported or managed templates.</td></tr>
<tr><td><i> source </i></td><td> [required] </td><td> A path in the associated storage (VFS mode) or the URL of a remote image resource (URL mode). </td></tr>
<tr><td><i> type </i></td><td> [optional] </td><td> A type of <b>tag</b> (default) provides the whole html <code>img</code> tag and <b>src</b> provides only the attribute <code>src</code> of the html <code>img</code> tag. (For example to specify the attribute <code>alt</code> with an alternative text.) </td></tr>
</table>

Examples:

`[[IMAGE=VFS|/quicktext/images/logo.png]]` `<img src="[[IMAGE=VFS|/quicktext/images/logo.png|src]]" alt="Logo">`

***

### `INPUT`

`[[INPUT=name|type|options]]`

Displays a prompt and you have to fill in or choose a value.

<table>
<tr><td><i> name</i></td><td> [required] </td><td> The name is shown in the prompt so you know what kind of value you should fill in. </td></tr>
<tr><td><i> type </i></td><td> [required] </td><td> If you choose <b>text</b> you will be prompted for the the value, if you choose <b>select</b> you can select one of the predefined options. </td></tr>
<tr><td><i> options </i></td><td> [optional] </td><td> Does not need to be set if you use type <i>text</i>. But if you use type <i>select</i> its needs to be a semicolon-separated list.</td></tr>
</table>

Examples:

`[[INPUT=Age]]` `[[INPUT=Creditcard|select|Visa;Master Card;American Express]]`

***

### `ORGATT`

`[[ORGATT=separator]]`

Gets the attachments from the mail you are answering.

<table>
<tr><td><i> separator </i></td><td> [optional] </td><td> If there are several attachments, this string is used for separating them. Default is ", ". Other examples are "\n" or ",\n". </td></tr>
</table>
Examples:

`[[ORGATT]]` `[[ORGATT=\n]]`

***

### `ORGHEADER`

`[[ORGHEADER=type|separator]]`

Gets the headers from the mail you are answering.

<table>
<tr><td><i> type </i></td><td> required </td><td> Which header you want. For example "to" or "reply-to". </td></tr>
<tr><td><i> separator </i></td><td> optional </td><td> If there are several headers of the type you chose, this string is used for separating them. Default is ", ". Other examples are "\n" or ",\n". </td></tr>
</table>

Examples:

`[[ORGHEADER=to]]` `[[ORGHEADER=received|\n\n]]`

***

### `SCRIPT`

`[[SCRIPT=name|...]]`

Runs a userscript with the specified name.

<table>
<tr><td><i> name </i></td><td> [required] </td><td> The name of any of your scripts. </td></tr>
<tr><td><i> ... </i></td><td> [optional] </td><td> Any other variable is passed to the script. </td></tr>
</table>

Examples:

`[[SCRIPT=myscript]]`
`[[SCRIPT=myscript|myvar1|myvar2]]`

***

### `SELECTION`

`[[SELECTION]]`

Gets the selected text before a template is being added (and replacing that selected text).

***

### `SUBJECT`

`[[SUBJECT]]`

Gets the subject.

***

### `TEXT`

`[[TEXT=group|name|options]]`

Inserts another template. The template is looked up in the storage location of the template being inserted first. If it is not found there, the other active storage locations are searched in the order of the storage list (v7.0.2 or later), see [Templates from other storage locations](Storage-locations#templates-from-other-storage-locations). A storage location only matches if it has a group with exactly this name which contains a template with exactly this name: a template with the same name in a different group does not match.

<table>
<tr><td><i> group </i></td><td> required </td><td> The name of the group that the text is in.</td></tr>
<tr><td><i> name </i></td><td> required </td><td> The name of the text you want to insert.</td></tr>
<tr><td><i> options</i></td><td> [optional] </td><td> Comma separated list of options (v6.*). Supported options: <ul><li>strip_html_comments - Remove HTML comments from file before inserting it</li><li>force_as_text - Insert file as plain text in HTML composer (v6.*)</li></ul></td></tr>
</table>

Examples:

`[[TEXT=mygroup|mytext]]`

***

### `TIME`

`[[TIME=type]]`

Gets the current time.

<table>
<tr><td><i> type </i></td><td> [optional] </td><td> noseconds, seconds (noseconds: 11:37. seconds: 11:37:54.)</td></tr>
</table>

Examples:

`[[TIME]]` `[[TIME=seconds]]`

***

### `TO`

`[[TO=type|separator|last separator]]`

Gets the value from the to-field.

<table>
<tr><td><i> type </i></td><td> required </td><td> email, firstname, lastname, fullname, displayname, nickname, ... </td></tr>
<tr><td><i> separator </i></td><td> optional </td><td> If there are several recipients this string is used for separating them. Default is ", ". Other examples are "\n" or ",\n". </td></tr>
<tr><td><i> last separator </i></td><td> optional </td><td> If there are several recipients this string is used to separate the last two recipients. Default is the same as <i>separator</i>. Other examples are " & " or " and ". </td></tr>
</table>

First it tries to get the values from the adressbook. If that not is possible it tries to parse the mailaddress. 

Examples:

`[[TO=firstname]]` `[[TO=fullname|,\n]]` `[[TO=firstname|, | & ]]`

***

### `URL`

`[[URL=url|data]]`

Makes a POST, GET or OPTIONS call to the specified url and insert the text that is returned.

<table>
<tr><td><i> url	</i></td><td> required </td><td> The url that you want the call to be made to. </td></tr>
<tr><td><i> data </i></td><td> optional </td><td> Specifies what values are POSTed to the url: att, clipboard, counter, date, from, orgatt, orgheader, selection, subject, time, to, version. Alternatively you can change the method by specifying <i>get</i> or <i>options</i>. </td></tr>
</table>

Examples:

`[[URL=http://example.com]]` `[[URL=http://example.com|to;from]]` 

`[[URL=http://example.com?parameter=value|get]]`

***

### `VERSION`

`[[VERSION=type]]`

Gets the version of Thunderbird you are using.

<table>
<tr><td><i> type </i></td><td> optional </td><td> full, number (full: Thunderbird 1.5.0.4. number: 1.5.0.4.
)</td></tr>
</table>

Examples:

`[[VERSION]]` `[[VERSION=number]]`

***

### `VFSFILE`

`[[VFSFILE=path|options]]`

Gets the content of a plain text file (UTF-8 encoded) from the template's associated storage and inserts it into the message body. For remote files use <a href="#url"><code>URL</code></a>. To add a file as an attachment, use the <a href="#attachment"><code>ATTACHMENT</code></a> tag. Only available for templates in a storage location, not for imported or managed templates.

<table>
<tr><td><i> path </i></td><td> [required] </td><td> A path in the template's associated storage. </td></tr>
<tr><td><i> options</i></td><td> [optional] </td><td> Comma separated list of options. Supported options: <ul><li>strip_html_comments - Remove HTML comments from file before inserting it</li><li>force_as_text - Insert file as plain text in HTML composer</li></ul></td></tr>
</table>

Examples:

`[[VFSFILE=/quicktext/files/signature.html]]` `[[VFSFILE=/quicktext/files/disclaimer.txt|force_as_text]]`