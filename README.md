<p align="center"><img src="docs/logo.png" width="128" alt=""></p>
<h1 align="center">PixelGarage</h1>
<p align="center">A layered picture editor for Windows that turns your art straight into FiveM / GTA V textures.<br>Made easy for beginners, with a 3D view you can paint on.</p>
<p align="center"><b><a href="../../releases/latest/download/PixelGarage-Setup.exe">Download PixelGarage for Windows</a></b><br>Free. Windows 10 or 11, 64-bit. About 2 MB.</p>

![The editor with a shirt texture on the left and the same shirt in 3D on the right](docs/editor.png)

## Install it

1. Download **PixelGarage-Setup.exe** and double-click it.
2. Click **Install**. It needs no admin password, and it puts an icon on your desktop and in the Start menu.

**Windows may show "Windows protected your PC".** That happens with new apps that don't have a paid signing certificate, and this one doesn't.
Click **More info**, then **Run anyway**. Only do that with a copy from this page.

To update, run the newest setup file over the old one. Your settings stay. To remove it: Settings > Apps > PixelGarage > Uninstall.

## What you can do

| I want to...                | Do this                                                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| Start a FiveM texture       | Welcome screen > pick a size (billboard, livery, clothing...)                              |
| Edit a texture in a `.ytd`  | **Open a FiveM texture**, change it, then **Export for FiveM** > "Save back into..."       |
| Edit a picture packed inside a model | Open the `.yft`, `.ydr` or `.ydd`, click **Textures**, change it, export it back     |
| Get a whole bike, car or clothing folder ready | **Open a whole resource**: it checks the folder, fixes the manifest, and saves it for your server |
| See a vehicle or clothing   | Drag its `.yft`, `.ydd` or `.ydr` onto the window. It finds the matching `.ytd` in the same folder |
| Paint right on the model    | Open one of its textures, then brush on the 3D view                                       |
| Add a logo or words         | **Add a picture** or **Add text**                                                         |
| Cut out a background        | **Remove background**                                                                     |
| Start from a fabric         | **Fabrics**: denim, leather, plaid, quilted, sports mesh and more                         |
| Get it onto a server        | **Export for FiveM** > "Ready-to-use server resource" makes the whole folder for you       |
| Cover a sign of the game    | **Export for FiveM** > "Swap a game texture by name"                                      |
| Make a loading screen       | Start from "Loading screen", then **Export for FiveM**                                     |
| Find anything               | **Ctrl+K** and type what you want                                                         |

Help > **Take the Tour** shows you around in a minute. Used to Photoshop? The usual shortcuts work. Turn **Beginner mode** off (top right) for every option.

![A shirt resource with four things found and buttons to fix them](docs/resource.png)

![The Export for FiveM window](docs/export.png)

## Files

- **Opens:** PNG, JPG, WebP, GIF, BMP, PSD (with layers), DDS, YTD, 3D models (YFT, YDR, YDD, OBJ, GLB), and FiveM resources as a folder or ZIP
- **Saves:** PNG, JPG, WebP, PSD (with layers), DDS, YTD, textures inside YFT / YDR / YDD, and ready-to-use FiveM resources (folder or ZIP)

## Good to know

- Your files stay on your PC. The app goes online only when you open the "Free online library" of fabrics (public-domain textures from Poly Haven). Setup goes online only if your PC is missing Microsoft WebView2, and it asks first.
- **Open a whole resource** checks the manifest, missing or misnamed files, broken settings files, file types and sizes. It can't test anything in the game, and it doesn't write the settings of a brand-new vehicle.
- The 3D view is for painting and checking textures. It doesn't change a model's shape; use Blender for that.
- Vehicles have been tested with motorcycles. Cars and clothing should work but haven't had much testing yet, so reports help.
- A vehicle's paint color isn't stored in its game file. **Colors** changes it for viewing only, and shine is a close guess at the game's look.
- It can't open `.rpf` archives. Take the files out with OpenIV or CodeWalker first.
- BC7 textures open fine but are saved as DXT1 or DXT5.

## Found a bug?

Open the **Issues** tab and say what you did, what you expected and what happened.

---

Original software, not made by, endorsed by or affiliated with Adobe, Rockstar Games / Take-Two or Cfx.re. Those names only say which files it works with.
The window is drawn with Microsoft WebView2; its license is in `Licenses.txt` in the program folder.
