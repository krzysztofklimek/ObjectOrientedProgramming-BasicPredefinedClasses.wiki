The class WordCounter has an array storing words are in a text (a WordInText objects array). It also keeps the number of words (int) currently stored.
If a new word has to be added and the array is full, then the size of the array will be increased in order to store that word and future ones.

* The class has two constructors: the first one, with no parameters, creates a INIT_SIZE(10) length array; the second one receives an integer parameter that contains the length of the array. They both add no word to the array.

* The private method **int contains(String w)** returns the index in the array where the word w is. It returns -1 if the word is not found.

* **void add(String w)** method looks for w in the array and add 1 to the occurrences if found or add a new WordInText when not found.

* **The private void addAll(String line, String del)** method adds every word in a line, using the given delimiters in del.

* **void addAll(String [] text, String del)** method adds every the words in the text array. Each element of the text array is a line where the words are separated by del delimiters.

* **void addAllFile(String filename, String del)** method adds every word in the file. The file contains several lines, where each line can be split into words using del delimiters. This method must only create an input stream (Scanner) and invoke the private readFile(Scanner sc, String del) method, which will read the lines.

* **WordInText find(String w)** method takes a string w that represents a word and returns the corresponding WordInText object stored in the array. If the word is not found, then a NoSuchElementException exception will be thrown.

* **toString** method will return a bracket list of WordInText objects separated by coma. Not that there is no comma after the last word and StringBuilder class should be used.

