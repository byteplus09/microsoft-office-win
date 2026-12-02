<h1 align="center">Microsoft Office - Productivity Suite on Windows 10/11</h1>

<p align="center"><i>A document authoring, spreadsheet, and presentation suite for Windows 10 and Windows 11. The desktop build integrates with the Windows shell, filesystem, and network stack through installed applications and shared component libraries. Editions differ in licensing model, application set, and update channel.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2563eb?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Microsoft Office on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://byteplus09.github.io/microsoft-office-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

Microsoft Office is a productivity suite that provides word processing, spreadsheet analysis, presentation design, email, and note-taking applications. The Windows build installs desktop applications that run locally, open files from local or network paths, and save in the Office Open XML formats. Documents can be edited offline and synchronized when a network connection is available.

The suite integrates with Windows through shell extensions, registered file associations, and shared components such as the ribbon UI framework and the Office file validation layer. Users decide which applications to install, where to store files, and whether to sign in with a Microsoft account. The installer and the Click-to-Run update service pre-configure shared component locations, update channels, and default file associations, which users can change after installation through the application options or Windows default apps settings.

## Capabilities

* Registers file associations for .docx, .xlsx, .pptx, and the legacy binary formats so documents open from Explorer with a double-click.
* Adds a right-click context menu entry in Explorer for creating new Office documents in the current folder.
* Provides a Backstage view that connects to OneDrive, SharePoint, and local network shares for opening and saving files.
* Runs a Click-to-Run update service that downloads and applies application updates on a schedule set in the Office account settings.
* Supports Windows Information Protection and sensitivity labels applied through the document properties panel.
* Exposes the Office object model through COM so scripts and add-ins can automate document creation and editing.
* Writes crash and telemetry logs to per-user AppData directories that administrators can redirect through group policy.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 | Windows 11 23H2 or later |
| CPU | 1.6 GHz dual-core | 2.0 GHz quad-core or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | DirectX 9 with WDDM 1.0 | DirectX 12 capable |
| Storage | 4 GB free on system drive | 8 GB free on SSD |
| Display | 1280 x 768 | 1920 x 1080 or higher |

## Edition Comparison

| Edition | Applications included | Licensing | Update channel | Best for |
|---|---|---|---|---|
| Office Home & Student 2021 | Word, Excel, PowerPoint | One-time purchase, 1 PC | Security fixes only | Single machine, no recurring cost |
| Microsoft 365 Personal | Word, Excel, PowerPoint, Outlook, OneNote, Access | Subscription, 1 user, 5 devices | Monthly or semi-annual | One user across multiple devices |
| Microsoft 365 Family | Same as Personal | Subscription, up to 6 users | Monthly or semi-annual | Households sharing a subscription |
| Microsoft 365 Business Standard | Same as Personal plus Teams and Exchange | Per-user subscription | Monthly or semi-annual | Small teams needing email hosting |
| Office LTSC 2024 | Word, Excel, PowerPoint, Outlook | Volume licensing, 5-year support | Security fixes only | Regulated environments with fixed images |

Pick a one-time edition when the machine stays offline or change control forbids feature updates. Pick a subscription edition when multiple devices, cloud storage, or hosted email are part of the workflow.

## Configuration Reference

Configuration, cache, and log files live under per-user and machine-wide AppData paths.

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\Microsoft\Office\16.0\` | Per-user application settings, recent file lists, and ribbon customizations |
| `%APPDATA%\Microsoft\Templates\` | User document templates for Word, Excel, and PowerPoint |
| `%LOCALAPPDATA%\Microsoft\Office\OTele\` | Telemetry and diagnostic event logs |
| `%PROGRAMDATA%\Microsoft\ClickToRun\` | Click-to-Run update configuration and installed component manifest |
| `%APPDATA%\Microsoft\AddIns\` | User-installed COM and VSTO add-ins |
| `%LOCALAPPDATA%\Microsoft\Office\UnsavedFiles\` | AutoRecover copies of documents not yet saved |

## Everyday Usage

* Launch Word from the Start menu and open a recent document from the Backstage view.
* Right-click a folder in Explorer, choose New, then pick Excel Worksheet to create a blank workbook in place.
* Open File, then Account, then Update Options to check for Click-to-Run updates manually.
* Add a network share through File, then Open, then Browse, and pin the location to the Backstage recent list.

## FAQ

### Does the desktop build require a Microsoft account to activate?
A subscription edition requires signing in with a Microsoft account at first launch to verify the license. A one-time purchase edition accepts a product key entered during setup or through the Account page.

### Can I run the suite side by side with an older Office version?
Side-by-side installation is not supported for shared components. Installing a newer version removes or upgrades shared libraries used by prior versions, so run only one Office version per machine.

### Where does Click-to-Run download update packages?
Update packages are staged under `%PROGRAMDATA%\Microsoft\ClickToRun\PackageFiles` before installation. Administrators can point the update source to a network share through group policy.

### Does the Windows build support add-ins written for the legacy binary formats?
COM and VSTO add-ins built against the 2013 or later object model load in current versions. Add-ins compiled against older type libraries may need recompilation against the current primary interop assemblies.

## Notes

Microsoft Office, Word, Excel, PowerPoint, and related marks are trademarks of Microsoft Corporation. This page describes the Windows desktop build only. Feature availability depends on the edition, license, and update channel installed.