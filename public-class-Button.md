### A class that holds the information and draws the button's image onto the screen

**NOTE:** The pressed/not pressed states are purely for aesthetics purposes.  If there is no pressed art, pass in the normal art twice. (Carlo's note: a second constructor should probably be created)

[**Create and draw a button example**](https://github.com/CarloAlbino/AndroidFinalAssignment/wiki/public-class-Button#creating-and-drawing-a-button)

[**Detect a touch example**](https://github.com/CarloAlbino/AndroidFinalAssignment/wiki/public-class-Button#detecting-a-click-on-a-button)

**Import:** import com.robomigos.squadgames.robomigos.Button;

	public class Button {

		private Graphics graphics;          // Reference to graphics
		private Pixmap imageNormal;         // Image of the button in a normal state
		private Pixmap imagePressed;        // Image of the button in a pressed state
		private int left, top, right, bottom;   // The bounds of the button in screen percentage
		private int screenLeft, screenTop, screenRight, screenBottom;   // The bounds of the button in pixels
		private int sourceX, sourceY;             // The start point of the button's image on the PNG (used for sprite sheets)
		private int sourceWidth, sourceHeight;    // The width and height of the image on the PNG
		private int screenWidth, screenHeight;  // Screen dimensions
		private float bgRatio;              // The background to screen ratio
		private boolean isPressed;          // Is the button pressed?

		public Button(Graphics g, Pixmap normal, Pixmap pressed, int l, int t, int srcX, int srcY, int screenW, int screenH, float ratio)
		{
			graphics = g;
			imageNormal = normal;
			imagePressed = pressed;
			left = l;
			top = t;
			sourceX = srcX;
			sourceY = srcY;
			sourceWidth = normal.getWidth();
			sourceHeight = normal.getHeight();
			screenWidth = screenW;
			screenHeight = screenH;
			bgRatio = ratio;
			SetBottomRight();
			ConvertToScreenCoord();

			isPressed = false;
		}

		// Helper functions
		public int Left() {return left;}
		public int Right() {return right;}
		public int Top() {return top;}
		public int Bottom() {return bottom;}
		public Pixmap GetImage() {return imageNormal;}
		public int GetWidth()
		{
			return screenRight - screenLeft;
		}
		public int GetHeight()
		{
			return  screenBottom - screenTop;
		}

		// Draw the button onto the screen
		public void Draw()
		{
			if(isPressed)   // If the button is held down
			{
				graphics.drawPixmap(imagePressed, left, top, sourceX, sourceY, sourceWidth, sourceHeight, screenWidth, screenHeight, bgRatio);
			}
			else            // If the button is normal
			{
				graphics.drawPixmap(imageNormal, left, top, sourceX, sourceY, sourceWidth, sourceHeight, screenWidth, screenHeight, bgRatio);
			}
		}

		// Update the position of the button, this can be used to create a moving button
		// or to reuse the same button on different parts of the screen
		public void UpdatePosition(int x, int y)
		{
			left = x;
			top = y;
			SetBottomRight();
			ConvertToScreenCoord();
		}

		// Check if a touch is in the button's bounds
		public boolean IsInBounds(Input.TouchEvent event)
		{
			if (event.x > screenLeft && event.x < screenRight - 1 &&
					event.y > screenTop && event.y < screenBottom - 1)
				return true;
			else
				return false;
		}

		// Pass in if the button is pressed or not
		public void Pressed(boolean b)
		{
			isPressed = b;
		}

		// Set the right and bottom bounds of the button in screen percentage units
		private void SetBottomRight()
		{
			right = left + (int)((float)(100 * sourceWidth / screenWidth) * bgRatio);
			bottom = top + (int)((float)(100 * sourceHeight / screenHeight) * bgRatio);
		}

		// Convert the screen percentage units of the bounds to screen coordinates
		private void ConvertToScreenCoord()
		{
			screenLeft = (int)((left * 0.01f) * screenWidth);
			screenRight = (int)((right * 0.01f) * screenWidth);
			screenTop = (int)((top * 0.01f) * screenHeight);
			screenBottom = (int)((bottom * 0.01f) * screenHeight);
		}

	}

***

### Creating and drawing a button
**Example:**
    
    public Screen
    {
        Graphics g = game.getGraphics();
        private static Pixmap startButtonNormal;  // Button image in normal state
        private static Pixmap startButtonPressed; // Button image in pressed state
        private Button startButton;

        // Load the images
        background = g.newPixmap("background.png", Graphics.PixmapFormat.RGB565);
        startButtonNormal = g.newPixmap("readyNormal.png", Graphics.PixmapFormat.ARGB4444);
        startButtonPressed = g.newPixmap("readyPressed.png", Graphics.PixmapFormat.ARGB4444);

        // Get the background to screen ratio
        bgToScreenRatio = (float)g.getHeight() / (float)background.getHeight();

        // Create a button, place it at 10% from the left of the screen and 25% from the top of the screen
        startButton = new Button(g, startButtonImage, startButtonPressed, 33, 50, 0, 0, g.getWidth(), g.getHeight(), bgToScreenRatio);

    }

    // Present renders the screen and runs every frame
    public void present(float deltaTime)
    {
        startButton.Draw();
    }

### Detecting a touch on a button
**Example continued from above:**
    
    public void update(float deltaTime) 
    {
        List<Input.TouchEvent> touchEvents = game.getInput().getTouchEvents();

        int len = touchEvents.size();
        for (int i = 0; i < len; i++)
        {
            Input.TouchEvent event = touchEvents.get(i);

            if(event.type == Input.TouchEvent.TOUCH_DOWN)
            {
                if(startButton.IsInBounds(event))
                {
                    startButton.Pressed(true);  // Set the button to pressed, the actual logic happens during TOUCH_UP
                }
            }

            if(event.type == Input.TouchEvent.TOUCH_UP)
            {
                if(startButton.IsInBounds(event))
                {
                    // Start the game
                    return;
                }
            }
        }
    }

