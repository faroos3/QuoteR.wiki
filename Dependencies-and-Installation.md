# Dependencies 

These are the dependencies needed to run the program. All of our development was done on Linux machines - other operating system results may vary. 

## For the speech recognition stuff: 
1. Make sure python 2.7 is installed. Python 2.7 usually comes standard is most Linux distrobutions, but installation instructions can be found here: https://www.python.org/download/releases/2.7/
2. Make sure pip is installed - this will be needed for all python packages. Instructions can be found here: https://pip.pypa.io/en/stable/installing/
3.. Install pyAudio, which can be done by apt-get install pyAudio. More detail is found in https://people.csail.mit.edu/hubert/pyaudio/. 
4. Install CMU PocketSpinx. This needs to be the one compatible with Python, which instructions for can be here: https://pypi.python.org/pypi/pocketsphinx. 
5. If you have an OS that's not x-86 based, you will need FLAC-encoder. Instructions: https://xiph.org/flac/download.html
6. Monotonic is recommended for this, since we are on Python 2.7. Instructions: https://pypi.python.org/pypi/monotonic. 
7. Speech_recognition is needed, can be done with instructions found here: https://pypi.python.org/pypi/SpeechRecognition/. 
## For styling: 
8. For testing of style, we use pep8. This can be by doing pip install --upgrade pep8. You can find instructions on how to use it here: https://pypi.python.org/pypi/pep8. 
9. To help with pep8 compliance, we used autopep8, which can be installed with pip install --upgrade autopep8. Instructions on how to use it can be found here: https://pypi.python.org/pypi/autopep8
## For the GUI: 
10. In case you do not have TKinter, here are the instructions for it: https://tkinter.unpythonic.net/wiki/How_to_install_Tkinter. However, you should have it if you installed Python 2.7 correctly. 