AudioLayering is a Unity Editor extension designed to simplify audio composition by enabling you to layer multiple audio clips directly within the Unity Editor. It allows quick creation and editing of new audio clips without leaving Unity or using external audio tools.

---

## Features

- Combine multiple audio clips into a single layered audio file.
- Edit and adjust your audio compositions within the Unity Editor.
- Add fade effects to individual clips or entire tracks.
- Save and reuse audio layering compositions for later editing.
- Streamline your audio workflow without manual import/export cycles.

---

## Getting Started

### Installation

1. Download and import the AudioLayering package into your Unity project.
2. Access the AudioLayering window through the Unity Editor menu.

### Opening the AudioLayering Window

Open the main interface by navigating to:

```
Window > Audio Layering
```

This launches the interface to combine and edit audio clips.

![Audio Layering Window](images/audio-layering-window.png)

---

## Usage

1. **Add Audio Clips:** Drag and drop audio clips into the AudioLayering window or use the file selection interface to import clips.

2. **Arrange Layers:** Reorder audio clips and set timing offsets along the timeline to define how the layers combine.

3. **Adjust Playback Position:** Drag the playhead along the timeline to preview specific sections of your layered composition in real time.

4. **Add Fades:**
   - Select the **yellow fade block** at the end of each audio clip to create fade-in or fade-out effects on that clip.
   - Use the **magenta fade block** on each track to apply fades affecting the entire track's audio.

5. **Edit Clips:** Select clips to **cut**, **copy**, **paste**, or **trim** sections directly within the timeline for precise control.

6. **Adjust Volume:** Modify individual track volumes to balance the layers within the mix.

7. **Preview Composition:** Use the playback controls to listen to your layered audio and make adjustments as needed.

8. **Save Composition:** Save your layering setup as an asset for future reuse or further editing within Unity.

9. **Export:** Export the combined audio clip as a new audio asset ready for use in your project.

---

## Editor API

AudioLayering provides an editor window class that encapsulates its functionality:

```csharp
public class AudioLayeringWindow : EditorWindow
{
    // Methods and properties to add, arrange, preview, save, and export audio layers.
}
```

All audio layering operations are performed within this editor window.

---

## Support and Resources

- Official Documentation: [AudioLayering Docs](https://ludichris000.github.io/Audio-Layering-Docs/)
- Publisher Website: [chrisburns.com.au](https://chrisburns.com.au)
- Community Support: [Discord Server](https://discord.com/invite/ajDgWPmSBS)
- Publisher Asset Store Page: [Unity Asset Store](https://assetstore.unity.com/publishers/36542)

---

## License

AudioLayering is distributed under the standard Unity Asset Store licensing terms.

---

Explore the AudioLayering tool now to streamline your audio workflow and quickly create custom layered audio clips within Unity. Refer to the official documentation for detailed usage instructions and API guidance.