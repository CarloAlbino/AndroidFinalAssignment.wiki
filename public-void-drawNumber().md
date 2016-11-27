#public void drawNumber(Pixmap pixmap, int x, int y, int srcX, int srcY, int srcWidth, int srcHeight, int multiplier)

**Public Method in the AndroidGraphics class implementing the Graphics interface**

Carlo's Note: I created this to more easily draw numbers.  Its only real use is in the NumbersDisplay class.  It allows a number pixmap to be drawn and scaled when a font size is passed into it (multiplier).

		@Override
		public void drawNumber(Pixmap pixmap, int x, int y, int srcX, int srcY, int srcWidth, int srcHeight, int multiplier) {
			srcRect.left = srcX;
			srcRect.top = srcY;
			srcRect.right = srcX  + srcWidth - 1;
			srcRect.bottom = srcY + srcHeight - 1;

			dstRect.left = x;
			dstRect.top = y;
			dstRect.right = x + ((srcWidth - 1) * multiplier);
			dstRect.bottom = y + ((srcHeight - 1) * multiplier);

			canvas.drawBitmap(((AndroidPixmap) pixmap).bitmap, srcRect, dstRect, null);
		}