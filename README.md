# ProjectForSharing

This repository collects GDevelop projects for sharing with the GDevelop team and community. I'll add new projects to the list as I share them.

## Projects

- [GDevelop real-time 2D editor issues](#gdevelop-real-time-2d-editor-issues) covers custom object visibility, **Fit to contents**, and the game resolution frame.

## GDevelop real-time 2D editor issues

[Open the project in GDevelop](https://editor.gdevelop.io/?project=https://raw.githubusercontent.com/PANDAKO-GitHub/ProjectForSharing/main/Issues%2520with%2520custom%2520objects%2520in%2520a%2520real-time%25202D%2520editor.json)

Saved with GDevelop 5.7.290. Open **Untitled scene** at the original resolution of 1280 × 720. The scene contains two UI elements defined in **UntitledExtension**.

### 1. Initially hidden UI elements disappear in the real-time 2D editor

Both elements should start hidden in the game and appear on demand. The two examples use different ways to hide the UI. Each custom object contains a single Panel Sprite named `NewPanelSprite`.

| Custom object | Scene instance and layout | What `onCreated` hides |
| --- | --- | --- |
| **Window** | `NewWindow` near the bottom at (406, 448), 562 × 231 px | The entire custom object (`Object`) |
| **Menu** | `NewMenu` along the left edge at (11, 3), 178 × 710 px | Only the child `NewPanelSprite`, leaving the parent visible |

#### Compare the two editor modes

1. Disable the real-time 2D editor and open **Untitled scene**. Locate the tall menu on the left and the wide window near the bottom.
2. Enable the real-time 2D editor and reopen the same scene. Check both locations without starting a preview.
3. Try to align the menu with the left edge of the game frame and adjust the gap below the window.

**Observed:** Both panels disappear from the scene canvas. Even when only the child is hidden, the menu has no visible content to guide placement. This makes it difficult to judge margins and alignment.

**Expected:** Designers should be able to see both panels in their open positions while arranging the scene, even when the game starts with them hidden.

#### Verify the intended behavior in preview

1. Start a preview. Both panels should be hidden.
2. Click anywhere in the game and release the left mouse button. The scene calls `open` on both instances.
3. **Window** appears immediately. **Menu** shows its child one panel width to the left of its final position, then slides it to local X = 0 over 0.5 seconds using `easeOutCubic`.

The final positions after the animation are the ones needed for layout in the editor.

### 2. Fit to contents has no effect

With real-time editing enabled, open **UntitledExtension > Window** in the custom object editor. Move `NewPanelSprite` so the bounds no longer match its contents, then click **Fit to contents**.

The bounds stay unchanged. They should adjust to enclose the sprite.

### 3. The resolution frame stays at its old size

Change the game resolution from 1280 x 720 to a different size, such as 800 x 600, and return to the scene editor.

The frame still shows the old resolution until GDevelop restarts. It should update as soon as the new resolution is applied.
