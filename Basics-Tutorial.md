# Simple tutorial for starters

## Creating a new Minecraft datapack
```csharp
// Create project
Project project = new Project("name of project", "path where project will be created");
// Initialize project
project.Generate()
```
After that, SharpFunction will generate all needed folders and pack.mcmeta.
Optional:
```csharp
// Create project
Project project = new Project("name of project", "path where project will be created");
// Change description of project
project.Description = "Description";
// Change format (mc version) of project.
project.Format = PackFormat.DotSixteen; // or any other
// Initialize project
project.Generate()
```
### Writing functions for datapack
After initializng project you can start using `FunctionWriter` class.
```csharp
// Create writer 
FunctionWriter writer = project.Writer;
// Create subcategory for functions
writer.CreateCategory("optional_category");
// Create a function
writer.CreateFunction("function_name");
// After creating function you can start writing commands
writer.WriteCommand("command as string", "function_name");
```
This is the end of the basics tutorial. If you want to proceed with commands, go to Advanced Tutorial.