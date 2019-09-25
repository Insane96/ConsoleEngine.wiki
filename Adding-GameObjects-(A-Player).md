When run this code will show the "Player"

```C#
static void Main(string[] args)
{
    //Creates a new Player with a set movement speed (5 pixels per second)
    Player player = new Player(5f);

    Engine.Init(48, 24, false, "Cool Game");
    //Adds the player to the list of GameObjects
    Engine.AddGameObject(player);

    //While the Esc key is not pressed
    do
    {
        //Run the Main loop of the engine, updating time, game objects and rendering.
        Engine.MainLoop();
    } while (!Input.IsKeyPressed(Key.Escape));
}
```

A new class that inherits from GameObject
```C#
class Player : GameObject
    {
        float movementSpeed;
        
        //Creates a new player with a size of 1x1 and a "texture" of 'P'.
        public Player(float movementSpeed) : base("player", Vector2.One, Vector2.One, new string[] { "P" })
        {
            this.movementSpeed = movementSpeed
        }

        //Overriding Update, used every frame to update the gameobject
        //When Left is pressed the player moves to the left, on right ... to the right
        public override void Update()
        {
            if (Input.IsKeyPressed(Key.Left)) {
                if (this.pos.Add(-movementSpeed * Time.DeltaTime, 0).GetXInt() >= 0)
                    this.pos = this.pos.Add(-movementSpeed * Time.DeltaTime, 0);
            }
            if (Input.IsKeyPressed(Key.Right)) {
                if (this.pos.Add(movementSpeed * Time.DeltaTime, 0).GetXInt() < Renderer.GetWindowWidth() - this.size.GetYInt())
                    this.pos = this.pos.Add(movementSpeed * Time.DeltaTime, 0);
            }
        }

        //Override Draw to set how this gameobject should be drawn
        //In this case draws the shape (just a P in this case) out of Cyan color 
        public override void Draw()
        {
            for (int x = 0; x < shape.Length; x++)
            {
                for (int y = 0; y < shape[x].Length; y++)
                {
                    if (!shape[x][y].Equals(" "))
                        Renderer.Put(shape[x][y], this.pos.Add(y, x), ConsoleColor.Cyan);
                }
            }
        }

        //Override OnCollision to set how this gameobject will behave when collides with something
        public override void OnCollision(GameObject other)
        {
            base.OnCollision(other);
        }
    }
```

_Disclaimer: This code has not been tested_