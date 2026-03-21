This page will go through how to set up a mod using this framework and how to build and test it out. The first part will be about installing an IDE (integrated development environment) to write some code. The next part will be about the specific requirements for getting the framework to recognize your code.

# Installing an IDE (Visual Studios)

At minimum, all you need is a program to write C# code and one to compile code into a dll file. Of course, if you want a bearable experience, you want to use a program that is made to streamline the process as much as possible, which you will get from an IDE (integrated development environment). There are a couple of choices (JetRider is also an option), but this section will go over how to install Visual Studios and set it up for your purposes. If you already have an IDE installed, you may skip this section.

1. Navigate to Microsoft's website and download the installer of Visual Studios (VS): https://visualstudio.microsoft.com. As of the writing of this page, the latest free version is Visual Studios 2026 Community.

<p align=center>
<img width="523" height="297" alt="image" src="https://github.com/user-attachments/assets/4384a5a5-b428-4847-95f7-52c6a9fd4192" />
</p>

2. Run the installer for Visual Studios. It will ask you which workloads to install. You must install "ASP.Net and Web Development" or whatever looks the most similar to that. In addition, installing "GameDevelopment with Unity" would be nice but not required.

<p align=center>
<img width="425" height="138" alt="image" src="https://github.com/user-attachments/assets/e4e9d6d0-5445-427f-8f77-f9836434dccf" />
<img width="424" height="144" alt="image" src="https://github.com/user-attachments/assets/438fabae-cdd9-4ab9-926f-b7473f4b2264" />
</p>

3. Start the installation process. This may take a while...

## Setting up a Solution/Project in Visual Studios

In whatever IDE you are using, set up the equivalent of a solution or project. For Visual Studios, it will be the following steps.

1. When you open Visual Studios, you want to create a new Solution (this is a workspace for one or more coding projects). On the welcome page, find whatever option is closest to [Create a New Solution] or [Create a New Project]. Once you click on this, several options will appear. You want "Blank Solution" (or something similar). 

2. Choosing a blank solution. It will prompt you for where to save the solution (the default location is fine) and what to name this solution. The solution will hold all of the mods you create, so maybe something like "HolderOfPlaceMods" but it is ultimately up to you.

3. After creating it, you will be greeted with a blank solution (maybe even another welcome page). On the right-side, you will see something called the solution explorer. This shows all the files in your solution right now (to no surprise, it is currently blank). 

---

<p align=center>
<img width="950" height="350" alt="image" src="https://github.com/user-attachments/assets/67ed31bf-96b7-4987-81f4-21849520e4da" />
</p>

---

4. Right-click your solution in the solution explorer and select [Add > New Project]. Another list of choices will open. Select "Class Library (.NET Framework)". **It is very important that it says .NET Framework. Do not select just "Class Library"**. 

---

<p align=center>
<img width="531" height="95" alt="image" src="https://github.com/user-attachments/assets/45d6ae9b-d118-4df2-9c0d-9c5caebee8c9" />
</p>

---

5. After selecting the correct option, name the project whatever you want ("FirstMod", "TestMod", "ModTemplate", etc.) and make sure you are using .NET Framework 4.8.1 or higher. Once you click [Create], the project will be vreated along with the very first class file.

---

<p align=center>
<img width="664" height="292" alt="image" src="https://github.com/user-attachments/assets/1883206e-bebe-4208-94e7-a5ba5a883635" />
</p>

---

6. Head to the solution explorer and right-click your new project. Go to [Add > References]. Click the [Browse] and navigate your way to Holder Of Place's managed folder (the filepath is almost certainly `C:\Program Files (x86)\Steam\steamapps\common\Holder of Place\HolderOfPlace_Data\Managed` for Windows user. If you don't know where it is, you can right-clicj the game on Steam and click [Brwose Local Files] to find it). Ideally, you want to add every reference just in case, but here are the essential ones:
- 0Harmony.dll
- Assembly-CSharp.dll
- ModBootstrap.dll
- Most UnityEngine dlls
You can shift-click to add entire selections, but be careful. If any addition throws an error, none of them get added. The typical error-prone ones are mscorlib and some of the system references (the errors they throw are something along the lines of "you are referencing this already".

The project is now set up, time to talk about the actual coding
# irst project

## Coding the mod

Every mod needs to have at least one class that extends the `HopMod` class. At the very top of your file is a series of "Using [name]". We are going to add two or three new ones:

```C#
using ADV; // <- This is the source code for Holder of Place
using ModUtils; // <- This is half the source code for the modding framework
using ModdingCore; // <- This is the other half. You probably don't need it, but just in case.
```

To have your class extend `HopMod`, you add `: Hopmod` right after the name of your class. Use the picture below as a guide.

---

<p align=center>

<img width="481" height="206" alt="image" src="https://github.com/user-attachments/assets/bff185e4-7ccd-4017-9e1a-d002f96ba6ff" />

</p>

---

Notice there is a red squiggle underneath your class's name. `HopMod` expects you to complete some conditions to properly extend it. Your class has to define four variables (guid, depends, title, and description) and make a constructor. 