# Quick Start Guide

This guide will walk you through the primary workflow of the BatchFont2Mesh (BF2M) addon, from loading a font to generating meshes.

## The Core Workflow

The addon operates on a simple three-step process: **Prepare, Tweak, and Generate.**

### Step 1: Prepare the Workspace

The first step is to load your chosen font file and create the necessary environment for the addon to work in.

1.  **Select a Font:** In the BF2M panel, under "1. Font Input", click the folder icon next to the `Font File` property. Select a valid `.ttf` or `.otf` font file from your system.
2.  **Prepare Font:** Click the `Prepare Font` button.

The addon will now perform several actions:
-   It loads and analyzes the font file, reporting the number of found characters (glyphs) in the Status area.
-   It creates a new collection structure in the Outliner (e.g., `[BF2M] MyFont`) containing `Unprocessed` and `Processed` sub-collections.
-   It generates a live `Preview` text object in the viewport, which will be used for real-time feedback.
-   The rest of the addon's UI will become available.

### Step 2: Configure Settings (Live Tweaking)

This step allows you to visually define how your final character meshes will look. All changes made in the UI will be instantly reflected on the `Preview` object.

1.  **Preview Options:** Optionally, check `Preview All Glyphs` to see the entire character set laid out in a grid.
2.  **Assign Materials:** Select a `Base Material` and, if desired, a `Bevel Material`.
3.  **Adjust Geometry:** Use the sliders under `Text Geometry` to control the `Character Size`, `Extrude` depth, and `Bevel` properties.
4.  **Set Transforms:** Define a universal `Translation` and `Rotation` that will be applied to every character mesh upon generation.
5.  **Select Post-Processing:** Enable your desired combination of post-processing options, such as `Mark Sharp` or creating `Vertex Groups`.

### Step 3: Generate Meshes

Once the `Preview` object is configured to your satisfaction, you can begin the final batch process.

1.  **Click Generate Meshes:** This will execute the main generation operator.
2.  **Monitor Progress:** A progress bar will appear in the Blender status bar at the bottom of the window.
3.  **Review Results:** The addon will create an individual mesh object for each character in the font, apply all of your configured settings, and place the final objects into the `Processed` sub-collection.

When the process is complete, the `Preview` object is removed, and the addon state is reset, ready for another operation.
