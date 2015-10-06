#SegmentScan

The SegmentScan block will take in the output of the RightProcessor function. The output of segment scan will be an array of objects that identify each segment of an entire blob(letter).

The method will search through the 2d array finding each segment. A segment is identified by a path of black pixels. The path will have different features that identify it. We will use these features to give the segment an ID. The output of the function will be an array of these IDs.