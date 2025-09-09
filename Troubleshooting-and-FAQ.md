# Troubleshooting and FAQ

This page lists solutions to common issues and known limitations in the current version of the BatchFont2Mesh (BF2M) addon.

### The Golden Rule of Debugging

The **Blender System Console** (`Window -> Toggle System Console`) is your most important tool. Nearly all critical errors and status updates from the addon are printed here. If you encounter an issue, this should be the first place you look for information.

---

### Common Issues

**Q: The addon fails to enable, showing a `RuntimeError` in the console.**
-   **A:** This can happen if a previous installation attempt failed partway. The most reliable solution is to restart Blender. If the problem persists, manually locate Blender's addon directory and delete the `BatchFont2Mesh` folder, then restart Blender and try the installation again.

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

**Q: The generated meshes have strange artifacts or broken geometry.**
-   **A:** This can sometimes happen with very complex or poorly designed fonts.
    -   Try adjusting the `Bevel Depth`. A large bevel on a font with fine details can cause self-intersection.
    -   Ensure the `Remove Doubles` option is checked, as it can help clean up minor issues.

---

### Known Issues & Work-In-Progress Features

**Q: Why don't any of the Post-Processing options (Mark Sharp, Vertex Groups, etc.) work?**
-   **A:** This is a known issue. The entire suite of post-processing toggles (`Mark Sharp`, `Vertex Groups`, `Multi-Material`, and `Vertex Colors`) are currently placeholders in the UI for features that are still in development. They do not have any effect on the final generated meshes yet. This also means the `Bevel Material` slot is not currently functional.

**Q: The `Translation` and `Rotation` properties don't update the live preview. Is this a bug?**
-   **A:** Yes, this is a known limitation. The live preview object's transforms are set when it is first created but do not currently update in real-time like the geometry settings do. The transform values you set *will* be correctly applied to the final meshes when you click `Generate Meshes`.

**Q: The `Merge Distance` value is cut off in the UI.**
-   **A:** This is a minor visual glitch in the UI. While the number is truncated, the property is still functioning correctly. The default value is set to `0.0001`.
