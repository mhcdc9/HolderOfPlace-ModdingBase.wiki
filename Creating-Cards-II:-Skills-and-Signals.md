In the previous tutorial, we learned how to make a traitless card and put it into the game. This tutorial will build on that and make cards with simple traits. Topics touched on in this tutorial is available in the [footnotes](#footnotes) section at the bottom of this page.

If you have not done the previous tutorial, here is a link to that: [Part I: Creating a Card](https://github.com/mhcdc9/HolderOfPlace-ModdingBase/wiki/Creating-Cards-I:-Your-First-Card)

# Reading Card Mappings

Before jumping into card creation, it is important to know how to read the cards already in the game. If your card has a simple trait, there is probably a few close counterparts already in the base game to look at. If you are planning to make the most mind-bending trait, then you should look at more than just a few cards. 



## Initiate

Open the game, start a run, and type in the command `map Initiate`. [Alternatively, using the Unity Explorer, you can find the ObjMapper class and manually call the method `MapAllCards()` to make a txt file with all of the information.] This should spit out a series of lines in the debug window (the separate that's opens with the modded version of the game). With slight changes (ObjMapper is constantly changing), the mapping looks something like this:

<img align="left"  img width="160" height="240" alt="image" src="https://github.com/user-attachments/assets/6d38af09-206c-492b-a822-3a23455414ab" />

```
============
Initiate (Initiate)
At the start of combat, gain *BI**Pink*+1 Faith*CE**BIE*

Keys: Permanent[1, Generator[1, EarlyFaith[1,
-[SK]Mark_Skill(Faith): PreCombat[1, Trait[1,
-|[T]Targeting_ToSelf: 
--[SG]Signal_FateChange: Target[1, Value[1, NumberEffect[1,
--|"[Source] gains *Pink*+[Value1] Faith*CE*"
--[SG]AnimEffect(AE_Faith):Target[0,
--[SG]Signal_AddActingDelay: Target[0, DelayScale[0.5,
--[SG]SoundFX(Faith):Target[0,
-[ST]Mark_Status_ConditionalValue(StartEffect): Permanent[1, PositiveValue[1, Trait[1,
```

We will read this line by line.

### Basic Card Info

`Initiate (Initiate)`: This is the internal name of the card with its title in parentheses "()".

`At the start of combat, gain *BI**Pink*+1 Faith*CE**BIE*`: This is the description on the card. Note that it uses some text formatting codes. These codes will come in pairs and can be recognized by their surrounding asterisks "*".

- `*BI*`: Bold and Italics
- `*Pink*`: Pink Text Color
- `*CE*`: (Color End) Revert Text Color (back to white)
- `*BIE*`: End Bold and Italics

`Keys: Permanent[1, Generator[1, EarlyFaith[1,`: Every object we see on a card will have several tags known as **keys**. These are the keys the card itself is tagged with. Each key stores a number (if a key doesn't exist, the number it stores is assumed zero). Each key's meaning is context-dependent, but here is what it means what these card keys mean:

- `Permanent[1`: The card is a permanent part of your party (not a summon).
- `Generator[1`: [Possibly Unused Key] This card is marked as a resource generator.
- `EarlyFaith[1`: This card is an early source of faith. This follower will show up much more often when you are low on faith.

 ### Parsing Card Effects

**Card Effects have a tree structure!** The dashes "-" and bars "|" tells you how nested that particular item is. At a glance, you should see be able to see the following:
- Initiate has two items (let's call them children) marked with only one dash "-": one is a [SK]ill and the other is a [ST]atus. 
- The [SK]ill has 5 children (those directly below it with "--" or "-|"): 1 [T]argeting and 4 [SG] (signals). 
- One of these [SG]nals has something extra info as a children, but it has no designation.

Once you can recognize that, we can continue.

`-[SK]Mark_Skill(Faith): PreCombat[1, Trait[1,`: This is the start of a skill. **(1) When a condition is met**, a skill will **(2) target a card**, and then **(3) do something**. We will know more about it as we parse its children. The keys should tell you (1), its child targeting tells you (2), and its signals tell you (3). This skill's keys tell the following:
- `PreCombat[1`: This skill will activate before the start of combat. All "trigger" keys will be provided in the [footnotes](#footnotes).
- `Trait[1`: This skill is part of the card's trait. This tag is useful for other cards such as Fractured Aspect.

`-|[T]Targeting_ToSelf: `: Every skill needs a targeting. Targetings selects a single* card to be the target. Based on the name, this targeting targets the user. There are no keys here because there is nothing more to say.

`--[SG]Signal_FateChange: Target[1, Value[1, NumberEffect[1,`: This is a signal. When a skill is activated, all of the signals will perform some small task. Based on its class name `Signal_FateChange`, this signal gives you faith.
- `Target[1`: A signal can either be applied to the user or the target (they are both the same in this case). 1 applies to the target, 0 applies to the user.
- `Value[1`: The signal will provide 1 faith.
- `NumberEffect[1`: A visual effect above the follower will appear to tell the player they have gained faith.

`--[SG]AnimEffect(AE_Faith):Target[0,`: This signal performs the an animation on the card. Some signals require a specific key or value to even operate. If this happens for a signal, that information will be located in parentheses.
- `AE_Faith`: This is the animation for the card to gain faith (a pink symbol appears on the card). A list of all used animations is provided in the [footnotes](#footnotes).
- `Target[0`: This signal is applied to the user.

`--|"[Source] gains *Pink*+[Value1] Faith*CE*"`: The above animation effect signal will print something in the log when applied.

`--[SG]Signal_AddActingDelay: Target[0, DelayScale[0.5,`: This signal provides a delay before processing the next card or card effect. It does NOT delay its sibling signals though.
- `Target[0`: This signal is applied to the user.
- `DelayScale[0.5`: This is the default amount of delay for effects. At some point, 0.5 became a misnomer and actually reflects a delay scale of 0.75. Warning: 0.49 and 0.51 are still 0.49 and 0.51 respectively.

`--[SG]SoundFX(Faith):Target[0,`: This signal performs the faith sound effect. This is the last child of the skill.

`-[ST]Mark_Status_ConditionalValue(StartEffect): Permanent[1, PositiveValue[1, Trait[1,`: Statuses do a wide variety of things that we will not get into in this tutorial. This one merely says that this card has a StartEffect. This is useful for effects that only target cards with start effects (Ex. Ritualist for death effects).
- `StartEffect`: This is the name of the mark.
- `Permanent[1`: This effect will not be removed at the end of combat.
- `PositiveValue[1`: This value can only be positive. [Verification needed]
- `Trait[1`: This is tied to the card's effect in some way.

This is a lot to take in. Once you understand the structure of a card effect, implementing your own should be much easier.

Here are two more cards with simple effects if you want some more practice. 

## Templar

Can you guess what `InvokeChannel[1.5` should mean?

<img align="left"  img width="160" height="240" alt="image" src="https://images.steamusercontent.com/ugc/17891683078262713799/32F4FB5276D578D994C11CABA5356F7AD472C4C4/" />

```
============
Templar (Templar)
After each attack, gain *BI**Red*+1 Attack Damage*CE**BIE* until end of combat

Keys: Permanent[1,
-[SK]Mark_Skill(Buff): InvokeChannel[1.5, Trait[1,
-|[T]Targeting_ToSelf: 
--[SG]Signal_AddStatus: Target[1,
--|"[Source] gains *Red*+[Value1] Attack Damage*CE*"
---[ST]Mark_Status_StatMod(Mod): AddDamage[1, Buff[1,
--[SG]AnimEffect(AE_RedBuff):Target[0,
--[SG]Signal_AddActingDelay: Target[0, DelayScale[0.5,
--[SG]SoundFX(Buff):Target[0,
-[ST]Mark_Status_ConditionalValue(AttackEffect): Permanent[1, PositiveValue[1, Trait[1,
```

## Hoarder

For Hoarder, please ignore the line marked with [C]. This is a [C]ondition that is either unused or skips the card on the first playthrough [Verification needed].

<img align="left"  img width="160" height="240" alt="image" src="https://images.steamusercontent.com/ugc/11721249048993812522/47DEB251CE33C8E3FE8B2B15E29000451F8D4A5D/" />

```
============
Hoarder (Hoarder)
After surviving combat, give a random follower*n**DarkGrey*(dead or alive)*CE* *BI**Green*+1 Health*CE**BIE* permanently

Keys: Permanent[1, Generator[1,
|[C] C_Key(ExtendedDeck): Positive[1, Global[1, MinValue[1, MaxValue[1, RecruitCondition[1,
-[SK]Mark_Skill(Heal): PostCombat[1, Trait[1,
-|[T]Targeting_RandomFriendly: IncludeDeath[1,
--[SG]Signal_AddStatus: Target[1,
--|"[Source] enhances [Target] with *Green*+[Value1] Health*CE*"
---[ST]Mark_Status_StatMod(Mod): Permanent[1, AddLife[1, AutoHeal[1, Buff[1,
--[SG]AnimEffect(AE_GreenBuff):Target[1,
--[SG]AnimEffect(AE_GreenBuff_Empty):Target[0, Priority[-1,
--[SG]Signal_AddActingDelay: Target[0, DelayScale[0.5,
--[SG]SoundFX(Buff):Target[0,
-[ST]Mark_Status_ConditionalValue(SurviveEffect): Permanent[1, PositiveValue[1, Trait[1,
```

# Making a Custom Skill

## MarkFactory and KeyLib

We will introduce two classes from the framework: `MarkFactory` and `KeyLib`. The `MarkFactory` class contains several helper methods for making anything with keys: skills, targetings, signals, etc. The `KeyLib` class contains a collection of commonly used keys to avoid misspellings (which is a real liability with all the keys floating around). Please add the following two lines at the top with your other "using" lines.

```C#
using static ModUtils.KeyLib;
using static ModUtils.MarkFactory;
```

These lines say that any static helper method.fields of `KeyLib` and `MarkFactory` can be used without typing `KeyLib.` or `MarkFactory.`. This will save about 8-12 character per line of code. It is technically optional, but functionally required for a decent workflow.

## Recreating the Initiate Card

If you going to recreate the Initiate without duplication, then you will be glad to know that `MarkFactory` contains a method to make entire arrays of signals, one of which is faith gain! Here is what the code would look like to recreate Initiate:

```C#
//This code should be in or called by the CreateAssets method
ModdedCard.CreateNewCard(this, CardType.Follower)
        .SetName("Initiate", "Initiate")
        .SetDesc(At the start of combat, gain *BI**Pink*+{1} Faith*CE**BIE*)
        .SetStats(1, 3, 3)
        .SetPools("Active") //The real pools are Active, Passive, Aspect, Trinket[Unused], Moth, ManaAspect
        .SetBasePicture("Initiate.png") //Assuming you have the base picture...
        .SetIdeogram("IdeogramWF.png") //And the ideogram...
        .SetPortrait("PortraitLoki.png") //And the portrait...
        .AddKeys("Generator[1", "EarlyFaith[1")
        .AddSkills(
            NewMark<Mark_Skill>("Faith", PRECOMBAT, TRAIT)
                .AddTargeting(NewTargeting<Targeting_ToSelf>())
                .AddSignal(Effect_AddFaith())
        ).AddRelevantTags();
```

All but the last six lines were covered in the previous tutorial (there's a small change in the description, but that will be addressed in footnotes). Those lines contain eight new methods, so we will explain each method as we go.

`AddKeys(params string[] keys)`: This line adds one or more keys to the card. Note: all modded cards start with the key "Permanent[1". In the code above, we add the keys "Generator[1" and "EarlyFaith[1".

`AddSkills(params Mark_Skill[] skills)`: This method adds one or more skills to the card. If there are multiple skills, there are separated with a comma. For our code, we are only adding one (seemingly very long) skill. 

`NewMark<T>(string name, params string[] keys)`: This method creates a new mark (skill/status) but it needs to be specified as "T". Then, we can give the skill/status a name and keys. We want a skill, so T becomes `Mark_Skill`. We name the skill "Faith" and give it the keys POSTCOMBAT and TRAIT, which are `KeyLib`-shortcuts for "PostCombat[1" and "Trait[1".

`AddTargeting(params Targeting[] targetings)`: This method adds one or more targetings to our skill. We only need one targeting for this effect.

`NewTargeting<T>(parmas string[] keys)`: This method creates a new targeting of type T. As we saw in the mapping section T should be `Targeting_ToSelf` and it needs no keys.

`AddSignals(params Signal[] signals)`: This line adds one or more signals to our skill. From what we saw, we need to add four signals, but there is a shortcut...

`Effect_AddFaith(float value=1, float bonusDelay = 0)`: This method creates a group (array) of four signals, all related to gaining faith. We want this effect to gain 1 faith and have the default delay, which is exactly what the default arguments give. So we type `Effect_AddFaith()` without any arguments.

`AddRelevantTags()`: This method will scan the card and add any relevant status tags that it should has (StartEffect, SurvivalEffect, RetriggerEffect, etc.).

And with that, the Initiate recreation is complete!

### What if you did not want to use Effect_AddFaith?

There are helper methods for making signals more manually. In this case, you would some combination of `NewSignal<T>(params string[] keys)`, `NewAnimEffect(string animKey, params string[] keys)`, and `NewSound(string soundKey, params string[] keys)`. You can also look at the implementation for `Effect_AddFaith` for the details of that. The code can be found on this GitHub repo or by using the "Peek Definition" option when right-clicking the method in Visual Studios.

## The Immortal Jellyfish

<img align = "left" img width="300" height="342" alt="Jellyfish" src="https://github.com/user-attachments/assets/21a8087e-6d99-4696-a826-8f2d6007c8ee" />


### Planning

Now, let's make a brand new card. Let's say it is a jellyfish that can never die. But as Moth of Sculpting shows, dying is sometimes its own reward. So instead of not dying, it summons a copy of itself: "When killed, summon a 2/2 copy of this card". As you can guess, this will be very powerful.

We can make this trait a skill. Since it happens "when killed", we should give the skill a OnDeath key. The target should clearly be itself, and `MarkFactory` even has a method called `Effect_SummonCopy` method. 
Remember to look at other card descriptions to know what the convention for wards like summon and colors for stats. 

### Execution

The code will probably look something like this:
```C#
//This code should be in or called by the CreateAssets method
ModdedCard.CreateNewCard(this, CardType.Follower)
        .SetName("Immortal Jellyfish", "Jellyfish")
        .SetDesc("When killed, *BI**Purple*Summon*CE**BIE* a *BI**Red*{2}*CE* / *Green*{2}*CE**BIE* copy of this card")
        .SetStats(2, 2, 0)
        .SetPools("Origin") //Starting follower
        .SetBasePicture("Jellyfish.png") //Assuming you have the base picture...
        .AddSkills(
            NewMark<Mark_Skill>("Immortal", ONDEATH, TRAIT)
                .AddTargeting(NewTargeting<Targeting_ToSelf>())
                .AddSignal(Effect_SummonCopy(false, 2, 2))
        ).AddRelevantTags();
```
Notes
- `Effect_SummonCopy` has 5 parameters but all of them has defaults. We only changed the first 3. 

Now, that we've made easily the 3rd strongest starting follower in the game, time to perform a run with it.

---
<p align=center>
<img width="700" height="330" alt="Screenshot 2026-05-29 234454" src="https://github.com/user-attachments/assets/bce9030b-8171-4300-8ef1-a9903767badb" />

<img width="700" height="324" alt="Screenshot 2026-05-29 235843" src="https://github.com/user-attachments/assets/efdc2325-ff1b-4465-992e-0926571f7909" />
</p>

---

And with that, you have the basics of making a card effect. Please use the footnotes as you see fit.

# Footnotes

## Card Effect Structure

- Card effects are organized as a tree with various different types of vertices. 
- Attacking is a card effect! (card mapping suppresses this fact)
- Card Mappings try to display this as best possible, but they are not perfect.

## Classes used for card effects

- [SK] Skill: Classes that, when activated, apply a collection of signals to the target or itself. Needs at least one targeting and one signal to be effective.
- [ST] Status: Classes that stick on cards to listen and modify incoming and outgoing signals. There are many different status classes and their role overlaps with both skills and signals.
- [SG] Signal: Classes that perform an immediate task before disappearing. Comes in many shapes and sizes. An effect typically requires multiple signals.
- [T] Targeting: Classes that find the best target based on some criteria. Most targetings are self-explanatory.
- [C] Conditions: Classes that can add futher restrictions to skills, targetings, and even recruitment.
- [M] Mediums: Classes that handle applying signals to multiple targets (EX: random damage).

## Keys, KeyBase, and KeyLib

- All the classes above and cards themselves have a `KeyBase` object that holds their tags/keys. 
- Keys are a name and a number separated by a "[". 
- Oftentimes, the number serves a boolean role: 0=false, 1=true. 
- If a keybase does not have a key, the number defaulted to is 0.
- The `KeyLib` class holds a collection of common keys. Using it helps prevent misspellings.

##  Skill Triggers

This is a list of the skill triggers named in the game code. Its `KeyLib` alternative is written first followed by the string it represents after.

- PRECOMBAT_SUPEREARLY => "PreCombat_SuperEarly[1"
- PRECOMBAT_EARLY => "PreCombat_Early[1"
- PRECOMBAT => "PreCombat[1"
- AUTO => "Auto[1"
- AUTO_DEATH => "Auto_Death[1" [Note: card needs a specific key to actually work]
- ENDOFTURN => "EndOfTurn[1"
- ENDOFTURN_DEATH => "EndOfTurn_Death[1"
- POSTCOMBAT => "PostCombat[1"
- POSTCOMBAT_DEATH => "PostCombat_Death[1"
- ONDEATH => "OnDeath[1"

In addition, skill can be triggered by invoking channels via `Signal_InvokeSignal`. Any number can be used for this, but some are meaningful in-game. [Thanks Zitta for the list]

- ON_RECRUIT => "InvokeChannel[0"
- ON_SUMMON => "InvokeChannel[0.2f"
- ON_ATTACK => "InvokeChannel[1"
- AFTER_ATTACK => "InvokeChannel[1.5f"
- AFTER_ATTACKED => "InvokeChannel[1.6f"
- ON_SECOND_ATTACK => "InvokeChannel[2f"
- ON_REMOVE => "InvokeChannel[4"
- ON_REVIVE => "InvokeChannel[5"
- ON_CORE_DAMAGE => "InvokeChannel[7"
- ON_DEFEAT_LOCK_TRIGGER => "InvokeChannel[8"
- ON_REPLACED => "InvokeChannel[9"
- ON_DEFEAT => "InvokeChannel[19"
- ON_VICTORY => "InvokeChannel[20"
- ON_RECRUIT_OVERRIDE => "InvokeChannel[21"
- ON_RECRUIT_RETRIGGER => "InvokeChannel[22"
- ON_INFINITE_REFRESH_END => "InvokeChannel[23"

## Animation Keys
For the `Signal_AnimEffect` class, a string needed to determine what animation should play. Here is a list of the ones that are in the games and a card that uses it:

- AE_FullBuff (Everyone)
- AE_Faith (Initiate)
- AE_RedBuff (Templar)
- AE_YellowBuff (Cleric)
- AE_YellowBuff_Empty (Cleric)
- AE_Special (Duelist)
- AE_GreenBuff (Hoarder)
- AE_GreenBuff_Empty (Hoarder)
- AE_Summon (Hound)
- AE_Faith_Empty (Herald)
- AE_RandomDamage (Zealot)
- AE_RedBuff_Empty (Flagbearer)
- AE_Special_Empty (Ritualist)
- AE_Mana (Delver)
- AE_EnemyGreenBuff (Devouring)
- AE_FaithDrop (Apostle)
- AE_Healing (GoblinPack)
- AE_EnemyRedBuff (Hobgoblin)
- AE_EnemyYellowBuff (CinderQueen)
- AE_EnemyYellowBuff_Empty (CinderQueen)
- AE_EnemyGreenBuff_Empty (Witch)

## Noble and Upgraded Cards
- The noble version of a card has +1 to all numbers in its description.
- This is accomplished by having a separate version of that card available (ex: InitiateNoble).
- Instead of doing that, I made code to auto-generate those as needed. Simply add {} around any numbers in the description. In various part of the card's effect, you need to call `AddNobleKey` to tell the game which internal numbers to change. The `Effect_Blah`-style methods have noble keys in the expected places already.
- The upgraded version of a card is their burnished variant.
- There is no implementation to auto-generate these (or even help) at the moment.

## Cookie-Cutter `MarkFactory` methods

The following are helper methods that create an entire array of signals:
- `Effect_AddFaith(float value = 1, float bonusDelay = 0)`
- `Effect_BuffStats(float damage, float life, bool permanent, bool self = true, float bonusDelay = 0)`
- `Effect_RandomDamage(float damage, float count, float bonusDelay = 0)`
- `Effect_Summon(string summonKey, int numberOfCopies, bool behind = true, float bonusDelay = 0)`
- `Effect_SummonWithStats(string summonKey, float damage, float life, int numberOfCopies, bool behind = true, float bonusDelay = 0)`
- `Effect_SummonCopy(bool copyStats = true, float damage = 0, float life = 0, bool behind = true, float bonusDelay = 0)`

In general, if you want to do something involving card effects, `MarkFactory` has a manual way of doing it. It has too much methods to list out here meaningfully, so refer to the code in this GitHub repo.