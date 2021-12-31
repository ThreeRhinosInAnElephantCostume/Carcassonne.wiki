# Style

The following style conventions are based on [the official Microsoft coding conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions). It might be worth reading the Microsoft conventions before reading the project's conventions. 

## Formatting
Braces should always be placed on a new line, everything should be indented using 4 spaces (any IDE worth a damn will do that automatically).
An automatic formatter (see README.md) should be used to ensure compliance with other rules, though generally the Microsoft conventions apply.
```csharp
// NodeType.cs
public static string GetTypeAbrv(NodeType type)
{
    return type switch
    {
        NodeType.FARM => "F",
        NodeType.ROAD => "R",
        NodeType.CITY => "C",
        _ => "!",
    };
}
```


## Naming
Unless stated otherwise  (read on), all names should default to `PascalCase`.
Private and protected fields **and properties** should use `_underscoredCamelCase`. 
Local variables and arguments should use `lowercase` or `lower_snake_case`(for more complex names).
```csharp
// GameAgent.cs
public abstract class GameAgent
{
    protected Game _game;
    public string Name { get; set; }
    public GameEngine.Player Player { get; protected set; }
    public PlayerType Type { get; protected set; }
    public Color BaseColor { get; set; }
    protected void ExecuteAction(GameEngine.Action action)
    {
        _game.AgentExecute(this, action);
    }
    protected void ExecuteImplied()
    {
        _game.AgentExecuteImplied(this);
    }
    public GameAgent(Game game, string name, PlayerType type, GameEngine.Player player)
    {
        this._game = game;
        this.Name = name;
        this.Player = player;
        this.Type = type;
        if (player.ID >= Game.PlayerColors.Length)
            BaseColor = Game.PlayerColors.Last();
        else
            BaseColor = Game.PlayerColors[player.ID];
    }
}
```
Constants and Enum values should use `UPPER_SNAKE_CASE`. Do note that "constants" needn't be declared with `const` - some `public readonly static` members are considered to be constants.
```csharp
// NodeType.cs
public enum NodeAttributeType
{
    ERR = 0,
    CITY_BONUS,
    NEAR_CITY
}
```
```csharp
// Constants.cs
public const float TILE_SIDE_LENGTH = 1.0f;
public static readonly Godot.Vector2 TILE_SIZE = new Godot.Vector2(TILE_SIDE_LENGTH, TILE_SIDE_LENGTH);
```

# Code

## Offensive programming

Your code should follow the principles of [offensive programming](https://en.wikipedia.org/wiki/Offensive_programming). You want your code to [fail fast](https://en.wikipedia.org/wiki/Fail-fast) and fail consistently whenever an invalid state is entered.
### Assert everything

Whenever you make assumptions about the state of the program or the input at the beginning of a function, consider enforcing it with an assertion. The `Utils` library contains an assortment of functions created for that purpose, chief of all `Assert`. Do not correct or tolerate invalid inputs to your functions and **never do silent null-checks** — if your function expects a variable to not be null, it should throw an exception if it receives one.

Here's an extreme example from `Graph.cs` — A part of the code-base that deals with a lot of complex constructs that can fail in difficult to debug ways, and thus uses a lot of assertions to catch errors early.

```csharp
// Graph.cs
void AddConnection(Tile.Connection c)
{
    Assert(c != null && c.INode != null);
    Assert(c.INode.Graph == this);
    Assert(c.INode.Type == Type);
    Assert(!Connections.Contains(c));

    MakeDirty();

    Connections.Add(c);
}
public void AddNode(InternalNode n, bool addconnections = true)
{
    Assert(n != null);
    Assert(!Nodes.Contains(n));
    Assert(n.Type == Type);

    MakeDirty();

    n.Graph = this;
    Nodes.Add(n);
    if (addconnections)
    {
        foreach (var it in n.Connections)
            AddConnection(it);
    }
    AddUniqueTile(n.ParentTile);
}
```

Note that in case of `AddConnection` adding a null connection could cause a fault in a completely unrelated routine, potentially after many moves and minutes of gameplay. 

### Serializable enums

Enums that are meant to be serialized should have a value of `ERR=0`, the presence of which should trigger an assertion failure. This makes various serialization/deserialization errors easier to catch. A similar principle can be applied to whole classes and structs.

### User input

User input (for instance, anything typed in a textbox) should be considered to be **erroneous unless proven otherwise**. Your code should always verify it, and failing that, discard it. This should extend to anything loaded from `user://` filesystem. It is assumed that `res://` cannot be influenced by the user.

## Use Utils

[Carcassonne-Utils](https://github.com/ThreeRhinosInAnElephantCostume/Carcassonne-Utils/) contains utilities for interacting with Godot's API and abstracting away common scenarios like working with enums, indexes, filesystems, and much more. 

Standouts include:

- `Assert` — Use it.
- `AbsMod` — A modulo function that 'underflows' and always returns positive values. This is useful when for instance, dealing with indexing. - `list[AbsMod(indx-1, list.Count)]` — for the value of indx=0 will return the last value of the list.
- `RepeatN` — Repeats a given function n times, very useful when combined with lambdas.
- `EnumNext`, `EnumPrev` — useful for iterating over enums
- `ConcatPaths` — For combining paths without worrying about edge cases.
- `SerializeStruct, `DeserializeStruct` — For serializing to and from JSON (relatively) painlessly. 
- `Defer` — Call-deferred that works with lambdas.
## Use LINQ and other C# goodness

Make use of LINQ, IEnumerable methods, pattern matching, and other C#-specific features.

## Interacting with Godot

Godot's API was designed with interacting with its built-in scripting language (GDScript) in mind. GDScript is a scripting language with conventions that differ greatly from those seen in C#. Some things (like custom Resources and some advanced Export functionality) don't work very well with C#. 

When using `CallDeferred` or `Connect`, use the `nameof` keyword to avoid potential errors and make refactoring easier: 

```csharp
//
CallDeferred(nameof(DequeDeferred));
//
_area.Connect("mouse_entered", this, nameof(MouseEntered));
```

When using `GetNode<>`, use full paths. Install the Godot Extension to get automatic path completion in-editor:
```csharp
// The paths were auto-completed by the extension, only the last name was necessarily unique.
_playerPoints.Add(GetNode<Label>("CanvasLayer/GameUIRoot/HBoxContainer/MainInfoContainer/Player1Container/Player1StatusContainer/PointsContainer/PointsPlayer1"));
_playerPoints.Add(GetNode<Label>("CanvasLayer/GameUIRoot/HBoxContainer/MainInfoContainer/Player2Container/Player2StatusContainer/PointsContainer/
_playerPoints.Add(GetNode<Label>("CanvasLayer/GameUIRoot/HBoxContainer/MainInfoContainer/Player3Container/Player3StatusContainer/PointsContainer/PointsPlayer3"));
_playerPoints.Add(GetNode<Label>("CanvasLayer/GameUIRoot/HBoxContainer/MainInfoContainer/Player4Container/Player4StatusContainer/PointsContainer/PointsPlayer4"));
_playerPoints.Add(GetNode<Label>("CanvasLayer/GameUIRoot/HBoxContainer/MainInfoContainer/Player5Container/Player4StatusContainer/PointsContainer/PointsPlayer5"));
```



# Performance

## DON'T BLOCK THE MAIN THREAD

The most important metric of your code's performance is frames-per-second. The best way to limit your code's impact on the main thread is to run it on a different thread. Remember that a lot of thread management can be abstracted away by `ThreadPool`. 

## Filesystem is slow
Don't load files (and preferably, don't interact with the filesystem at all) on the main thread. IO operations are 3+ orders of magnitude shorter than regular memory reads, sometimes spiking by another couple of orders. Remember: Some people still use spinny drives! 

## Don't `_Process` more than it's strictly necessary

Consider using callbacks, hooks, and pre-computing as much as you can up-front. Ruining performance by overusing `_Process` is a death by a thousand cuts: Once it becomes an issue, every entity using `_Process` is partially responsible, thus necessitating massive rewrites. 
