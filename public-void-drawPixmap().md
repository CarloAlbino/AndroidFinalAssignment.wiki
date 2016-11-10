# public void drawPixmap(Pixmap pixmap, int left, int top, int srcX, int srcY, int srcWidth, int srcHeight, int screenW, int screenH, float bgRatio)

### Public Method in the AndroidGraphics class implementing the Graphics interface
Used to display an image to scale with the screen and with a preserved aspect ratio. Left and Top are the positions on the screen (in the percentage of the screen) of the image.

    // Modified by Carlo - 2016
    // Used to display an image to scale with the screen and with a preserved aspect ratio
    // pixmap is the bitmap, image to display
    // left and top are the positions of the bitmap on the screen
    // srcX and srcY are the start position of what to draw in the bitmap
    // srcWidth and srcHeight are the dimensions of the bitmap
    // screenW and screenH are the dimensions of the screen
    // bgRatio is the ratio of the background image size to the screen size
    @Override
    public void drawPixmap(Pixmap pixmap, int left, int top, int srcX, int srcY, int srcWidth, int srcHeight, int screenW, int screenH, float bgRatio) {
        // Choosing the area of the bitmap to draw
        srcRect.left = srcX;
        srcRect.top = srcY;
        srcRect.right = srcX  + srcWidth - 1;
        srcRect.bottom = srcY + srcHeight - 1;

        // Set the area of the screen that the bitmap will be displayed to
        Vector2i topLeft = ConvertPrctToScreenCoord(left, top, screenW, screenH);
        Vector2i botRight = ConvertPrctToScreenCoord(left + (int)((float)(100 * srcWidth/screenW) * bgRatio), top + (int)((float)(100 * srcHeight/screenH) * bgRatio), screenW, screenH);
        dstRect.left = topLeft.X;
        dstRect.top = topLeft.Y;
        dstRect.right = botRight.X;
        dstRect.bottom = botRight.Y;

        // Draw the image
        canvas.drawBitmap(((AndroidPixmap) pixmap).bitmap, srcRect, dstRect, null);
    }

### Best used to display images onto the screen.

**example:**

    public void present(float deltaTime) {
        Graphics g = game.getGraphics();
        Pixmap background = g.newPixmap("background.png", Graphics.PixmapFormat.RGB565);
        Pixmap playButton = g.newPixmap("ready.png", Graphics.PixmapFormat.ARGB4444);
       
        // Calculate the background to screen ratio
        bgToScreenRatio = (float)g.getHeight() / (float)background.getHeight();

        // Draw the image
        g.drawPixmap(playButton, 10, 25, 0, 0, playButton.getWidth(), playButton.getHeight(), g.getWidth(), g.getHeight(), bgToScreenRatio);
    }

* * *

# public void drawPixmap(Pixmap pixmap, int left, int top, int right, int bottom, int srcX, int srcY, int srcWidth, int srcHeight, int screenW, int screenH)

### Public Method in the AndroidGraphics class implementing the Graphics interface
Used to display an image stretched to the given dimension.  Left, Top, Right, Bottom are the bounds to which the image will stretch.  

    // Modified by Carlo - 2016
    // Used to display an image stretched to the given dimension
    // pixmap is the bitmap, image to display
    // left, top, right, bottom are the boundaries of the bitmap on the screen
    // srcX and srcY are the start position of what to draw in the bitmap
    // srcWidth and srcHeight are the dimensions of the bitmap
    // screenW and screenH are the dimensions of the screen
    @Override
    public void drawPixmap(Pixmap pixmap, int left, int top, int right, int bottom, int srcX, int srcY, int srcWidth, int srcHeight, int screenW, int screenH) {
        // Choosing the area of the bitmap to draw
        srcRect.left = srcX;
        srcRect.top = srcY;
        srcRect.right = srcX  + srcWidth - 1;
        srcRect.bottom = srcY + srcHeight - 1;

        // Set the area of the screen that the bitmap will be displayed to
        Vector2i topLeft = ConvertPrctToScreenCoord(left, top, screenW, screenH);
        Vector2i botRight = ConvertPrctToScreenCoord(right, bottom, screenW, screenH);
        dstRect.left = topLeft.X;
        dstRect.top = topLeft.Y;
        dstRect.right = botRight.X;
        dstRect.bottom = botRight.Y;

        // Draw the image
        canvas.drawBitmap(((AndroidPixmap) pixmap).bitmap, srcRect, dstRect, null);
    }

### Best used to display background images and for them to always fill the whole screen.

**example:**

    public void present(float deltaTime) {
        Graphics g = game.getGraphics();
        Pixmap background = g.newPixmap("background.png", Graphics.PixmapFormat.RGB565);

        // Draw the image
        g.drawPixmap(background, 0, 0, 100, 100, 0, 0, background.getWidth(), background.getHeight(), g.getWidth(), g.getHeight());
    }

* * *

