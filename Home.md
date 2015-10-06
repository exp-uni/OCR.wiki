#Introduction

Much of this project is pre-existing (contained in all parts outside of the OCR folder/package). What we are adding is an implementation of a particular Optical Character Recognition Algorithm.

##Objective
We would like to make a portable version of the OCR algorithm implemented in Java, where a 2d Array representing a character is sent to our package and the character it represents is returned. The OCR package itself will only do this, leaving getting good 2d arrays as an exercise for the reader (for now). One current quirk is that 0 represents black while 1 represents white, though I think we will set the default to the opposite and give an overloaded constructor to allow the user to decide that particular feature.


##The Algorithm
This algorithm determines characteristics of unknown glyphs by scanning their right sides and then determining aspects of the continuous segments of the result. These segments are then categorized by where they start, end, their length, width, skew, among other things. All of these characteristics are stored as booleans, meaning that this algorithm will theoretically work on characters of all sizes. The characteristics are then compared against the database of known characters, as each character has a mostly unique right outline with similar characteristics across various fonts, this algorithm will theoretically work on any font at any size.
