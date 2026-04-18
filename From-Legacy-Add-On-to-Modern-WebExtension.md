Quicktext has been a reliable companion for Thunderbird users for over 20 years, providing a powerful tool to enhance the email experience. Over the past years, Quicktext has undergone a complete transformation from a legacy Add-on into a modern WebExtension.

## The WebExtension Transition

In the past, Add-ons operated with full system privileges, giving them almost limitless functionality. With the introduction of WebExtensions, this model shifted: Add-ons now run in a sandboxed environment with explicit permissions, providing users with greater transparency and security. WebExtensions also ensure compatibility with future Thunderbird updates without requiring constant maintenance for each new release.

When Firefox moved to WebExtensions, it discontinued support for legacy Add-ons, retiring many beloved extensions. The Thunderbird team chose a different path: they continued to allow legacy extensions, but users are prompted to grant "full-access" permission before installation.

## The Milestone Plan

Quicktext's transition was carried out over four milestones.

### Milestone 1 - Parser Rewrite

Roughly 80% of Quicktext's parser code was rewritten to use WebExtension APIs. Legacy XML configuration files from the user's disk (`templates.xml` and `scripts.xml`) were migrated to the WebExtension local storage. The Add-on still supports importing legacy XML files, but the data is now saved as JSON and exporting templates and scripts will always create JSON files.

### Milestone 2 - Script Engine Update

The script engine was redesigned to work within the WebExtension security model. Two approaches were introduced:

- **Internal scripts** - evaluated in the compose window context. These work as long as Thunderbird supports Manifest V2, but will not be available under Manifest V3.
- **External scripts** - hosted and executed by separate script provider Add-ons (e.g., the [Quicktext Community Scripts Add-on](https://addons.thunderbird.net/addon/quicktext-community-scripts/)). These communicate with Quicktext via runtime messaging and are fully compatible with Manifest V3.

The old script APIs (`this.mWindow`, `this.mVariables`, `this.mQuicktext`) were replaced by a modern callback API (`this.quicktext.getTag()`, `this.quicktext.processTag()`).

### Milestone 3 - Manager UI Rewrite

The Quicktext Manager - previously built using XUL (Thunderbird's legacy UI toolkit) - was completely rewritten in HTML/CSS/JS. The Quicktext toolbar in the compose window also relied on XUL and currently cannot be re-created using the WebExtension technology. It was therefore moved into a separate **legacy companion Add-on** that injects the toolbar via an Experiment API. It is no longer part of the main Add-on, so users are only forced to give the full-access permission, if they manually install the companion Add-on. The companion Add-on can be obtained from the [release page](https://github.com/jobisoft/quicktext/releases).

### Milestone 4 - File System Independence

The final and most complex milestone. Quicktext previously accessed the user's local filesystem directly for templates, attachments, images, and configuration files. This was replaced by the [VFS-Toolkit](https://github.com/thunderbird/webext-support/tree/master/modules/vfs-toolkit), a provider-based virtual file system framework:

- **Template and script storage** moved from the local filesystem into an internal WebExtension storage (OPFS), with support for additional backends like WebDAV or the user's home folder via provider Add-ons.
- **Attachments and images** referenced in templates were migrated from local file paths to VFS storage paths, with a Migration Wizard guiding users through the process.

## Current Status

With Milestone 4 complete, Quicktext is on its way to become a pure WebExtension, no longer requiring the "full-access" permission for its core functionality and not needing updates for new Thunderbird versions (unless new features are added).

The only remaining use of legacy Experiment APIs is the **Migration Wizard**, which needs `FileSystemAccess.readBinaryFile` to copy the user's local files into the VFS storage during the one-time migration. Once a user has completed the migration, these legacy APIs are no longer exercised. They will be removed in a future release once the migration period has passed.
