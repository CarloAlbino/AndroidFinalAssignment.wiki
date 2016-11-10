# public void drawPixmap(Pixmap pixmap, int x, int y, int srcX, int srcY, int srcWidth, int srcHeight, int screenW, int screenH, int bgRatio)

### Public Method in the AndroidGraphics class implementing the Graphics interface
Displays an image and scales the image to the screen.  The x and y are the position of the screen (in percentage of the screen) to place the image.

    // Modified by Carlo - 2016
    // pixmap is the bitmap, image to display
    // x and y are the position in the screen of the bitmap
    // srcX and srcY are the start position of what to draw in the bitmap
    // srcWidth and srcHeight are the dimensions of the bitmap
    // screenW and screenH are the dimensions of the screen
    // bgRatio is the ratio of the background image size to the screen size
    @Override
    public void drawPixmap(Pixmap pixmap, int x, int y, int srcX, int srcY, int srcWidth, int srcHeight, int screenW, int screenH, int bgRatio) {
        // Choosing the area of the bitmap to draw
        srcRect.left = srcX;
        srcRect.top = srcY;
        srcRect.right = srcX  + srcWidth - 1;
        srcRect.bottom = srcY + srcHeight - 1;

        // Set the area of the screen that the bitmap will be displayed to
        dstRect.left = x;
        dstRect.top = y;
        dstRect.right = (x + srcWidth) * bgRatio - 1;
        dstRect.bottom = (y + srcHeight) * bgRatio - 1;

        // Draw the image
        canvas.drawBitmap(((AndroidPixmap) pixmap).bitmap, srcRect, dstRect, null);
    }