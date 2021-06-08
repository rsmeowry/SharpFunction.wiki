# Advanced pre-tutorial

## Creating commands from classes

In SharpFunction, `ICommand` interface is leader of the command hierarchy, and all commands inherit from it.
To create command, you have to import `SharpFunction.Commands.Minecraft`.
However, to start creating commands you should understand some basics first.

### Command related object
#### Command Compiling
SharpFunction uses command compiling, to turn data structures into minecraft command string. Most commands and related objects have
`Compile(params)` methods, either returning Compiled string, or saving it in `Compiled` variable.
#### Command Modules
Command modules are collection of multiple commands, and are used by FunctionWriter to bulk write commands.
```csharp
// Create a module
CommandModule module = new();
// Append pre-compiled commands
module.Append(command1, command2, ...);
// You can also append one command at a time, which is obsolete and probably, will result in a crash
module.Append(command1);
module.Append(command2);
// After finishing your module, pass it to FunctionWriter to write all commands
writer.WriteCommand(module, "function_name");
```
#### Entity Selectors
Entity Selectors are selectors used to... well... select entities.
For example, `@p`, or `@e` are entity selectors.
In SharpFunction everything is a bit more complex. Selectors are dependant on `Selector` enum and `SelectorParameters` struct.
Here is an example: 
```csharp
// This example creates a selector, that will select all armor stands with name "Test"
// Equal to Minecraft's @e[type=minecraft:armor_stand,name=Test]
SelectorParameters par = new("name", "Test", "type", "minecraft:armor_stand");
EntitySelector sel = new(Selector.AllEntities, par);
```
#### Vector
Vector is 3D position in game. It is represented by `Coordinate` and `Vector3` structs.
Example:
```csharp
// These examples will create the same vectors but in different ways
// Note that "~ ~ ~" will throw an exception!
var _1 = new Vector3("~0 ~13 ~54,3");
// Clones from _1
var _2 = new Vector3(_2);
var _3 = new Vector3(0, 13, 54.3, relative:true);

var x = new Coordinate(0, relative:true);
var y = new Coordinate(13, relative:true);
var z = new Coordinate(54.3, relative:true);
var _4 = new Vector3(x, y, z);
```

#### API Simplification
SharpFunction has some simplifications to help.
```csharp
// Vector3 simplification, equal to ~ ~ ~
Vector3 Here = SimpleVector.Current;
// Selector simplification
EntitySelector _1 = SimpleSelector.@p; // @p
EntitySelector _2 = SimpleSelector.@a; // @a
EntitySelector _3 = SimpleSelector.@e; // @e
...
```

After you understood all of these mechanics, you can proceed to Advanced Tutorial