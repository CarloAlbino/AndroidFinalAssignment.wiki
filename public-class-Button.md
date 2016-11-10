# public class Buton

### A class that holds the information and draws the button's image onto the screen
**NOTE:** This class still needs to be updated to be able to change the button image when the button is pressed.

	public class Button {

		private Graphics graphics;
		private Pixmap image;
		private int left, top, right, bottom;
		private int screenLeft, screenTop, screenRight, screenBottom;
		private int srcX, srcY;
		private int srcWidth, srcHeight;
		private int screenWidth, screenHeight;
		private float bgRatio;

		public Button(Graphics GRAPHICS, Pixmap IMAGE, int LEFT, int TOP, int SRCX, int SRCY, int SCREENW, int SCREENH, float BGRATIO)
		{
			graphics = GRAPHICS;
			image = IMAGE;
			left = LEFT;
			top = TOP;
			srcX = SRCX;
			srcY = SRCY;
			srcWidth = IMAGE.getWidth();
			srcHeight = IMAGE.getHeight();
			screenWidth = SCREENW;
			screenHeight = SCREENH;
			bgRatio = BGRATIO;
			SetBottomRight();
			ConvertToScreenCoord();
		}

		// Helper functions
		public int Left() {return left;}
		public int Right() {return right;}
		public int Top() {return top;}
		public int Bottom() {return bottom;}
		public Pixmap GetImage() {return image;}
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
			graphics.drawPixmap(image, left, top, srcX, srcY, srcWidth, srcHeight, screenWidth, screenHeight, bgRatio);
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

		// Set the right and bottom bounds of the button in screen percentage units
		private void SetBottomRight()
		{
			right = left + (int)((float)(100 * srcWidth/ screenWidth) * bgRatio);
			bottom = top + (int)((float)(100 * srcHeight/ screenHeight) * bgRatio);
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
        private static Pixmap playButtonImage;
        private Button playButton;

        // Load the images
        background = g.newPixmap("background.png", Graphics.PixmapFormat.RGB565);
        playButtonImage = g.newPixmap("ready.png", Graphics.PixmapFormat.ARGB4444);

        // Get the background to screen ratio
        bgToScreenRatio = (float)g.getHeight() / (float)background.getHeight();

        // Create a button, place it at 10% from the left of the screen and 25% from the top of the screen
        playButton = new Button(g, playButtonImage, 10, 25, 0, 0, g.getWidth(), g.getHeight(), bgToScreenRatio);
    }

    // Present renders the screen and runs every frame
    public void present(float deltaTime)
    {
        playButton.Draw();
    }

### Detecting a click on a button
**Example continued from above:**
    
    public void update(float deltaTime) 
    {
        List<Input.TouchEvent> touchEvents = game.getInput().getTouchEvents();

        int len = touchEvents.size();
        for (int i = 0; i < len; i++)
        {
            Input.TouchEvent event = touchEvents.get(i);
            if(event.type == Input.TouchEvent.TOUCH_UP)
            {
                if(playButton.IsInBounds(event))
                {
                    // Do a thing
                    return;
                }
            }
        }
    }

