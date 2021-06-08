# Addons: SkyBlock
This page contains information on SkyBlock-like items and entities

For this guide you should understand Advanced command mechanics and understand some source code of SharpFunction

### RawText
RawText represents JSON field of text. It is mostly dependant on `Color` enum.
```csharp
// Create a new RawText add fields with formatting to it, and compiles it
RawText txt = new();
txt.AddField("I am a text", Color.Red, RawTextFormatting.Straight, RawTextFormatting.Bold);
txt.AddField("I am another text", Color.Gold, RawTextFormatting.Obfuscated);
```
The problem of RawText, is that it can't have more than one formatting on a single line. Here is where *SuperRawText* comes around.
```csharp
// Creates SuperRawText and auto-compiles it
SuperRawText txt = new();
txt.AddField("I am a text", Color.Red, RawTextFormatting.Straight, RawTextFormatting.Bold);
txt.AddField("I am another text", Color.Gold, RawTextFormatting.Obfuscated);
// It works the same as RawText, but it all will be on one line
```

### Creating custom items
You can easily create and manage skyblock-like items.
```csharp
// Create item
SkyblockItem item = new(ItemType.Sword, ItemRarity.Legendary, "Item name");
// You can then add all the stats
item.Intelligence = 123;
item.Damage = 456;
item.Ferocity = 789;
...
// You can also add description to item
item.AddDescription("Description text", Color.Gray);
// The best part is abilities
// You can add abilities by its own class
ItemAbility abil = new("Ability name", "Ability description ", AbilityType.RightClick, manacost:0, cooldown:0);
// And then you can add the ability on item.
item.Ability = abil;
// Compiling the item
string cmd = item.Compile("minecraft:blaze_rod");
```

### Creating custom entities
Creating custom entities is even easier than items!
```csharp
// Creating entity
SkyblockEntity entity = new("zombie", "Custom Name", maxHP:100, level:1);
// You can then add all the extra stats on mob
entity.CurrentHP = 50;
entity.NoAI = true;
// Compiling entity
e.Compile();
Summon cmd = e.Command;
```
That is the main part you should know about in Skyblock.