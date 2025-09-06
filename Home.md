# Plugins for RetroBat – Scraper for Installed and Uninstalled Games
*(Steam, Epic, Amazon, GOG)*

---

## Prerequisites

Before using **Game Store Library Manager**, it is necessary to install:

- [Runtime .NET 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0/runtime)  
- [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/#download-section)

💡 Tip: you can create a `prereq.bat` file with the following content to automatically open the download pages:  

---

## Main Features

- **Loading Installation Files**  
  Adds the installation launchers to the RetroBat games list by store folders.  
  ⚠️ For **Steam**, you must disable RetroBat’s internal option to avoid duplicates.

- **Authentication via Integrated WebView2**  
  Generates tokens after logging into the stores.  
  - For **Steam**, it also copies the API key.  
  - Activation can be done:
    - via the **GSLM** menu at first launch
    - via the shortcut in the store folder
    - or with the command:
      ```bash
      GameStoreLibraryManager.exe -menu
      ```

###  **Prefer enabling one API generation at a time → **save → refresh RetroBat** **"But it is best to run the first API connections and scraping outside of RetroBat (launch GameStoreLibraryManager.exe after enabling an API)!"****


- **Security (recommended)**  
  Enable the **DPAPI** option to encrypt tokens and the Steam API key.  
  ➝ This limits their use to the current Windows session.  
  ℹ️ Automatic token renewal duration: **unknown**.

- **Loading Executables of Installed Games**  
  RetroBat already handles **Steam, GOG, Epic, Amazon, EA Games**.  
  - It is possible to keep both active, but there is a risk of:
    - **conflict**
    - **different names** for the same game

- **Media and Metadata Scraping**  
  - Sources: **HFSPlay** and **Steam** (Steam is preferred by default).  
  - The **first scrape** may take a long time depending on the library size.  
  - The **gamelists** are automatically populated.

---

## Additional Options

- **Auto-install / Semi-auto**  
  - Based on **UIA Automation** or **OCR + simulated clicks**  
  - Specifics:
    - **GOG** → installation requires admin mode
    - Some games install dependencies at first launch  
  - Alternative considered for GOG (tested but not implemented):
    - **GOGDL**-style method
    - Extraction with **InnoExtract**
    - Adding keys in **HKCU** (instead of HKLM) to generate `.lnk` files

- **Auto-boot After Installation**  
  - Automatically starts games after installation  
  - RetroBat already handles **Steam**  
  - The plugin manages the **other stores**  
  - **Prerequisite**: enable `localhost:1234` in RetroBat’s developer menu

- **Amazon Luna**  
  - Supported via an internal GSLM module  
  - Based on the **WebView2** engine

---
