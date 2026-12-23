# ProjectForSharing

This repository collects GDevelop projects for sharing with the GDevelop team and community. I'll add new projects to the list as I share them.

## Projects

- [GDevelop real-time 2D editor issues](#gdevelop-real-time-2d-editor-issues) covers custom object visibility, **Fit to contents**, and the game resolution frame.

## GDevelop real-time 2D editor issues

[Open the project in GDevelop](https://editor.gdevelop.io/?project=https://raw.githubusercontent.com/PANDAKO-GitHub/ProjectForSharing/main/Issues%2520with%2520custom%2520objects%2520in%2520a%2520real-time%25202D%2520editor.json)

Saved with GDevelop 5.7.290. Open **Untitled scene**. It contains one instance of **NewMyObject** at (69, 62). Its custom object definition is **UntitledExtension > MyObject**.

### 1. Initially hidden custom object disappears in the scene editor

Enable the real-time 2D editor and open the scene. Compare the result with the real-time editor disabled.

The object's `onCreated` function hides it intentionally at runtime. With real-time editing enabled, the object also disappears from the scene editor, making it difficult to position. It should remain visible for layout while starting hidden in the game.

### 2. Fit to contents has no effect

With real-time editing enabled, open the custom object editor for **MyObject**. Move the child sprite so the bounds no longer match its contents, then click **Fit to contents**.

The bounds stay unchanged. They should adjust to enclose the sprite.

### 3. The resolution frame stays at its old size

Change the game resolution from 1280 x 720 to a different size, such as 800 x 600, and return to the scene editor.

The frame still shows the old resolution until GDevelop restarts. It should update as soon as the new resolution is applied.
