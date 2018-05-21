Required tools:
- Slicer + SlicerDMRI extension with [TractographyExportPLY](https://github.com/SlicerDMRI/SlicerDMRI/tree/master/Modules/Scripted/TractographyExportPLY) module.
- [MeshLab](http://www.meshlab.net/)
- [Blender](https://www.blender.org/)

---

1) Load tractography FiberBundle models in to Slicer, then export desired models using TractographyExportPLY

    `Modules` menu -> `Diffusion` -> `Import and Export` -> `Export tractography to PLY (mesh)`

2) Combine models to single file using MeshLab

    a) Import models into MeshLab
    - `File` menu -> `Import Mesh`
    - hold shift key to select all .ply files, then click `Open`.
    
    b) Flatten layers
    - `Filters` menu -> `Mesh Layer` -> `Flatten Visible Layers`
    - In the merge menu, un-select `Merge Duplicate Vertices`, then click `Apply`.
    - this will produce another mesh entry in the project called "Merged Mesh"
    
    c) Export
    - Click to select "Merged Mesh" in the project list
    - Go to `File` menu -> `Export Mesh As`
    - Select `Stanford Polygon File Format (*.ply)`
    - Select output filename, and click `Save`

3) Import to Blender

    - `File` menu -> `Import` -> `Stanford (.ply)`, then select the exported file from step 2.
    - to view the colors, change to Vertex Paint mode ([link to Blender manual with screenshots](https://docs.blender.org/manual/en/dev/sculpt_paint/painting/vertex_paint/introduction.html))