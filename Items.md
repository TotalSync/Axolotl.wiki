Items are an one of the basic starting points in RoR2. Instead of opting for using a library to do most of the heavy lifting for me, I decided it would be a good idea to write a wrapper for myself. Perhaps this is my Engineer showing. Please note that Items and Equipment are very different things.

Items are composed of a number of important component:
1. Language Tokens
2. Item Display Rules (IDRs)
3. Hooks
4. Functionality
5. Model
6.	Image
7. Item Tier
8. Unlockable Def

![An image of a new ItemDef](https://github.com/TotalSync/Axolotl/blob/main/src/img/itemdef.png?raw=true)

Creating a new ItemDef from thunderkit will yield the shown data above. The first thing you notice is the Tier, and tokens. Most of these spaces are self-explainator. Do note, that for any Language Token, the convention is to follow this format: `[MODPREFIX]_[ITEMFUNCTION]_[TYPETAG]` as an example, for the Item, Greedy Milk, its pickup token looks like: `AXOLOT_HEALTH_PER_LEVEL_PICKUP`. These tokens are used with R2API to replace the token name itself, with the appropriate text needed. I am currently transitioning to a new way of managing Language Tokens, so I will not include much here. Also do note, that when creating the language file strings, you can use RoR2's [styling](https://github.com/risk-of-thunder/R2Wiki/wiki/Style-Reference-Sheet) to help bring your items alive.


Another powerful tool in this is the bool `hidden`. This prevents the item from showing up on the players item bar at the top. I will expound upon this in the [Starglass](#Starglass) section.

### IDRs
IDRs are the next big topic. IDRs determine how items are shown on the player. These can be a bitch to do by hand. Thankfully KingEnderBrine made a lovely [helper mod](https://thunderstore.io/package/KingEnderBrine/ItemDisplayPlacementHelper/) for this.

Without getting into the full scope of IDRs, I will include a snippet of a single rule to give you a general idea of how they work.
```cs
idr.Add("mdlCommandoDualies", new RoR2.ItemDisplayRule[]
{
    new ItemDisplayRule
    {
        ruleType = ItemDisplayRuleType.ParentedPrefab,
        followerPrefab = ItemBodyModelPrefab,
        childName = "HandR",
        localPos = new Vector3(-0.19528F, 0.07389F, -0.17651F),
        localAngles = new Vector3(58.02077F, 167.347F, 93.26147F),
        localScale = new Vector3(0.05F, 0.05F, 0.05F)
    }
});
```
IDRs suck, but they add a lot to the game. I would suggest taking them seriously, and setting aside time to do them.

I personally had issues loading IDRs with my items. So instead of using the entire method ThunderKit suggest, I instead modified their code and ripped most of the data from it. Once I achieved that, I was able to use ItemAPI to instance all of my items, with the appropriate IDRs attached.

```cs
foreach (var item in ContentPackProvider.serializedContentPack.itemDefs)
{
   Log.LogInfo("Finding: " + item.nameToken);
   var ind = item_list.FindIndex(x => x.id == item.nameToken);
   var ban = item_ban_list.FindIndex(x => x == item.nameToken);
   if (ban == -1)
   {
       if (ind == -1 || item_list[ind].id != item.nameToken)
       {
           Log.LogWarning(nameof(Awake) + " Item Add Loop " + ": " + item.nameToken + " No IDR defined, or item is not in list.");
           Log.LogWarning("Index: " + ind + ". If this number is negative, then all is working normal.");
           ItemAPI.Add(new CustomItem(item, (ItemDisplayRuleDict)null));
       }
       else
       {
           ItemAPI.Add(new CustomItem(item, item_list[ind].idr));
       }
   }
   else
   {
       Log.LogMessage("Skipping " + item.nameToken + " because it was banned in the config.");
   }
}           
```
The essence of what I am doing here, is I am meshing with my config system, and determining which items are outright disabled by them. If they are disabled, I skip them. If not, and I do not find an IDR in my own instance of an item, then I intialize the item with a `null` IDR. If I find an IDR, I load the item with my own IDR. I did this because I could not find a way to edit IDRs before after initialization.

### Hooks
Hooks are the next important topic. A hook is a part in code which allows multiple functions to be called from one event firing. When the event is triggered, all of the hooked functions fire. This is used to tie in the functionality of our code. How would we run our code otherwise? We can't just `while(true)` and move on with our lives. Most items will hook on the `RoR2.CharacterBody.RecaculateStats` function if the item is a base stat boost like Soldiers Syringe. Even with a bit of extra functionality, if you need to modify stats, you most likely will need a hook here. A part of making an item is determining what hooks you will need to use in order to achieve your goals.

Hooks can be written a few different ways. I use a number of different types in my code. The first way is by using a lamda (anonymous) function. Additionally in this example, I am using the On.[] Hook method. This is provided by MHOOK, and it can be used to prevent calling of the original function.
```cs
On.RoR2.CharacterBody.RecalculateStats += (orig, self) =>
   {
      //Functions to be called.
      orig(self);
   };
```
This method is useful if you have a few lines of code you want to add to a function. Do note, that you must include the appropriate arguements for the function to fire properly, as some events will send data with them when they trigger. This can cause issues if the data that is sent is static. This issue in particular broke a good bit of my code. orig here is a reference to the original function that was going to be called, and self is the object, in this instance CharacterBody, which is calling this function.

The second method is to just hook a whole pre-built function onto the even:
```cs
RoR2.CharacterBody.RecalculateStats += SomeFunction;
```
Do note that the function here is technically now a delegate. I don't fully understand the differences yet, but I know there are some important differences. This delegate must have the same arguements as the data that is being sent with the function. Additionally you can unhook a function from an eveny by useing the `-=` instead of the `+=`.

### Functionality

This part is where most of the work will be left up to you the programmer. This is the part where you made the item do the do. You *make* the item work. I can't be of much help on this front, and I would even go so far as to say, I shouldn't help too much here so you can become your own mod dev. A bit of tough love, but this is what it is all about. Making the mod do what you want. Just don't forget to set up the appropriate hooks to call the functions that you make for your items.

### Model, Image, & ItemTier

These are pretty self explainitory. Make a model, import it to Unity. Take the model, and make it into a prefab. Then assign the prefab into the itemDef. The same goes with the image. The only difference here is that you need to select the imported image and convert it into a sprite.

### Unlockable Defs

These are something that I have not dealt with yet. I will probably cover these more in the Survivor section when I get to that point.

### Greedy Milk

This item is relatively simple. It increases the amount of health you gain per level. There is nothing else special about this item. No weird work-arounds. Just, Item.

### Starglass

This item, like I mentioned earlier, actually uses two hidden helper items which count kills and also act as tallies for how many damage stacks a character has. This convention is actually quite similar to how infusion works.

### Teleporter Battery

This item works a little different than the other two as it doesn't have an IDR. In fact, I spawn a custom object in world on the Teleporter similar to how Lepton Daisy does. This is done in my `spawnItemDisplay()` function in its file.