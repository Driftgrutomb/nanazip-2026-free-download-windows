<p align="center"><img src="screenshots/logo.png" alt="NanaZip 2026 logo" width="96"></p>
<h1 align="center">NanaZip 2026</h1>
<p align="center">7-Zip derivative for modern Windows with a native Windows 11 context menu, dark mode, wide codec coverage and shell integration</p>
<p align="center"><b>NanaZip 2026 7.0.1935.0 — free download for Windows 10/11 (full version, offline installer, x64) · Updated December 2026</b></p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-7.0.1935.0-informational">
</p>

<p align="center"><a href="#screenshots">Screenshots</a> · <a href="#features">Features</a> · <a href="#how-to-install">How to install</a> · <a href="#requirements">Requirements</a> · <a href="#faq">FAQ</a></p>

<p align="center">
  <a href="https://software-expert.cc/download_nanazip-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

NanaZip 2026 is the current release of M2Team's 7-Zip derivative, built for Windows 10 and 11 rather than for every Windows version since XP. Version 7.0.1935.0, published on 18 December 2026, carries the 2612.1 build tag and the Apache-2.0 License, with the source on GitHub. The 7-Zip engine underneath is the familiar one: 7z, ZIP, TAR, GZ, BZ2, XZ, LZ4, LZ5, Zstandard, Brotli and ISO are handled natively, archives such as RAR, CAB, WIM and MSI open for extraction, and the command line and archive format compatibility match upstream.

What changes is the shell side. NanaZip registers a real Windows 11 top level context menu entry instead of a submenu buried under Show more options, so Extract Here, Extract files, Add to archive and Test archive sit one click away. The main window has a dark theme that follows Windows, a tabbed per-compression-method toolbar, a folder tree on the left and a details pane, and it works as a plain file manager for archives without the classic 7-Zip dialog look. Both the unpacked and the Microsoft Store editions install the same engine, and a 7-Zip compatible NanaZip.exe is included so existing scripts and shortcuts keep working. The button above leads to our own download page.

## Screenshots

![NanaZip main window in dark theme showing the contents of a Windows inbox apps folder with name, size and modified columns and the folder tree on the left](screenshots/nanazip-2026-2.png)

![Windows 11 context menu with the NanaZip section open showing Open archive, Test archive, Extract files, Extract Here and Add to archive](screenshots/nanazip-2026-1.png)

<p align="center">
  <a href="https://software-expert.cc/download_nanazip-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## Features


- **Windows 11 context menu:** A top level entry in the modern Windows 11 menu opens Extract Here, Extract files, Extract to folder, Add to archive and Test archive without expanding Show more options.
- **7-Zip compatible engine:** The core keeps 7-Zip's archive handling and command line syntax, so 7z, ZIP, TAR, GZ, BZ2, XZ, LZ4, LZ5, Zstandard, Brotli and ISO archives behave the way they always did.
- **Extraction from many formats:** RAR, CAB, WIM, MSI, DMG, VHD, VHDX, EXT and other formats can be listed and extracted, including RAR and ISO images.
- **Dark and light themes:** The main window and dialogs ship with dark and light themes that follow the Windows setting, with matching icons and toolbars.
- **Tabbed toolbar:** Add, Extract, Test, Copy, Move, Delete, Info and Properties are grouped on one row above the file list, and the folder tree can be hidden to give the list more room.
- **Hash and checksum tools:** CRC32, SHA-1, SHA-256 and other hashes can be computed for files from the window or the context menu, which makes archive checksums easy to confirm.
- **Windows 10, 11 and ARM64:** Separate builds cover x64, ARM64 and a Store package, and the same release installs on Windows 10 2004 and later as well as Windows 11.
- **Portable and scriptable:** The unpacked package runs without installation, and the included 7-Zip compatible executable keeps batch files, scheduled tasks and shell scripts working.

## What's new in 7.0.1935.0

- **Windows 11 context menu**
- **7-Zip compatible engine**
- **Extraction from many formats**
- **Dark and light themes**

## How to install

1. Press the download button on this page and save the NanaZip package for your Windows edition from the landing page.
2. Run the installer, or the Microsoft Store package, and keep the context menu component enabled when asked.
3. Right-click any archive in Explorer and pick NanaZip from the top level menu, or use Extract Here and Extract files from inside the window.
4. Launch NanaZip for a two-pane file manager view: navigate inside the archive, drag files in to add them, and use the toolbar to test or delete entries.
5. Open Settings to pick the theme, set the default extraction folder and choose whether the Windows 10 style submenu should also be registered.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows 10 version 2004 or newer, Windows 11 | Windows 11 x64 or ARM64 |
| Processor | x64 or ARM64 CPU | Modern multi-core CPU |
| Memory (RAM) | 256 MB free | 1 GB or more for large archives |
| Disk Space | About 50 MB for the application | SSD with room for extracted files |
| Display | 1024 x 768 | 1920 x 1080 or higher |
| Network | Not required; archiving and extraction run offline | Any connection for updates |

## Compatibility

- Windows 10 2004 or newer and Windows 11, with x64, ARM64 and Microsoft Store packages
- Archive formats: 7z, ZIP, TAR, GZ, BZ2, XZ, LZ4, LZ5, Zstandard, Brotli, ISO and the WIM, CAB, MSI and RAR formats for extraction
- Context menu entries appear in Windows 11 directly and in the Windows 10 submenu, both can be toggled in settings
- The included 7-Zip compatible executable accepts the usual command line switches for batch scripts
- Source code is published on GitHub by M2Team

## FAQ

<details>
<summary>Is NanaZip free?</summary>

Yes. NanaZip is free and open source, released under the Apache-2.0 License, with the source on GitHub. The Microsoft Store edition is the same engine with a Store install path. This repository documents the Windows build and does not host the official installer.

</details>

<details>
<summary>Which version is current in 2026?</summary>

Version 7.0.1935.0, published on 18 December 2026 and tagged NanaZip 7.0, version 2612.1 in the release notes.

</details>

<details>
<summary>How is NanaZip different from 7-Zip?</summary>

It uses 7-Zip's engine and archive formats but targets modern Windows: a native Windows 11 context menu entry, dark and light themes, a redesigned main window, ARM64 builds and an open source code base.

</details>

<details>
<summary>Can NanaZip extract RAR files?</summary>

Yes, RAR archives can be listed and extracted. Creating new RAR archives is not supported, since the RAR compressor is proprietary.

</details>

<details>
<summary>Does NanaZip still accept 7-Zip command line switches?</summary>

Yes. The package includes a 7-Zip compatible executable, so existing batch files and scheduled tasks that call it keep working with the same switches.

</details>

<details>
<summary>Is there a portable version?</summary>

Yes. An unpacked package is published next to the installer on the releases page, and it runs from a folder or a USB drive without installing anything.

</details>

<details>
<summary>Where can I download NanaZip 2026 for Windows 11/10?</summary>

Use the download button on this page — it opens the NanaZip 2026 7.0.1935.0 offline installer guide for Windows 10/11 (x64) with system requirements, screenshots and FAQ. Keywords: nanazip 2026 free download, nanazip 2026 download for Windows.

</details>


## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cc/download_nanazip-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>


*Search tags: nanazip 2026 · nanazip 2026 free download · nanazip 2026 full version · nanazip 2026 offline installer · nanazip 2026 windows 11 · nanazip 2026 windows 10 · nanazip 2026 setup · nanazip 2026 x64*

## Credits

This guide and its screenshots were prepared by independent maintainers. Windows is a trademark of Microsoft Corporation. All product names, logos, and brands are property of their respective owners.

## License

Released under the Apache-2.0 License. Copyright (c) 2026 Alexey Petrov.
