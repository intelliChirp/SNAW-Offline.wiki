With a terminal open, navigate to the file directory of your Python virtual environment.

Note: If you have not installed a Python virtual environment, the section ‘Setup Python Virtual Machine with all Needed Python Packages’ above will explain how.

Activate the virtual environment by running .\Scripts\activate

Navigate to the standalone application’s repository on your local machine.

Navigate to /SNAW-Offline/snaw-standalone/

There are already 2 directories created for you to use. Place your WAV files that you would like to classify in the ‘audio’ directory. The output folder is where the CSV results will be placed after a classification.

Type command ‘py snaw.py -i audio -o output’

After the application completes, your results will be located in the ‘output’ directory.

Note: The directories do not need to be named ‘audio’ and ‘output’. That is only there by default for convenience. You can create folders with any name, and then use the command format: 

‘py snaw.py -i [AUDIO-DIRECTORY] -o [OUTPUT-DIRECTORY]’

[Windows Command Prompt Users] If you would like to export the output of the application in a text file, add ‘| tee file-name.txt’ to the end of your command. Once the application finishes running, the text file will appear.

Note: Save this file elsewhere once the classification completes. If you run the application again with the same text file name, the file will be overwritten by the new classification.

Example: ‘py snaw.py -i audio -o output | tee output.txt’