### Installation

1. Open Thunderbird and choose _Add-ons_ -> _Add-ons_ from the Thunderbird application menu. Enter "Quicktext" into the search field and install it from the results list. You may also [download](https://addons.thunderbird.net/addon/quicktext/) and install Quicktext manually.

### Configuration

2. Now you need to set up Quicktext to be able to use it: Open the _Quicktext Manager_ by clicking on the Quicktext Icon in the main Thunderbird window or in the message compose window:

<p align="center">
  <img width="386" height="190" alt="image" src="https://github.com/user-attachments/assets/145e81ef-9a74-4533-ae62-9cd04129efd2" />
</p>

3. Navigate to the page _Templates_ and create a group and a template

<p align="center">
  <img width="800" height="650" alt="greetings-informal-template" src="https://github.com/user-attachments/assets/ee9e983d-c21e-4c53-ac9e-f1fc7fdcc769" />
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

4. Open a new compose window, select your _John Doe_ identity, add _Jane Doe_ as a recipient and choose _Greetings_ -> _Informal_ from the compose context menu: 

<p align="center">
  <img width="711" height="552" alt="usage-menu" src="https://github.com/user-attachments/assets/31a41d79-0b89-46a0-a801-339a1b5b6802" />
</p>

At the current cursor location in the message pane the following text should appear:

```
Hi Jane,

|

Kind regards
John Doe
```

Alternatively, the template can be inserted by using the defined shortcut `Alt + 1` or by typing the keyword `gr` followed by the keyword activator (which is Tab by default but can be changed in the general Quicktext settings.)