<p align="center"><img src="docs/logo.png" width="128" alt=""></p>
<h1 align="center">PixelGarage</h1>
<p align="center">A layered picture editor for Windows that turns your art straight into FiveM / GTA V textures.<br>Made easy for beginners, with a 3D view you can paint on.</p>
<p align="center"><b><a href="../../releases/latest/download/PixelGarage-Setup.exe">Download PixelGarage for Windows</a></b><br>Free to try. $15 once unlocks saving into FiveM files. Windows 10 or 11, 64-bit. About 3.5 MB.</p>

<p align="center"><a href="https://bowhunter-bit.github.io/PixelGarage/"><img src="docs/demo.jpg" width="760" alt="A painted shirt in 3D: your own clothes in FiveM, in 30 seconds"></a><br><a href="https://bowhunter-bit.github.io/PixelGarage/">Watch the 30-second video</a></p>

## New in 1.11

- **Models:** the shirts, cars, bikes, signs and props you downloaded or made, in one place, with categories and a search. Type "shirt", click one, and it opens with its texture, ready to paint. The game's own models are locked, so they only show up once you take them out with CodeWalker or OpenIV.
- **A T-shirt to start with:** no files yet? A 3D T-shirt comes with the app.
- **Real light in the 3D view:** soft shadows and real shading, also in the videos you save.
- **Saving stays quick** while the window is minimized or covered.

![The editor with a shirt texture on the left and the same shirt in 3D on the right](docs/editor.png)

![The Models window with shirts, signs and an oil drum as pictures to click](docs/models.png)

## What is free and what is $15

- **Free:** painting, layers, the 3D view, opening any file, projects, PNG / JPG / WebP / PSD, videos of the 3D view, and putting the originals back.
- **Free to try:** **Put it in the game** really works, as often as you like, with a see-through PixelGarage mark over the picture.
- **$15, one time:** the same without the mark, plus **Export for FiveM** and saving a whole resource. It is not a subscription.

[Get a key](https://gumroad.com/l/mxobg), then open **Help > Enter Unlock Key** in PixelGarage and paste it. One key is for one person, on up to 5 of their own PCs. It needs internet once, when you type the key.

## Install it

1. Download **PixelGarage-Setup.exe** and double-click it.
2. Click **Install**. It needs no admin password, and it puts an icon on your desktop and in the Start menu.

**Windows may show "Windows protected your PC".** That happens with new apps that don't have a paid signing certificate, and this one doesn't.
Click **More info**, then **Run anyway**. Only do that with a copy from this page.

**Updates come by themselves** from version 1.10.0 on: the new version is fetched in the background and goes in when you close PixelGarage. You can switch that off under Help > Updates. **Have 1.9.1 or older? Download and run the setup file once more,** and after that it keeps itself up to date. Your settings and your key stay. To remove it: Settings > Apps > PixelGarage > Uninstall.

## What you can do

| I want to...                | Do this                                                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| Pick something to paint     | **Models** shows the shirts, cars, bikes, signs and props on your PC, sorted by what they are. Search, click one, paint |
| Find my game files          | **My game files** looks for GTA V, FiveM and every car, clothes, sign and mod file on your PC and lists them |
| Start a FiveM texture       | Welcome screen > pick a size (billboard, livery, clothing...)                              |
| Edit clothes, a vehicle, a prop or a sign | Open its game file, paint, then click **Put it in the game**. It shows which file your picture goes into and keeps the original |
| Edit a picture packed inside a model | Open the `.yft`, `.ydr` or `.ydd`, click **Textures**, change it, then **Put it in the game** |
| Undo what I put in the game | Click **Put the originals back** in the window that opens after saving. They also stay in the `.zip` next to the folder |
| Get a whole bike, car or clothing folder ready | **Open a whole resource**: it checks the folder, fixes the manifest, and saves it for your server |
| See a vehicle or clothing   | Drag its `.yft`, `.ydd` or `.ydr` onto the window. It finds the matching `.ytd` in the same folder |
| See it without a server     | Open the **3D view**, with real light and shadows. No server of your own is needed |
| Show it to somebody         | **Save video** in the 3D view makes an `.mp4` of the model turning around once             |
| Paint right on the model    | Open one of its textures, then brush on the 3D view                                       |
| Add a logo or words         | **Add a picture** or **Add text**                                                         |
| Cut out a background        | **Remove background**                                                                     |
| Start from a fabric         | **Fabrics**: denim, leather, plaid, quilted, sports mesh and more                         |
| Get it onto a server        | Send the server owner the `.zip` it makes, together with the steps from "Copy these steps" |
| Make a new server folder    | **Export for FiveM** > "Ready-to-use server resource" makes the whole folder for you       |
| Cover a sign of the game    | **Export for FiveM** > "Swap a game texture by name"                                      |
| Make a loading screen       | Start from "Loading screen", then **Export for FiveM**                                     |
| Find anything               | **Ctrl+K** and type what you want                                                         |

Help > **Take the Tour** shows you around in a minute. Used to Photoshop? The usual shortcuts work. Turn **Beginner mode** off (top right) for every option.

![Picking which color of a shirt the picture goes into, with the exact file name shown](docs/game.png)

![A shirt resource with four things found and buttons to fix them](docs/resource.png)

![The Export for FiveM window](docs/export.png)

## Files

- **Opens:** PNG, JPG, WebP, GIF, BMP, PSD (with layers), DDS, YTD, 3D models (YFT, YDR, YDD, OBJ, GLB), FiveM resources as a folder or ZIP, and mod archives (RPF) that their maker left open
- **Saves:** PNG, JPG, WebP, PSD (with layers), DDS, YTD, textures inside YFT / YDR / YDD, ready-to-use FiveM resources (folder or ZIP), and MP4 videos of the 3D view

## Good to know

- Your files stay on your PC. The app goes online only when you open the "Free online library" of fabrics (public-domain textures from Poly Haven), once when you type an unlock key, to check it with the shop (Gumroad), and when it starts, to ask this page whether there is a newer version. Nothing about you or your files is sent. Setup goes online only if your PC is missing Microsoft WebView2, and it asks first.
- **Open a whole resource** checks the manifest, missing or misnamed files, broken settings files, file types and sizes. It can't test anything in the game, and it doesn't write the settings of a brand-new vehicle.
- The 3D view is for painting and checking textures. It doesn't change a model's shape; use Blender for that.
- Tested in the app with motorcycles, a car and clothing tops. Not tested on a live server yet, so reports help.
- Before it changes a game file, it puts the original into a `.zip` next to the folder. Keep your own copy of anything important too.
- A vehicle's paint color isn't stored in its game file. **Colors** changes it for viewing only, and shine is a close guess at the game's look.
- The archives of the game itself (`.rpf`) are locked, and PixelGarage leaves them alone. Take a file out with OpenIV or CodeWalker first; Help > Where Are My Game Files shows how.
- BC7 textures open fine but are saved as DXT1 or DXT5.

## Found a bug?

In PixelGarage, open **Help > Report a Bug or Share an Idea**. It fills in the form for you. Or use the **Issues** tab here. No GitHub account? Answer the receipt email of your key.

---

Original software, not made by, endorsed by or affiliated with Adobe, Rockstar Games / Take-Two or Cfx.re. Those names only say which files it works with.
The window is drawn with Microsoft WebView2; its license is in `Licenses.txt` in the program folder.
