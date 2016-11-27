## The NumberDisplay class displays numbers passed into it in the form of strings.

It contains similar members and functions as the Button class. (Carlo's note: Button and NumberDisplay should really be children of the same class.  Perhaps a UIDisplay class)

Similar to the Button class most of the information needed is passed in through the constructor when initializing the NumberDisplay.  The actual number and font size are passed into the Draw method allowing changes every tick.

**Import:** import com.robomigos.squadgames.robomigos.NumberDisplay;

**See Below for a usage example**

	public class NumberDisplay {
		private Graphics graphics;
		private Pixmap numberFont;
		private int left, top, right, bottom;
		private int screenLeft, screenTop, screenRight, screenBottom;
		private int srcX, srcY;
		private int srcWidth, srcHeight;
		private int screenWidth, screenHeight;
		private float bgRatio;
		private int charW;        // Width of the characters
		private int numberLength; // Length of the number (number of characters)
		private int fontSize;     // Size of the font

		public NumberDisplay(Graphics GRAPHICS, Pixmap FONT, int LEFT, int TOP, int SRCX, int SRCY, int SCREENW, int SCREENH, float BGRATIO)
		{
			graphics = GRAPHICS;
			numberFont = FONT;
			left = LEFT;
			top = TOP;
			srcX = SRCX;
			srcY = SRCY;
			srcWidth = FONT.getWidth();
			srcHeight = FONT.getHeight();
			screenWidth = SCREENW;
			screenHeight = SCREENH;
			bgRatio = BGRATIO;
			SetBottomRight();
			ConvertToScreenCoord();
			charW = (int)Math.ceil((float)FONT.getWidth()/11.0f); //11 characters "0123456789."
			numberLength = 1;
			fontSize = 1;
		}

		// Helper functions
		public int Left() {return left;}
		public int Right() {return right;}
		public int Top() {return top;}
		public int Bottom() {return bottom;}
		public Pixmap GetImage() {return numberFont;}
		public int GetWidth()
		{
			return screenRight - screenLeft;
		}
		public int GetHeight()
		{
			return  screenBottom - screenTop;
		}

		// Draw the number onto the screen
		public void Draw(String number, int size)
		{
			fontSize = size;        //
			SetBottomRight();       // Update dimensions
			ConvertToScreenCoord(); //

			int len = number.length();
			numberLength = len;

			int numXPos = screenLeft;
			for(int i = 0; i < len; i++)
			{
				char character = number.charAt(i);

				if(character == ' ')    // If there is a space
				{
					numXPos += charW;       // charW is gotten in the constructor
					continue;
				}
				int newSrcX;
				int srcWidth;
				if(character == '.')    // If there is a period
				{
					newSrcX = charW*10;      // x10 because we need the length of the 10 previous characters
					srcWidth = charW/2;      // '.' is half the width of the number characters
				}
				else                    // If there is a number
				{
					newSrcX = (character - '0') * charW;
					srcWidth = charW;
				}

				graphics.drawNumber(numberFont, numXPos, screenTop, newSrcX, 0, srcWidth, srcHeight, fontSize);

				numXPos += srcWidth * fontSize;
			}
		}

		// Set the right and bottom bounds of the text in screen percentage units
		private void SetBottomRight()
		{
			right = (left + ((int)((float)(100 * srcWidth/ screenWidth) * bgRatio) * numberLength)) * fontSize;
			bottom = (top + (int)((float)(100 * srcHeight/ screenHeight) * bgRatio)) * fontSize;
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

## Creating and drawing a NumberDisplay object

**Example:**
Read the comments for an explanation of what to do.

	public class NewScreen extends Screen {

		// Screen's member variables
		
		// Background
		private static Pixmap background;
		
		// For numbers
		private Pixmap numberFont;	// The PNG of the numbers
		private NumberDisplay scoreDisplay;	// The NumberDisplay object
		
		// Player's score
		private int score;
		
		// Time
		private float time;
		
		// The screen's constructor
		public NewScreen(Game game)
		{
			super(game);
			Graphics g = game.getGraphics();

			// Load the bitmaps
			background = g.newPixmap("MenuBackground.png", Graphics.PixmapFormat.RGB565); 
			numberFont = g.newPixmap("numbersBlack.png", Graphics.PixmapFormat.ARGB4444);
			
			// Get the background to screen ratio
			bgToScreenRatio = (float)g.getHeight() / (float)background.getHeight(); // Have this line in each screen constructor after background is set
			
			// Here set the position of the NumberDisplay, like other images it takes in the top and left screen percentages
			// In this case at 25% from the left and 90% from the top
			scoreDisplay = new NumberDisplay(g, testFont, 25, 90, 0, 0, g.getWidth(), g.getHeight(), bgToScreenRatio);
		}
		
		@Override
		public void update(float deltaTime) {
			time += deltaTime;
			
			if((int)time % 2 == 0)
			{
				score++;	// Add 1 to the score every time the time is divisible by 2
			}
		}
		
		@Override
		public void present(float deltaTime) {
			Graphics g = game.getGraphics();
			g.drawPixmap(background, 0, 0, 100, 100, 0, 0, background.getWidth(), background.getHeight(), g.getWidth(), g.getHeight());
			
			// Draw the number
			scoreDisplay.Draw(Integer.toString(score), 3); // Convert the score to a string and the font size is 3
		}
	}

