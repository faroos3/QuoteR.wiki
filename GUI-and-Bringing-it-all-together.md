# GUI

This is the main meat of the project, the folder that has everything all together. 

## DiffWord.py 
This is the same as diff_checker/DiffWord.py (https://github.com/faroos3/QuoteR/wiki/Difference-checking-done-by-the-program), please refer to the documentation there. 

## diffcheck.py
This code is very close to the ones found in diff_checker/main.py (https://github.com/faroos3/QuoteR/wiki/Difference-checking-done-by-the-program), but it has one main difference. The code uses a long_index variable, used to get the words that may be missing from words2 after the differences between them are fully accounted for, as there may be some words in words2 that diff_checker/main.py doesn't account for. It also doesn't have main code to test, as that should be tested in diff_checker. 

## __init__.py 
Needed in order to start main.py. 

## main.py 
The GUI, and it calls all the important aspects from the other folders. This is a relatively high-level overview, please refer to the code as well. Please also refer to the TKinter documentation (https://docs.python.org/2/library/tkinter.html) if something is unclear. 
First, the code tries different imports depending on if you are trying to run it using Python2 or Python3. It then imports DiffWord.py, diffCheck.py, and speech_recognition. 
* The Page class is used to be a general step in the QuoteR program. 
* The WelcomePage Class takes a Page object as input and then adds labels, fonts, and formatting to it inside the __init__. 
* The InputPage Class is a class that takes a Page as input and modifies it to add a text box where the user can enter the correct input they want to memorize. It adds labels, frames, scrollbars, and other tools that TKinter offers, and that come on the TkInter self. self.textWidget is where the text is inputed. 
    * The finish(self) function takes the input and writes it to a file fnout, which is specified later in main.py. 
* ReadyPage is a class that is used to enter text via voice. It defines a function called speechAPI() with code that is copy + pasted (hooray for anti-patterns) from SpeechTest/TestApi.py. The main difference is that it does not have any CMU PocketSpinx code as the main program only uses the Google Speech API. It then writes that to a file named audioInput.txt and closes that file, among all the labels, scrollbars, buttons, columns, and rowconfigures. 
* TimerPage is a class that takes a Page object as input and just has instructions for when the user will say the speech. 
* ComparisonPage is a class that calls methods from diffCheck.py. 
    * The function loadInputText() opens the file and calls get_words on it. It also adds some \n characters for ease of display.
    * The function loadAudioText() opens the input.txt file that was just used, the audioInput.txt that was just used, and then calls get_DiffWords(f1_words, f2_words) on the words in the files to return a master list of DiffWords. It then goes through the list, and uses some modular arithmetic in order to make sure new lines are in the proper places, but the main part is that if the word is .isDifferent, then it will be displayed as red in the second text box. IT then takes all those and displays them in the self.textWidgets. 
* ScrollbarX is a modified version of the tk.Scrollbar that is used in our program. 
* MyFirstGUI is a class that takes the tk.Frame master frame as iput and then makes all the previous pages. It then makes button frames for all the pages and actually places them in the frame. After that, it creates buttons that lift all the respective pages and places them on the frame. That way, the user can all each button to put pages on top of each other. 
*centerWindow(self) takes the self and changes the screen size to make it larger (or smaller). 

After all these classes are defined, the main code is run. inText is defined as input.txt, audioText is defined as audioInput.txt, and that's where the inputs will be written for comparison. root is tk.TK(), needed for all TKinter applications. A variable called my_gui which creates a MyFirstGUI class using the root. It sets the root to a bacgkround color, and then does root.mainloop(), which will let the program go.

## input.txt and audioInput.txt 
The inputs you type and say are defined in these files, respectively. 

Other .txt files are used for testing. edit.txt and editresults.txt were used before the input.txt and audioInput.txt. 