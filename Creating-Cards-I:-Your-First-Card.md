This tutorial will show how to create your first card. It will end with a card with a unique picture, stats, and description. Future tutorials will cover implementing traits.

# Background

You should know how to set up a mod within this framework. If you have not done so, please look through this prior tutorial to get caught up to speed:
- [Making Your First Mod](https://github.com/mhcdc9/HolderOfPlace-ModdingBase/wiki/Making-Your-First-Mod)
- [Building and Running your Mod](https://github.com/mhcdc9/HolderOfPlace-ModdingBase/wiki/Building-and-Running-your-Mod)

The key terms I will use throughout this tutorial:
- MainModClass: This is whatever class extends the HopMod class. Every mod should have exactly one of these classes.
- Mod Folder: This is the folder that holds your mod and its corresponding icon.
- Images Subfolder: This is a folder *inside* your mod folder that is named "Images". If you don't need images for your mod, this is unnecessary. Usually, you would for creating cards, so just make it anyway.

# Visual Elements

## How do I add images to my mod?
Except for the mod icon, all your image files should be placed in the Images Subfolder of your mod. I recommend PNG files for all images because there will not be any issues reading it. For any other image file extensions, you are on your own for testing it. You are allowed to organize the subfolder into further subfolders (subsubfolders), but keep in mind that you may have to refer to your images by "[subsubfolder]/[imageName]" instead of just "[imageName].

## A Card's 4 Faces

There are 4 images attached to each card: base picture, frame, ideogram, and the portrait. See the picture above for reference of each part.

### Base Picture

The base picture is the most important visual element of the card. It is what every player will use to distinguish your card from the other options (sorry ideograms). As such they take up the majority of the card and are visible and unobstructive at all times.

- Image Dimensions: 300x342px
- Padding: None
- Note: Leave some transparent parts in your base picture so that the frame can be seen.

### Frame

The frame is the background of the base picture. The frame can change during gameplay via moth trinkets and delver equipment. The modding framework will use a relevant frame for you, so you do not need to fuss with it. If you do, the dimensions are the same as the base picture.

- Image Dimensions: 300x342px
- Padding: None
- Note: Relevant frames are left on by default

### Ideogram

The ideogram is the hieroglyphics on the top of each card. Each follower has a unique ideogram that can be translated to their trait. Aspects and trinkets share the same ideogram that roughly translates to "throw this at your favorite follower". Depending on personal taste, you may want a unique ideogram for your modded followers, a single ideogram for your set, or none at all! 

- Image Dimensions: 320x60px
- Padding: Yes, [5-10]px on each side [Verification needed]
- Note: The default ideogram is Wanderer's for active followers and Obelisk's for passive followers

### Portrait

The portrait is the nice-looking art that takes up half the screen when looking at a card. This is the most intensively artistic visual element of the card. Unlike the other visual elements, this one is not always on the screen, and some cards (aspects and trinkets) do not use this element. It is also the least documented of the visual elements. I recommend working on portraits at the end (or not all) to avoid burning out too early. 

- Image Dimensions: 2500x1294px
- Padding: Lots! No hard numbers for this.
- Note: Portraits are centered on the screen, so half of the image is blank.

# Coding: The ModdedCard Class

Surprisingly, Holder of Place does not have a generic prefab system for cards: each card is its own prefab. This means that you can have direct control of your card, and sculpt it to your creative vision... as long as you remember to cross all the t's and dot all the i's...
That is why the `ModdedCard` class exists: to make the most sensible decisions also the easiest ones to make. You can still go off the rails if you want, but let this class handle a lot of the tedium first.

## Where do I start?

Assuming you already made the MainModClass, there are two things you want to add. The first is to define a field called `assetsLoaded` or something similar. The goal of this field is to prevent adding multiple copies of the same card. The second thing is we need to override the `CreateAssets` method from the `HopMod` class. This method runs right before a new run starts, so it's a perfect spot to generate your cards. With these additional things, your MainModClass should look roughly like the following:

```C#

public class MyFirstMod : HopMod
{
    public override string Guid => "name.mod";
    public override string Title => "My HoP Mod";
    public override string[] Depends => Array.Empty<string>();
    public override string Description => "The developer has yet to replace me with something meaningful. Maybe I haven't been assertive enough :/";

    public static MyFirstMod instance;
    public static void Debug(string msg) => instance.DebugLog("MyMod", msg);

    public bool assetsLoaded = false; // <-NEW FIELD

    public MyFirstMod(string path) : base(path)
    {
        instance = this;
    }

    //NEW METHOD
    public override void CreateAssets()
    {
        if (assetsLoaded)
        {
            return;
        }
        assetsLoaded = true;

        //===Your card will be placed in here===

        //=========================================
    }
}
```

## How do you code the simplest possible card?

The code snippet below contains almost the bare minimum of what a card needs.

``` C#
//===Your card will be placed in here===
ModdedCard.CreateNewCard(this, CardType.Follower)
   .SetName("The Perfect Follower", "PretentiousWanderer")
   .SetStats(6,7,8)
   .SetDesc("This follower is so perfect, that they don't even need a trait");
//=========================================
```

- `ModdedCard.CreateNewCard(this, CardType.Follower)`: This is first line says I want to make a new card, and it will be a follower card. The keyword `this` refers to our MainModClass, but it's used for bookkeeping stuff that is not necessary to know right now.
- `.SetName("The Perfect Follower", "ThePerfectFollower")`: This sets both the external and internal name for our newly created card. The external name is what the players will see. The internal name of the card is what you will use to identify it in the code. Warning: adding spaces to the internal name will mess up some commands involving that card (Still usable by players though).
- `.SetStats(6,7,8)`: This line sets the follower's damage to 6, life to 7, and cost to 8.
- `.SetDesc("...");`: This line sets the description for the follower. Whenever a player hovers over this card, that will that description.

To add more things to this card, you can chain more methods by adding more lines below it and moving the semicolon ";" to the end of the chain. For example, we have not set the base picture yet. The method we want to use is `SetBasePicture(string path)`, where `path` is the path to the image file (from the Images subfolder). So, we can add one more line like so

```C#
//The rest of the chain
   .SetDesc("This follower is so perfect, that they don't even need a trait") //Notice the ";" moved down a line
   .SetBasePicture("PerfectFollower.png");

```

That's all there is to it. Let's build the mod (Ctrl+B) and run the game to see the result.

> [!Note]
> Method Chaining
>
> Typically, "." is similar to the possessive suffix "'s" in English. So, `ModdedCard.CreateNewCard()` tells the computer to run `ModdedCard`'s `CreateNewCard` method. 
> Through some crafty implementation, we are using "." to chain methods together instead.
> So, our code tells the computer to "Create a new card, then set its name, the set its stats, then set its description". 

