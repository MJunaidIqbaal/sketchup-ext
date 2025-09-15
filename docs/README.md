# SketchUp Extensions

A helpful Open-Source Ext. for SketchUp

- [Hide Back Faces](https://extensions.sketchup.com/extension/8ad8e708-fb59-4369-90a8-c3e847764b12/Hide%20Back%20Faces) (back-face culling)
- State Machines
- Exact Measurement >> Windows only
- Fly Tool >> Windows only
  
## Hide Back Faces

<img src="screenshot.png" width="495">

This extension adds a toggle under the Extensions menu to hide the back sides of faces, also known as back-face culling. As you orbit or pan around the model, hidden faces update automatically. This is useful for working with interior spaces or previewing how models will appear in game engines that use single-sided polygons.

Hide Back Faces applies only to untagged faces (Layer 0) and does not affect groups or components unless you edit them. Selected faces remain visible. The extension works by moving hidden faces to a separate, hidden tag, and they refresh when you move the camera or change your selection. If they get out of sync while using other tools, adjusting the camera will resync them.

You can assign a shortcut in SketchUp’s preferences to toggle this feature. A common choice is Shift+K, mirroring the K shortcut for back edges. Adding a shortcut for Reverse Faces can also be helpful.

### Known issues
These are a result of the limitations of Ruby extensions.
- Undo temporarily pauses Hide Back Faces to preserve Redo history, and it resumes automatically after the next change.
- Select All and box-select only include visible faces, but triple-click still selects all connected faces (including hidden ones).
- Large objects with many faces may cause slower performance.
