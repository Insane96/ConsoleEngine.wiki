When run this code will create an empty Console Window with set Size and Title

```C#
static void Main(string[] args)
{
    //Initializes the engine by giving the Window Width and Height, if the cursor should be hidden and the Window Title
    Engine.Init(48, 24, false, "Cool Game");

    //While the Esc key is not pressed
    do
    {
        //Run the Main loop of the engine, updating time, game objects and rendering.
        Engine.MainLoop();
    } while (!Input.IsKeyPressed(Key.Escape));
}
```