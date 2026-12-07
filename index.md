# AudioLayering

AudioLayering is a Unity Editor extension designed to simplify audio composition by allowing you to layer multiple audio clips directly within the Unity Editor. It enables quick creation and editing of new audio clips without needing to leave Unity or use external audio tools.

---

## Features

- Combine multiple audio clips into a single layered audio file.
- Edit and adjust your audio compositions easily within the Unity Editor.
- Save and reuse audio layering compositions for later edits.
- Streamlines audio workflow by eliminating the need for manual import/export cycles.

---

## Getting Started

### Installation

1. Download and import the AudioLayering package into your Unity project.
2. Once imported, the AudioLayering window can be accessed via the Unity Editor menu.

### Opening the AudioLayering Window

Open the AudioLayering window through the menu:

```
Window > Audio Layering
```

This will launch the main interface for combining and editing audio clips.

![AudioLayering window interface](images/audio-layering-window.png)

---

## Usage

1. **Add Audio Clips:** Drag and drop audio clips into the AudioLayering window or use the file selection interface.
2. **Arrange Layers:** Adjust the order and timing of layers to define how clips combine.
3. **Preview Composition:** Use playback controls to listen to your layered audio.
4. **Save Composition:** Save your layering setup as an asset for reuse or further editing.
5. **Export:** Export the combined audio clip for use in your project.

---

## Editor API

AudioLayering exposes an editor window class for its interface:

```csharp
public class AudioLayeringWindow : EditorWindow
{
    // Functionality to add, arrange, preview, save, and export audio layers.
}
```

All audio layering operations are performed within this editor window.

---

## Support and Resources

- Official online documentation: [AudioLayering Docs](https://ludichris000.github.io/Audio-Layering-Docs/)
- Publisher website: [chrisburns.com.au](https://chrisburns.com.au)
- Community support and discussion: [Discord Server](https://discord.com/invite/ajDgWPmSBS)
- Publisher Asset Store page: [Unity Asset Store](https://assetstore.unity.com/publishers/36542)

---

## License

AudioLayering is distributed under the standard Unity Asset Store licensing terms.

---

Explore the AudioLayering tool now to streamline your audio workflow and quickly create custom layered audio clips within Unity.  

For detailed usage instructions and API guides, refer to the official documentation linked above.