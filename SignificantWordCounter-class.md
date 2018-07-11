The SignificantWordsCounter class models a WordCounter where only significant words are added. So, methods adding words will only add significant words (not adding not important words). Therefore, the class has one attribute (array of String) containing the words that are not significant and also one more attribute (int) to know the number of not significant words stored.

* Two constructors must be defined. **SignificantWordsCounter(int n, String[]wordsNS)** create a n size WordCounter, and keeps wordsNS words in uppercase. **SignificantWordsCounter(String[] wordsNM)** will do as before but using INIT_SIZE as WordCounter size.

* Two more constructors must be developed to get the no significant words from a file. **SignificantWordsCounter(String noSignificantFile, String sep)** takes read the no significant words separated by sep from a file which name is given in noSignificantFile. **SignificantWordsCounter (int n, String noSignificantFile, String sep)** adds a parameter giving WordCounter initial size. No significant array will be created SIZE (20) size.

* The last two constructors should invoke the private **readNoSignificantFromFile(String filNotMean, String sep)** method which creates an input stream (Scanner) and invokes the **private readNoSignificantWords(Scanner sc, String sep)** method which is the responsible for reading the words from the file using the given input stream (sc). As in section 1, no significant words are stored in upper case. Any other private method could be developed.

