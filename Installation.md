# Installation Guide

Following these steps carefully will ensure the addon and its dependencies are installed correctly.

## Prerequisites

-   Blender 4.2 or newer.
-   An active internet connection (for first-time setup only).
-   Administrative privileges may be required on some systems if Blender's Python environment is write-protected.

## Installation Steps

1.  **Download the Addon:** Navigate to the **Releases** page of the main GitHub repository. Download the latest version, which will be a file named `BatchFont2Mesh.zip`. **Do not extract this file.**

2.  **Open the Blender System Console:** This step is crucial for diagnostics. Before installing, open the console from Blender's main menu: `Window -> Toggle System Console`. Keep this window visible during the installation process to monitor for progress and any potential error messages.

3.  **Install the Addon from File:**
    -   In Blender, go to `Edit -> Preferences`.
    -   Select the `Add-ons` tab on the left.
    -   Click the `Install...` button at the top of the window.
    -   Use the file browser to locate and select the `BatchFont2Mesh.zip` file you downloaded.

4.  **Enable the Addon:**
    -   After installation, the addon will appear in the list. You can find it by searching for "BatchFont2Mesh".
    -   Enable the addon by checking the box next to its name.
    -   **Monitor the System Console.** Upon first activation, the addon will attempt to install required Python packages (`pip` and `freetype-py`). You will see output in the console indicating this process. This may take a few moments.

5.  **Restart Blender (Recommended):** After the dependencies have been successfully installed, it is highly recommended to restart Blender. This ensures that Blender's Python environment fully recognizes the new modules. If you encounter a "Dependencies Missing!" error in the UI, a restart will almost always resolve the issue.

6.  **Verify Installation:** After restarting, the "Batch Font To Mesh" panel should be visible and fully functional in the 3D Viewport's sidebar (Hotkey: `N`), under the "Tool" tab.
