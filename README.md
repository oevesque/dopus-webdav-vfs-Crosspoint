# Directory Opus WebDAV VFS Plugin

> **Seamlessly integrate WebDAV storage into your native file manager.** 
> A high-performance Virtual File System (VFS) plugin for Directory Opus, providing native support for WebDAV. 

🔥 **Supported Protocols:**
Works out-of-the-box with **standard WebDAV, Nextcloud, OwnCloud, Synology NAS, AList**, and any other storage system supporting the WebDAV protocol. 

**This fork was created to enable specific handling of the WEBDAV protocol for the [Crosspointreader](https://crosspointreader.com/) (version 2).**

## Features

- **Native Remote Browsing**: Navigate through your WebDAV shares natively using the standard Directory Opus lister. 
- **Secure Connections**: Full support for both `dav://` (HTTP) and `davs://` (HTTPS) protocols. 
- **Full File Management**: Supports standard file operations including listing, copying, moving, renaming, and deleting. 
- **Integrated Authentication**: Features an internal credential cache and supports standard URL-embedded credentials.

## Installation
1. Copy the compiled DOpusWebDAV.dll to your Directory Opus VFSPlugins directory. C:\Program Files\GPSoftware\Directory Opus\VFSPlugins  
2. Restart Directory Opus.

option: If you don't trust the compiled dll, you can make you own with the command "cl.exe  /MT /O2 /EHsc /utf-8 /LD DOpusWebDAV.cpp pugixml.cpp WebDAVClient.cpp /link /DEF:DOpusWebDAV.def /OUT:DOpusWebDAV.dll"

##  Usage

Put your XTEink with CrosspoinReader in connectivity mode (the screen with the QRcode)

Access your WebDAV servers directly from the Directory Opus location bar:

- `davs://user:password@domain.com:8443/path`
- `dav://domain.com/path`
- `dav://192.168.1.8`

the Crosspointreader doesn't handle password, juste type A/A when asked!


---
*Disclaimer: This is a third-party plugin and is not officially affiliated with GP Software.*
This Fork was made with the assistance of Claude 5.5
