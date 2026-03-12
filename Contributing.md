# Development & Contribution
The project is currently in a *"beta"* state. **Contributions are welcome!**

## Local Environment Setup
To build the project and have it automatically deploy to your game folder for testing, follow these steps:

1.  **Create a Config File:** In the root directory (next to `ResourcefulHands.csproj`), create a file named `UserConfig.props`.
2.  **Ignore the File:** Ensure `UserConfig.props` is in your `.gitignore` to avoid sharing your local paths.
3.  **Define your Path:** Paste the following into the file, adjusting the path to point to your specific BepInEx plugins folder:

```xml
<Project>
  <PropertyGroup>
    <BepInExPath>$(HOME)/.steam/steam/steamapps/common/White Knuckle/BepInEx/plugins/ResourcefulHands/</BepInExPath>
  </PropertyGroup>
</Project>
```

### Common Game Paths

| Platform | Typical Default Path |
| --- | --- |
| **Windows** | `C:\Program Files (x86)\Steam\steamapps\common\White Knuckle\` |
| **Linux (Steam)** | `~/.steam/steam/steamapps/common/White Knuckle/` |
| **Flatpak (Steam)** | `~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/White Knuckle/` |

<br>

> **IMPORTANT NOTE**<br>
> Building without doing this will work, but you'll need to put the `.dll` file in your BepInEx plugin folder manually.


## Workflow

1. Fork the repository.
2. **Create your feature branch.**
3. Build the project in Rider or Visual Studio. The `.dll` will automatically copy to the path defined in your `UserConfig.props`.
4. Submit a Pull Request.

See our [Contributors List](https://github.com/monksilly/ResourcefulHands/blob/master/CONTRIBUTORS.md) for the amazing people helping this project!