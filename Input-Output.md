# Input/Output

## Reading the data set
The ClueWeb12 data set is provided in WARC format. Typically each individual WARC file contains many web pages as a full HTTP result (including the HTTP header and the HTML contents). Each web page in the file is separated by a WARC header which states the number of bytes of the following GET request.

Mammoth uses SURFsara's warcutils to read WARC files and extract the HTML page contents. The page contents is then processed by boilerpipe to extract the plaintext contents. This plain text is then processed through stopword removal, removing non-ASCII character and stemmed. Finally the text is converted to a sparse vector using the dictionary transformer. The pipeline looks like this:

![](images/pipeline.png)

## Storing a topic model to file
