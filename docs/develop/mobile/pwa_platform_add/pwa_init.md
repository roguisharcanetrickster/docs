---
parent: Mobile
title: add the PWA to a local env 
description: develop on PWA platform in your local Dev environment
category: mobile
---
# Overview

#### **Prerequisites**
*   Node.js and npm installed on your machine.
*   The main repository cloned.
We are assuming you already have a working appbuilder install!

This repo will already be in this directory: `ab/develop/web`
https://github.com/CruGlobal/ab_service_web

You may need to clone this Repo: `ab/develop/appbuilder_platform_pwa`
https://github.com/CruGlobal/appbuilder_platform_pwa


## **PWA Build Setup Guide**
The build process compiles source code from multiple directories into `web` .

#### **Initial Setup & Installation**
```
cd develop
git clone git@github.com:CruGlobal/appbuilder_platform_pwa.git
cd appbuilder_platform_pwa
```


**Install Dependencies and Initialize Submodules:**
    The project relies on Git submodules. 
    Run this command in `ab/develop/appbuilder_platform_pwa` to install npm packages and pull down the necessary submodule code.
```
npm install && git submodule update --init --recursive
```

#### **Building for Development**

The primary command for development is `npm run watch`. It starts a process that watches for file changes and rebuilds the project automatically.

1.  **Start the Watch Process:**
    From the `/developer/appbuilder_platform_pwa` directory, run:
```
npm run watch
```
    *   **Expected Behavior:** This process will generate and update files in the `ab/develop/web` directory.
    *   **Source Directories:** The `web` folder is built from a combination of:
        *   `platform_web`
        *   `plugins/designer`
        *   `appbuilder_platform_pwa` (this directory)

#### **Troubleshooting Common Build Issues**

If the `watch` command isn't working correctly or files are missing, follow these steps.

##### **Issue: Missing or Stale Files in `ab/develop/web/assets/mobile/`**

A common problem is outdated or corrupted files in the mobile assets folder.

1.  **Stop** any running `watch` process (`Ctrl+C`).
2.  **Delete the contents** of the mobile assets directory:
    ```bash
    # From the project root, or use the full path
    rm -r ../web/assets/mobile/*
    ```
3.  **Re-run the watch process** to regenerate the correct files:
    ```bash
    cd /developer/appbuilder_platform_pwa
    npm run watch
    ```

##### **Issue: General Build Problems**

If the project is in an inconsistent state, run these commands to reset and update the build:

1.  **Run the build update script:** This often ensures all dependencies and generated code are correct.
    ```bash
    npm run build:update
    ```
2.  **Run post-install scripts:** This can reconfigure modules based on the current environment.
    ```bash
    npm run postinstall
    ```
3.  **Finally, restart the watch process:**
    ```bash
    npm run watch
    ```

#### **Summary of Key Commands**
```bash
# 1. First-time setup
npm install && git submodule update --init --recursive

# 2. Navigate to the correct directory
cd /developer/appbuilder_platform_pwa

# 3. Build and watch for changes (primary dev command)
npm run watch

# 4. Troubleshooting: Clean and rebuild
rm -rf ../web/assets/mobile/* && npm run watch

# 5. Troubleshooting: Update build
npm run build:update
npm run postinstall
```

Your install is not working if you see this
![not_working](../not_working.png "not working")
Your install is working if you see this
![working](../working.png "working")