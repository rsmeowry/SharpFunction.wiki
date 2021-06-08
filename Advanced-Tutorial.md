# Advanced Tutorial

### Please make sure you understood mechanics of API shown in previous tutorial!

#### Creating commands
**TO UNDERSTAND MOST COMMANDS YOU MUST BE FAMILIAR WITH THEIR MINECRAFT EQUIVALENTS**
Main mechanic of command is creating and compiling.
Most commands require EntitySelector as parameter for initializing. Here are some simple command examples.
```csharp
// /clone command
var clone = new Clone();
clone.Compile(
new Vector3("~0 ~0 ~0"), 
new Vector3("~0 ~30 ~0"), 
new Vector3("^ ^ ^10"), 
CloneParams.Filtered, ExtraCloneParams.None);
// /tp command
var tp = new Teleport(SimpleSelector.@a);
tp.Compile(SimpleVector.Current);
```
Most other commands use the same logic as minecraft commands
