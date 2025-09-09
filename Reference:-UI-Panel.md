# UI Panel Reference

This page provides a detailed description of every element in the BatchFont2Mesh (BF2M) user interface.


## 1. Font Input
<img width="293" height="427" alt="image" src="https://github.com/user-attachments/assets/bb699816-0a7f-4ebc-b625-7aafb2ffe3b5" />

-   **Font File:** A file path property used to select the `.ttf` or `.otf` font file you wish to process.
-   **Prepare Font:** This operator initiates the workflow. It loads the selected font, creates the collection structure, and generates the live preview object.


### Status Display
<img width="399" height="170" alt="image" src="https://github.com/user-attachments/assets/d3b4c1f5-5443-47af-8fd4-ac4899736f82" />

This is a non-interactive area that provides real-time feedback on the addon's state, reporting success, errors, or the number of glyphs found in a loaded font.

## 2. Live Preview Options
<img width="384" height="228" alt="blender_Xiobd0iOgN" src="https://github.com/user-attachments/assets/c6106e82-c614-4329-a98f-a0d1d54856ff" />

*(This section is only visible after a font has been successfully prepared.)*
-   **Preview All Glyphs:** A checkbox that toggles the text of the preview object. When enabled, it displays every character from the font file arranged in a grid. When disabled, it shows the simple text "Preview".
-   **Grid Width:** An integer property that controls the number of characters per line in the grid preview. This is only visible when `Preview All Glyphs` is enabled.


### Live Tweaking
<img width="372" height="468" alt="blender_d2snNpooc2" src="https://github.com/user-attachments/assets/1c5a676c-9f51-402f-b7df-124f3ace1640" />

*(This section is only visible after a font has been successfully prepared.)*

### Materials (WIP)
<img width="379" height="163" alt="image" src="https://github.com/user-attachments/assets/b6406b48-103d-43ae-a7c9-f88c273109f0" />

-   **Base Material:** A material slot for the main body of the text meshes.
-   **Bevel Material:** A material slot for the beveled faces. This is only used if the `Multi-Material` post-processing option is enabled.
>The `Multi-Material` feature isn't quite working yet.

### Text Geometry
![blender_bDZEegi6pQ](https://github.com/user-attachments/assets/6a53f548-e6f7-45fe-bee0-c9c4e91b693d)

-   **Character Size:** Controls the overall scale of the text objects.
-   **Extrude:** Sets the depth or thickness of the 3D text.
-   **Bevel Depth:** Controls the size of the bevel effect on the text edges.
-   **Bevel Resolution:** Determines the smoothness (number of segments) of the bevel curve.

### Transforms
![blender_zaAw5m9GCu](https://github.com/user-attachments/assets/99dc57e1-35c2-4fcd-a4e6-426fc1620b79)

-   **Translation:** An X, Y, Z offset applied to every generated mesh.
-   **Rotation:** An X, Y, Z Euler rotation (in degrees) applied to every generated mesh.
>Previewing the transforms is kind of wonky, TBD.

## 3. Post-Processing Options
<img width="372" height="115" alt="image" src="https://github.com/user-attachments/assets/2c158aba-245e-47e1-b48e-49eb63aa2703" />

These toggles control additional operations performed on the mesh geometry after it has been converted from a text object.
-   **Mark Sharp:** Marks the edges between the main faces and the beveled faces as "Sharp," which can be used to create clean, hard edges with an "Auto Smooth" shading setting.
>Not working.
-   **Vertex Groups:** Creates two vertex groups on each mesh: "Inner" (for the front and back faces) and "Bevel" (for the beveled edge faces).
>Definitely not working yet.
-   **Multi-Material:** Assigns the `Bevel Material` to the beveled faces (Material Slot 2).
>Doesn't work yet.
-   **Vertex Colors:** Creates a vertex color attribute named "BF2M_Colors" and colors the beveled faces red and the inner faces blue.
>Also not working yet.

### Mesh Cleanup
![blender_H39o2UsAO5](https://github.com/user-attachments/assets/a1900773-a8ec-4b66-ab13-079c08ff78b2)

-   **Remove Doubles:** Enables a "Merge by Distance" operation on the final mesh to clean up any overlapping vertices.
-   **Merge Distance:** Sets the distance threshold for the merge operation.
>The **Merge Distance** value is truncated on the UI, but its default value is `0.0001`!


## 4. Final Generation
<img width="375" height="77" alt="image" src="https://github.com/user-attachments/assets/5eb3077d-2085-4675-aeb5-62dda1529069" />

-   **Generate Meshes:** This operator executes the main batch-generation process, creating all character meshes based on the current settings. This button is disabled until a font has been prepared.
