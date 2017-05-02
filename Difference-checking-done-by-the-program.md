# Overview 

The program uses a couple functions in order to actually tell which words are different from each other. In the diff_checker folder, there are a couple tools that are used in the main GUI folder. There is a DiffWord.py class, main.py, and a bunch of tests. 

## The DiffWord Class

DiffWord is a class with a couple of important properties. The init initializes the member variables. They are: 
* self.word stores the original word. 
* self.isDifferent is the boolean that states if a word appears in both lists at the same spot and the same string - it will be False if it is all the same and True if it is different. 
* self.index is a list of indexes of where that words appear in the text input and then the voice input. If a word does not appear in one, then the index should be -1. 

The __str__(self) function is meant to help print DiffWords out. It will just print the original value. 

After that, there are just a bunch of observers. 
* getWord() returns self.word 
* isDiff() tells if self.isDifferent is True 
* getIndex() returns the index list. 
* get_pos_in_original() returns the first spot if you want that. 
* get_pos_in_derived() returns the second spot in the audio file, if you're using it correctly. 

All in all, a relatively simple class. 

## diff_checker/main.py