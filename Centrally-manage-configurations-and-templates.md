This document applies to Quicktext v6.6 or later.

Quicktext allows to centrally manage configurations, templates, and scripts via **managed storage**. These managed properties are imported during Thunderbird startup, are marked as **read-only**, and cannot be modified by the user.

> **Note:**  
> Using the import option in the Quicktext manager is still supported, but only for remote URLs (`http://` or `https://`). Imports are fetched at startup and re-scanned every 6 hours.

### Quicktext Managed Storage Configuration

Create a JSON configuration file named `{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (this UUID is the ID of the Quicktext Add-on):

```json
{
  "name": "{8845E3B3-E8FB-40E2-95E9-EC40294818C4}",
  "description": "Managed storage for Quicktext Thunderbird Add-on",
  "type": "storage",
  "data": {
     ...
  }
}
```

#### Supported Managed Properties

Inside the `data` object, you can configure the following keys:

| Property           | Type      | Description |
|--------------------|-----------|-------------|
| `managedStorage`   | `object`  | Contains templates, scripts, and optional display settings for the managed storage entry. See below. |
| `managedImport`    | `array`   | A list of read-only URL imports. Each entry is an object with `name`, `url`, and optionally `icon`. |
| `menuCollapse`     | `boolean` | Collapse Quicktext toolbar entries if a group has only one entry. |
| `popup`            | `boolean` | Enable the Quicktext context menu in the compose window. |
| `keywordKey`       | `string`  | Keyword trigger key. Options: `Tab`, `Space`, `Enter`, `F2`, `F4`, `F5`, `F8`, `F11`, `F12`. |
| `shortcutModifier` | `string`  | Shortcut modifier key. Options: `control`, `alt`, or `meta` (Windows Logo key or Mac Command key). |
| `shortcutTypeAdv`  | `boolean` | Enable advanced shortcut mode (multiple digits instead of just one). |

#### The `managedStorage` Object

| Property    | Type     | Description |
|-------------|----------|-------------|
| `templates` | `object` | The templates object, containing `groups` (array of `{name}`) and `texts` (array of arrays of template objects). |
| `scripts`   | `array`  | Array of script objects, each with `name` and `script` properties. |
| `name`      | `string` | (optional) Display name for the managed storage entry. |
| `icon`      | `string` | (optional) URL of an icon to show next to the managed storage entry. |

#### The `managedImport` Array

Each entry in the `managedImport` array is an object:

| Property | Type     | Description |
|----------|----------|-------------|
| `url`    | `string` | The URL of a remote JSON file containing templates and/or scripts. |
| `name`   | `string` | (optional) Display name for this import in the Quicktext Manager. |
| `icon`   | `string` | (optional) URL of an icon to show next to this import entry. |

#### File Locations by Operating System

In order for Thunderbird to find the configuration file, it has to be placed in a specific location.

##### macOS

- `/Library/Application Support/Mozilla/ManagedStorage/{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (global)
- `~/Library/Application Support/Mozilla/ManagedStorage/{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (per-user)

##### Linux

- `/usr/lib/mozilla/managed-storage/{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (global)
- `/usr/lib64/mozilla/managed-storage/{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (global alternative)
- `~/.mozilla/managed-storage/{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json` (per-user)

##### Windows

Set a registry key to point to the file:

- `HKEY_LOCAL_MACHINE\SOFTWARE\Mozilla\ManagedStorage\{8845E3B3-E8FB-40E2-95E9-EC40294818C4}` (global)
- `HKEY_CURRENT_USER\SOFTWARE\Mozilla\ManagedStorage\{8845E3B3-E8FB-40E2-95E9-EC40294818C4}` (per-user)


### Example Configuration

The following example configures a managed storage with one template group and one template, plus a read-only URL import:

```json
{
  "name": "{8845E3B3-E8FB-40E2-95E9-EC40294818C4}",
  "description": "Managed storage for Quicktext Thunderbird Add-on",
  "type": "storage",
  "data": {
    "managedImport": [
      {
        "icon": "https://example.com/icon.png",
        "name": "Company Templates",
        "url": "https://example.com/quicktext-templates.json"
      }
    ],
    "managedStorage": {
      "name": "IT Department",
      "icon": "https://example.com/icon.png",
      "templates": {
        "groups": [
          {
            "name": "Standard Replies"
          }
        ],
        "texts": [
          [
            {
              "name": "Greeting",
              "text": "Hello [[TO=firstname]],\n\n[[CURSOR]]",
              "shortcut": "1",
              "type": "text/html",
              "keyword": "hi",
              "subject": ""
            }
          ]
        ]
      },
      "scripts": []
    }
  }
}
```

#### Windows Registry

On Windows, set a registry key pointing to the JSON file:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Mozilla\ManagedStorage\{8845E3B3-E8FB-40E2-95E9-EC40294818C4}]
@="C:\\ProgramData\\Quicktext\\{8845E3B3-E8FB-40E2-95E9-EC40294818C4}.json"
```
