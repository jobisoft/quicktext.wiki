### Installation

1. Open Thunderbird and choose _Add-ons_ -> _Add-ons_ from the Thunderbird application menu. Enter "Quicktext" into the search field and install it from the results list. You may also [download](https://addons.mozilla.org/thunderbird/addon/quicktext/) and install Quicktext manually.

2. Restart Thunderbird to finish the installation. 

### Configuration

3. Now you need to setup Quicktext to be able to use it: Open the Quicktext settings window by clciking on the Quickttext Icon in the main Thunderbird window or in the message compose window:

<center>
![](https://raw.githubusercontent.com/jobisoft/quicktext/TB78/screenshoots/quicktext-settings.png)
</center>

4. Navigate to the page _Templates_ and create your first template by creating a group and a template in it.

<table>
<tr><td><i> name of group </i></td><td> Greetings </td></tr>
<tr><td><i> name of template </i></td><td> Informal </td></tr>
<tr><td><i> content </i></td><td> <pre><code>Hi [[TO=firstname]],<br>
<br>
[[SELECTION]][[CURSOR]]<br>
<br>
Kind regards<br>
[[FROM=fullname]]</code></pre> </td></tr>
</table>

### Usage

5. Open a new compose window, select your _John Doe_ identity, add _Jane Doe_ as a recipient and choose _Greetings_ -> _Informal_ from the Quicktext menu below the formatting toolbar. At the current cursor location in the message pane the following text should appear:

```
Hi Jane,



Kind regards
John Doe
```