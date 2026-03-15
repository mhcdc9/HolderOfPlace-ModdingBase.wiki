# Command Line

The Modded version of Holder Of Place comes equipped with a command console. 
Its primary purpose is to speed up the testing process of various mod elements (it can also be used to cheat).
To access the command line, simple click the tilde "\~" key to open it. 
You will see the screen darken and a `Type a command` prompt appear in the center left.
Press tilde "\~" again to turn it off.

---

<p align=center>
<img width="840" height="370" alt="image" src="https://github.com/user-attachments/assets/450b5b5e-3d38-4fe8-8f24-f3695e684bdf" />
</p>

<p align=center>
The command prompt can be opened an screen in the game.
</p>

---

When you start typing, possible completions will appear below the command line. Use the [up]/[down] arrow keys to cycle through the options and [tab] to use the topmost auto-completion. Press [Enter/Return] will activate the command (assuming it's valid).

---

## Command List
Below is a list of all commands in the modding base (and the Unity Explorer Mod). It is possible for mods to add their own commands. Words in chevrons "<>" are arguments for that command (i.e. <card> should be the name of the card you want). Words in braces "[]" are optional arguments.

> [!Note]
> Any command that uses card names uses their internal names by default (ex: Fate's Beloved is called Hero internally). To use their displayed name instead type "@" first and ignore spaces (ex: @Fate'sBeloved).

Base Commands:
- `core <amount>`: Gives the player more core health. Does not work at the moment...
- `damage <amount>`: Sets the hovered card's damage to the desired amount.
- `destroy`: Destroys the hovered card. This works on allies, enemies, and shop items.
- `faith <amount>`: Gain the desired amount of faith (respects character faith caps).
- `forceevent <event> [options]`: replaces the next event with the desired event. Typing "add" in options inserts the new event instead of replacing it.
- `life <amount>`: Sets the hovered card's life to the desired amount.
- `locus <amount>`: Gain the desired amount of locus.
- `predict`: Does nothing. Auto-completion shows you what events are coming up.
- `map <card(s)>`: Prints out a "map" of how card and its traits are organized. (used to understand how a card works).
- `recruit <card(s)>`: Adds the desired cards into your party.
- `reroll [card(s)]`: Rerolls the current shop. Add card names to force only those cards to appear.
- `skip`: Skips the current event and moves to the next one. WARNING: VERY BUGGY.
- `trait <card(s)>`: Adds the trait or aspect of the named card to the hovered card. This command works on enemies.

Unity Explorer Mod Commands:
- `inspect`: [Unity Explorer Mod] Opens the hovered card in the inspector.

# Unity Explorer Mod

From a developmental point of view, the game structure is split into two parts: the source code and the Unity Scenes. The source code provides the details and implementation but never elaborate on the big picture. The Unity Scenes how all the game objects are organized and connect together, but the implementation is a mystery. 

There is a fitting analogy to anatomy here. You could study every muscle and bone separately (like the source code), but it will be hard to construct a human body from that information. Meanwhile, a diagram of the entire muscular/skeletal system (like the Unity Scenes) gives a good, but vague idea of what things should do.

The Unity Explorer Mod is very good helps you understand the Unity Scenes and its game objects. To download the mod, follow this link: https://github.com/mhcdc9/HolderOfPlace-Mods

## Object Explorer

---

<p align=center>
<img width="730" height="465" alt="image" src="https://github.com/user-attachments/assets/8333a905-d913-4d40-beaf-76a69da19a5a" />
</p>

<p align=center>
Caption
</p>

---

The Unity Explorer can be toggled with [F7]. This can be changed in options later. The most important tab is the "Option Explorer" tab. In its "Scene Explorer" mode, you can look through the currently active scenes of the game. The most important scene is "CombatScene", which contains everything the game uses for a run. Clicking on any of the objects in the list will open them in the "Inspector". From there, you can peek into the components in the game objects and find its variables and even call methods...

**[This sounds like nonsense if you have never used Unity before.**
**Words cannot do the Unity Explorer justice, so try to do a few of these exercises.]**

### Inspect Fate's Beloved
> [!Note]
> This exercise can be done by hovering over "Fate's Beloved" and running the command `inspect`.
In the "CombatScene" there is an object called "Cards". Click the arrow underneath cards and a list of its children will be displayed (some of them not being cards). One of them will be a card named Hero. Click on Hero and you will open the inspector. Click on the `Card` component and take a look at its variables (and change them!).

---

<p align=center>
<img width="400" height="450" alt="image" src="https://github.com/user-attachments/assets/08cd7a09-0ad4-47fd-82d3-b4dfa4c26723" />

<img width="400" height="450" alt="image" src="https://github.com/user-attachments/assets/fadc3b1a-fc50-44b7-86f8-3fbe148b9ec3" />
</p>

<p align=center>
The Hero GameObject (left) and its `Card` component (right).
</p>

---

### View Old UI
In the "CombatScene" there is an object called "Cards". Click the arrow underneath cards and a list of its children will be displayed (some of them not being cards). Two of them will have a blackbox to the left of their name. Click the box and turn it green. Did you see something pop up in-game?

### Recruit a Paladin
In the "CombatScene", there is an object called "RecruitPanel". Click the name and then click the `RecruitPanel` component on the right-side of the inspector. Scroll down until you find `DirectRecruit`. Click "Evaluate", type "Paladin" into the box labelled key, and then click "Evaluate" again. You should find a new follower in your party.

### Map All Cards
Instead of using the "Scene Explorer", click on the "Object Search". Say that you are searching for a "Class" and then type `ObjMapper` in the class filter. Click "Search" and click the first/simplest choice that appears. You should see a method called `MapAllCards` somewhere. Click "Evaluate" and you will find a new txt somewhere in your StreamingAssets folder. 

---

<p align=center>
<img width="370" height="360" alt="image" src="https://github.com/user-attachments/assets/5d27636f-8802-4a8a-980e-ac0bae99bfae" />
</p>

<p align=center>
The `ObjMapper` class is a static class, so it doesn't quite "exist" in game object space. This is the only way of finding it.
</p>

---

If you ever need to fix something on the spot, the Unity Explorer is best method for that. Spend some time and get used to it.