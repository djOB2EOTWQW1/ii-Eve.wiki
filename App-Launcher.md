# App Launcher

Open it with `Super + Space`. Close it with `Escape` or the same shortcut.

This is the main thing ii-eve adds that doesn't exist anywhere upstream. It's not just a search bar — it's a full panel with folders, drag-and-drop, keyboard navigation, and GPU launching.

---

## Folders

Right-click on any app tile to get a context menu. From there you can create a folder, rename/delete folders and other.

Folders show a small preview grid of the apps inside them on the tile itself, so you can tell what's in them at a glance.

To move apps between, just drag and drop — apps shift out of the way with an animation as you drag.

---

## Drag-and-drop reordering

You can rearrange apps in the main grid or inside a folder by dragging them around. Other tiles animate out of the way as you move things, so it feels pretty natural. The order is saved, so it stays how you left it after you close the launcher.

---

## Selection mode

Long-press (or click and hold) an app to enter selection mode. In this mode, you can select multiple apps by clicking them with the left mouse button, or using a Vimium-like keyboard selection tool. Once you've selected the desired apps, you can easily delete them all at once by clicking the trash icon next to the gear icon. Hit `Escape` or click away to exit.

---

## Vimium-style keyboard navigation

Press any letter key while the launcher is open — each app tile will be labeled with a key hint. Press the corresponding key to instantly jump to that app. No mouse needed.

This works similarly to the Vimium browser extension. Once you get used to it, it’s often faster than reaching for the mouse.

---

## Help overlay

Press `Ctrl+/` to open a help overlay that lists all the available shortcuts in the launcher — navigation, context menu actions, selection mode, everything. Useful when you forget something. Dismiss it with `Escape`.

---

## GPU launching

Right-click any app tile and you'll see options to launch it with your **dGPU** or **iGPU** if your system has both. You can also set a per-app default so you don't have to pick every time — it'll just always launch with whichever GPU you chose.

Useful if you have a laptop with an integrated and discrete GPU and you want to save battery on some apps while letting others use the full GPU.
