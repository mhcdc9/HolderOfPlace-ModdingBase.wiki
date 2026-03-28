# The Basic Components

# Step 1: Create your mod folder

A mod is a folder containing all of its files. The only essential file is the dll of your code (we will get to that later). There are some other items the framework will detect. They are the following: 
- A mod icon (must be named `icon.png`).
- A folder named "Images".
- Other dll files as dependencies.

Create this mod folder with whatever your code needs to run. An example is shown below.

---

<p align=center>
<img width="516" height="178" alt="image" src="https://github.com/user-attachments/assets/8a6b0d46-4396-4949-828a-07faf05f5e3b" />
</p>

<p align=center>
The Moth mod consists of only a .dll file, an icon, and an image folder with two pngs.
</p>

---

# Step 2: Place the mod folder in the correct place

Navigate to the mods folder in the Holder of Place framework. On Windows, it is almost certainly

`C:\Program Files (x86)\Steam\steamapps\common\Holder of Place\HolderOfPlace_Data\StreamingAssets\Mods`

If that is not the correct place, go to Steam, right-click the game, and click on "Browse Local Files". Navigate to the mod folder manually from there. Add your mod folder to whatever is there.

---

<p align=center>
<img width="573" height="246" alt="image" src="https://github.com/user-attachments/assets/bfc04ae9-ab62-4cdd-b633-7b238713a898" />
</p>

<p align=center>
Three mods have been "installed" in this mods folder: Moths On Cards, Wildfrost Goats, and Unity Explorer.
</p>
---

Open the folder for your mod and copy its filepath.

# Step 3: Build the DLL
In your mod project in the IDE of your choice. Click [Ctrl+B] to build your code into a dll. The dll is placed in a fixed location that you may or may not remember. Luckily, the build output should tell you where it was built.

---

```
Build started at X:XX PM...
1>------ Build started: Project: [Your Mod], Configuration: Debug Any CPU ------
1>  [Your Mod] -> C:\Users\[User]\source\repos\HolderOfPlaceMods\AspectFrames\bin\Debug\AspectFrames.dll
========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
========== Build completed at X:XX PM and took 03.236 seconds ==========
```

---

You could navigate to that location and manually move that dll file to your mod folder, but we can automate this process fairly easily.
In the Solution Explorer in Visual Studios (or equivalent IDE), right-click your project and click [Properties].
Go to [Build Events] and add to [Post-build event command line] a line that looks like

`copy "[oldSpot]" "[NewSpot+\name.dll]"`

As an example, this is what my line is for `MothOnCards`:

`copy "C:\Users\Michael\source\repos\HolderOfPlaceMods\MothsOnCards\bin\Debug\MothsOnCards.dll" "C:\Program Files (x86)\Steam\steamapps\common\Holder of Place\HolderOfPlace_Data\StreamingAssets\Mods\Moths\MothsOnCards.dll"`

---

<p align=center>

<img width="475" height="450" alt="image" src="https://github.com/user-attachments/assets/48af4ac9-47d8-4094-87c4-86a5f01b4e52" />

</p>

---

Now, build [Ctrl+B] the project again and the output should include a `1 File Copied` line.

# Step 4: Run the game

When you run the game, the mod should appear if you go to settings (you may need to scroll a bit).

---

<p align=center>
<img width="615" height="500" alt="image" src="https://github.com/user-attachments/assets/b335d061-cda2-4d53-aebf-38f6e2108290" />
</p>

<p align=center>
Use the bars on the left/right of the mod icon to move to another mod.
</p>

---

# Bonus: Better Debugging
If an error pops-up in game, you will not be able to see the line number it occurred. To fix this, go to the [Properties] of your mod project (same place as in step 3) and go to [Build] -> [Advanced] and change [Debugging information] to [Embedded]. Now, errors with your code (but not the source code) will give you line numbers.

---

<p align=center>
<img width="626" height="346" alt="image" src="https://github.com/user-attachments/assets/f32adb85-a4e5-4658-8e95-a95a51d26ce4" />

</p>

--- 