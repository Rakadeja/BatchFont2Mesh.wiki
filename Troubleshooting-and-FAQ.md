# Troubleshooting and FAQ

This page lists solutions to common issues and known limitations in the current version of the BatchFont2Mesh (BF2M) addon.

### The Golden Rule of Debugging

The **Blender System Console** (`Window -> Toggle System Console`) is your most important tool. Nearly all critical errors and status updates from the addon are printed here. If you encounter an issue, this should be the first place you look for information.

---

### Common Issues

**Q: The addon fails to enable, showing a `RuntimeError` in the console.**
-   **A:** This can happen if a previous installation attempt failed partway. The most reliable solution is to restart Blender. If the problem persists, manually locate Blender's addon directory, delete the `BatchFont2Mesh` folder, then restart Blender and try the installation again.

**Q: The addon panel shows a "Dependencies Missing!" error.**
-   **A:** This is the most common issue for first-time users. It means the required `freetype-py` library could not be installed. Follow these steps:
    1.  Ensure you have an active internet connection. The installation happens in the background and requires access to the Python Package Index (PyPI).
    2.  Check the System Console for specific error messages. It may indicate a `pip` or permissions error.
    3.  **Restart Blender.** This is the most common solution. Blender often needs to be restarted to recognize newly installed Python modules.

**Q: I clicked "Prepare Font" and got an error in the UI and console.**
-   **A:** This typically means there is an issue with the font file itself.
    -   Verify that the file path is correct and that the file is not corrupted. Try opening the font on your operating system to ensure it is valid.
    -   Ensure you have the necessary file permissions to read the font file.
    -   The System Console will contain the specific error message, which can provide more details.

**Q: The "Generate Meshes" button is greyed out.**
-   **A:** This is by design. The `Generate Meshes` operator is only available after you have successfully loaded a font using the `Prepare Font` button.

---

### Known Issues & Work-In-Progress Features

This is a list of known bugs and features that are present in the UI but are not yet fully functional. You can track the progress of these issues on our GitHub issue tracker.

-   **Post-Processing Options are Not Implemented:** The entire suite of post-processing toggles (`Mark Sharp`, `Vertex Groups`, `Multi-Material`, and `Vertex Colors`) are currently placeholders and do not have any effect on the final generated meshes. This also means the `Bevel Material` slot is not currently functional.
    -   **Track this issue: [#1](https://github.com/Rakadeja/BatchFont2Mesh/issues/1)**

-   **Live Transform Preview is Unintuitive:** The live preview object's transforms do not update in a clear or predictable way when using the `Translation` and `Rotation` properties. The final transforms *are* applied correctly during generation.
    -   **Track this issue: [#4](https://github.com/Rakadeja/BatchFont2Mesh/issues/4)**

-   **Geometric Artifacts with Certain Fonts:** Some font files can produce severe visual artifacts (like sharp spikes) on beveled edges. This appears to be an issue with how Blender interprets malformed font data, and is currently under investigation. An example of a problematic font is provided below.
    -   **Track this issue: [#7](https://github.com/Rakadeja/BatchFont2Mesh/issues/7)**
    -   **Example File:** [bf2m_lithograph_artefact_issue.zip](https://github.com/user-attachments/files/22245482/bf2m_lithograph_artefact_issue.zip)

-   **Minor UI Glitches:**
    -   The `Merge Distance` value is visually truncated in the UI, but it functions correctly with its default value of `0.0001`.