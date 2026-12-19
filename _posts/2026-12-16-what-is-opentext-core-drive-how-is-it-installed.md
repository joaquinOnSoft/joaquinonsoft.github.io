---
title: "What is OpenText Core Drive? How is it installed?"
header:
  image: /images/2026-12-16-what-is-opentext-core-drive-how-is-it-installed/core-drive-desktop-sync-disabled.png
  teaser: /images/2026-12-16-what-is-opentext-core-drive-how-is-it-installed/core-drive-desktop-sync-disabled.png
  og_image: /images/2026-12-16-what-is-opentext-core-drive-how-is-it-installed/core-drive-desktop-sync-disabled.png
tags:
  - OpenText
  - OpenText Core Drive
last_modified_at: 2026-12-16T08:34:18-04:00
---

**Opentext Core Drive** is a desktop synchronization tool that allows users to synchronize 
files and folders between OpenText Core Content Management and their computer. 
In this way, you can work with synchronized files and folders directly from the desktop 
and automatically save changes to OpenText Core Content Management.

## Where can I get it?

The Core Drive installation file can be downloaded from [OpenText My Support](https://support.opentext.com), and the download link is also available in the OpenText [Core Content Management Release Notes](https://support.opentext.com/csm?id=kb_article_view&sys_kb_id=4b846fd9f9bfc710871e0c9d35d02157).

> **TIP**: Navigate to `Products > Software downloads` and search for *coredrive.msi*.

![My Support portal - Opentext Core Drive installer](/images/2026-12-16-what-is-opentext-core-drive-how-is-it-installed/my-support-portal-core-drive.png)

## How is it installed?

To install and configure the Core Drive software on a Microsoft Windows client computer, you must follow these steps:

1. **Installation:** Run the downloaded installation file. Once the process is complete, the application will be available at the path `<drive>\Program Files (x86)\OpenText Core Drive`.

![Opentext Core Drive installer](/images/2026-12-16-what-is-opentext-core-drive-how-is-it-installed/opentext-core-drive-machine-msi.png)

2. **Configuration:**
   - Open Windows Notepad as administrator.
   - Open the `.env` file located in the folder `<drive>\Program Files (x86)\OpenText Core Drive\app-<version>\resources`.
   - Edit the `SYNC_URL` parameter to specify the synchronization API URL corresponding to the format of your tenant URL in OpenText Cloud Platform.
   - Specify your subscription name in the `SUBSCRIPTION` setting (you can find this name on the application overview page in OpenText Admin Center).
   - Remove the hash symbols (#) from the `SYNC_URL` and `SUBSCRIPTION` lines you edited and save the changes.
   
```properties 
HOST="http://127.0.0.1"
PORT="61617"
CALLBACK_PATH="api/v1/otdscallback"
# SYNC_URL="https://ccsn-sync-api.ca.opentext.com"
SYNC_URL="https://ccsn-sync-api.us.opentext.com"
SUBSCRIPTION=sync-notifications
TIMEOUT=60000
LOG_FILE="otcorecontent.log"
MAX_LOG_SIZE="10485760"
MAX_LOG_FILES="5"
LOG_LEVEL="info"
```   

Additionally, for users to be able to synchronize content, the administrator must first enable 
Core Drive synchronization in the OpenText Core Content Management administration by going to **General settings > Core Drive**, 
selecting the **Enable Core Drive** checkbox, and saving the changes.

![Enable Core Drive](/images/2026-12-16-what-is-opentext-core-drive-how-is-it-installed/enable-core-drive.png)

## Settings

To launch Opentext Core Drive you must browse to `<drive>\Program Files (x86)\OpenText Core Drive` and execute **CoreDrive.exe**.

By default desktop sync is disabled.

![Desktop sync disabled](/images/2026-12-16-what-is-opentext-core-drive-how-is-it-installed/core-drive-desktop-sync-disabled.png)

Just click on `Settings` button and check `Enable desktop sync`

![Desktop sync enabled](/images/2026-12-16-what-is-opentext-core-drive-how-is-it-installed/core-drive-enable-desktop-sync.png)