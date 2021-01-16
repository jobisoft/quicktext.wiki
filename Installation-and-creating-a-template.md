### Installation

1. Open Thunderbird and choose _Add-ons_ -> _Add-ons_ from the Thunderbird application menu. Enter "Quicktext" into the search field and install it from the results list. You may also [download](https://addons.mozilla.org/thunderbird/addon/quicktext/) and install Quicktext manually.

2. Restart Thunderbird to finish the installation. 

### Configuration

3. Now you need to set up Quicktext to be able to use it: Open the _Quicktext Settings Window_ by clicking on the Quicktext Icon in the main Thunderbird window or in the message compose window:

<p align="center">
 <img src="https://raw.githubusercontent.com/jobisoft/quicktext/TB78/screenshoots/quicktext-settings.png">
</p>

4. Navigate to the page _Templates_ and create a group and a template

<p align="center">
 <img src="https://raw.githubusercontent.com/jobisoft/quicktext/TB78/screenshoots/settings.png">
</p>

A simple template could look like this. It will add the basic email content and move the cursor to the position defined by the `CURSOR` variable:

<pre><code>Hi [[TO=firstname]],<br>
<br>
[[CURSOR]]<br>
<br>
Kind regards<br>
[[FROM=fullname]]</code></pre>

As seen in the screenshot, the template was also given the keyword `gr` and a shortcut `Alt + 1`.

### Usage

5. Open a new compose window, select your _John Doe_ identity, add _Jane Doe_ as a recipient and choose _Greetings_ -> _Informal_ from the Quicktext menu below the formatting toolbar. 

<p align="center">
 <img src="https://raw.githubusercontent.com/jobisoft/quicktext/TB78/screenshoots/usage.PNG">
</p>

At the current cursor location in the message pane the following text should appear:

```
Hi Jane,

|

Kind regards
John Doe
```

Alternatively, the template can be inserted by using the defined shortcut `Alt + 1` or by typing the keyword `gr` followed by the keyword activator (which is Tab by default but can be changed in the general Quicktext settings.)