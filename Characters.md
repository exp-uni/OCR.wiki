#Character

##Intro
Each glyph in our program is scanned and translated into a character data structure. A character is then compared against our database of other existing characters to determine which it is most similar. 

Each character is represented in our program as an arraylist of segments.

##Segments
A segment consists of several booleans representing characteristics of scanned segments. As a JSON they appear as follows.


	private boolean top_seg; // Is the segment in the top region? (If not it is in the bottom)
	private boolean left_seg; // Is the segment in the left region? (If not it is in the right)
	private boolean short_seg; // Is the segment short? (If not it is long)
	private boolean straight_seg; // Is the segment straight? (If not it is curved)
	private boolean line_seg; // Is the segment up and down? (If not it is diagonal)
	private boolean rightSidedLine_seg; // Is the segment angled right? (If not it is curved left)
	private boolean rightSidedCurve_seg; // Is the segment curved right? (If not it is curved left)

Each of these is set after the segment has been processed.