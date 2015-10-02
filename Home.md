## OCR-"i" Classes

### RightProcessor

Use a 2D matrix representing a character (0 = black pixel, 1 = white pixel)  to create an "edge-detected image".  The method for creating an edge-detected image is as follows:
- Create a return matrix of the same height and width as the original.
- Process each 'pixel' in the original matrix from left to right, top to bottom.
- If the pixel is black, check if there is a white pixel to the immediate right.
- If there is, change the pixel in the same position of the return matrix to black.
- If not, leave the pixel white.
- Once the final pixel has been processed, return the new, completed matrix.

The end result is an matrix representing only the right edges of the image.  This will be used in the next step, segment extraction.

### SegmentScan 

The SegmentScan block will take in the output of the RightProcessor function. The output of segment scan will be an array of objects that identify each segment of an entire blob(letter). 

The method will search through the 2d array finding each segment. A segment is identified by a path of black pixels.  The path will have different features that identify it. We will use these features to give the segment an ID.  The output of the function will be an array of these IDs.

### TestMain