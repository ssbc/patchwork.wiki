Patchwork is a sharer and browser for the Secure Scuttlebutt mesh network.

This document serves as a toplevel guide for development.

## Todo - Overview

 - Tabs / Windowing
 - Location "Regime"
 - Context-menu "Regime"
 - Application Bundles
 - Application APIs
 - Application Permissions & Security
 - Search
 - Bitcoin Integration

## Tabs / Windowing

Should be able to navigate in tabs/windows as comfortably as on Web browsers.
Until it's decided how this will be presented, I'll refer to them as windows, but it may be a tab scheme.

Requirements:

 - Management UI for active windows
 - Hotkeys and UI elements to create new windows
 - Gestures on links to open in a new window

## Location "Regime"

All browsable locations should possess a global ID which can be copy-pasted for sharing.

Requirements:

 - IDs should include enough information for a user in a disjoint network to, within a reasonable amount of time, arrive at the same location.

## Context-menu "Regime"

Right-clicking should be context-aware and present good options.

Requirements:

 - Should work on Webviews
 - Copy/paste selected text
 - Copy/paste hovered links
 - Save as... hovered content
 - Devtools link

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
 - Discover content not locally-present on the device
 - Sort hits by social signals (stars, flags)

## Bitcoin Integration

Requirements:
 - Send money to other users
 - Integrate with other wallet software
 - Do not require a separate wallet program