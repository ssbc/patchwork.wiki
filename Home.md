Patchwork is a sharer and browser for the Secure Scuttlebutt mesh network.

This document is a planfile for current/future development.

## Windowing (Tabs)

Requirements:

 - Management UI for active windows
 - Hotkeys and UI elements to create new windows
 - Gestures on links to open in a new window

## Location (IDs)

All browsable locations should possess a global ID which can be copy-pasted for sharing.

Requirements:

 - IDs should include enough information for any user to retrieve the data in a timely fashion.

## Keyboard Shortcuts

Requirements:

 - Add keyboard shortcuts for all common actions
 - User-configurable
 - Keymapping configs should be shareable as a file

## Detailed Error Modals

Requirements:

 - Clear error messages
 - Expandable stack trace (click a button to show, collapsed by default)
 - A link out to one (or more) help resources. (Might be a good idea to create identifiers for each error condition, and for this link to point to a forum that searchers for that identifier.)

## Context-menu

Right-clicking should be context-aware and present good options.

Requirements:

 - Should work on Webviews
 - "Copy/paste" selected text
 - "Copy/paste" hovered embeds/links
 - "Save as..." hovered pages/embeds/links
 - "Open in new window" hovered pages/embeds/links
 - "Devtools"

## Application Bundles

Discussed in https://github.com/ssbc/patchwork-ui/issues/401.

Requirements:
 - A global location scheme for the package, which maps to the most recent known (or "accepted") version.
 - A global location scheme for individual version of the package.
 - Support for multiple package versions, by multiple different authors.
 - Development flow for creating local copies (or new bundles), testing, managing metadata, and publishing.
 - Dummy/debug users for testing applications without publishing garbage (or sensitive data).

## Application APIs

*todo*

## Application Security & Permissions

Requirements:
 - A security domain scheme for assigning permissions. (That is, when permissions are granted, are they granted to the package's ID, or the specific verion's ID?) Should take authorship and version into account.
 - Review all operations by the application.
 - Audit mode: review *and approve-first* all operations by the application.

## Search

Requirements:
 - Integrate into chrome
 - Search content on the device
 - Provide discovery for content not on the device
 - Sort by social signals (stars, flags)

## Bitcoin Integration

Requirements:
 - Send money to other users
 - Integrate with other wallet software
 - Do not require a separate wallet program