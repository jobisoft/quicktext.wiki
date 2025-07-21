Quicktext allows to centrally manage configurations, templates and/or scripts via managed storage. These managed properties are imported during Thunderbird startup, are marked as read-only, and cannot be changed by the user.

Note: _The old way of using the "default import" setting in the Quicktext config dialog to import templates and scripts is still supported, but only for remote `http://` or `https://` URLs. If you want to import local templates, you need to switch to managed storage._

## Configure Managed Storage for Quicktext

Create a configuration file named `{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (that UUID is the ID of the Quicktext add-on):

```
{
  "name": "{8845E3B3-E8FB-40E2-95E9-EC40294818C4}",
  "description": "Managed storage for Quicktext Thunderbird Add-on",
  "type": "storage",
  "data": {
     ...
  }
}
```

The `data` object is where to add the managed properties:

* `templates`: The `templates` object from a templates JSON export.
* `scripts`: The `scripts` array from a scripts JSON export.
* `defaultImport`: A string with one or more `http://` or `https://` URLs (separated by `;`) pointing to remote template or script JSON files.
* `menuCollapse`: A boolean to set if the Quicktext toolbar entries should collapse, if a group has only one entry.
* `popup`: A boolean to set if the Quicktext context menu in the compose window should be used.
* `keywordKey`: A string to set the keyword key. One of `Tab`, `Space`, `Enter`, `F2`, `F4`, `F5`, `F8`, `F11` or `F12`,
* `shortcutModifier`: A string to set the shortcut key. One of `control`, `alt` or `meta` (MacOS),
* `shortcutTypeAdv`: A boolean to set if the advanced shortcut mode should be enabled.

On Mac, the file has to be placed in:
* `/Library/Application Support/Mozilla/ManagedStorage/{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (global visibility)
* `~/Library/Application Support/Mozilla/ManagedStorage/{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (per-user visibility)

On Linux, the file has to be placed in:
* `/usr/lib/mozilla/managed-storage/{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (global visibility)
* `/usr/lib64/mozilla/managed-storage/{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (global visibility, alternative)
* `~/.mozilla/managed-storage/<name>.json` (per-user visibility)

On Windows, a special registry key is needed to point to the location of the file:
* `HKEY_LOCAL_MACHINE\SOFTWARE\Mozilla\ManagedStorage\{8845E3B3-E8FB-40E2-95E9-EC40294818C4}` (global visibility)
* `HKEY_CURRENT_USER\SOFTWARE\Mozilla\ManagedStorage\{8845E3B3-E8FB-40E2-95E9-EC40294818C4}` (per-user visibility)

## Example configuration on Windows

The following configuration was tested in Quicktext v6.3.10.

```
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Mozilla\ManagedStorage\{8845E3B3-E8FB-40E2-95E9-EC40294818C4}]
@="C:\\Users\\John\\Documents\\GitHub\\quicktext\\{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json"

```

<img width="1143" height="365" alt="grafik" src="https://github.com/user-attachments/assets/04751bbb-c1c8-481f-ab08-99fe7ab70d91" />


Content of `{b0392851-361d-4810-99b1-27be900158ab}.json` is

```
{
    "name": "{8845E3B3-E8FB-40E2-95E9-EC40294818C4}",
    "description": "Managed storage for Quicktext Thunderbird Add-on",
    "type": "storage",
    "data": {
        "templates": {
            "groups": [
                {
                    "name": "Imported"
                }
            ],
            "texts": [
                [
                    {
                        "name": "Imported #1",
                        "text": "Hello [[TO=firstame]],\n\n[[CURSOR]]",
                        "shortcut": "1",
                        "type": "text/html",
                        "keyword": "hi",
                        "subject": "",
                        "attachments": ""
                    }
                ]
            ]
        }
    }
}
```