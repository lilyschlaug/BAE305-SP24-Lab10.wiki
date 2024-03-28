# Lab 10 – Data Informatics

# By: Lily Schlaug 

# Introduction 
For this lab, the first step required having a github account setup and forking a repository. I had already completed this step. However the instructions are included below. Then, the lab required utilizing an input command. This command allows the user to input a string of variables that will then provide information to the code. The input specifies a file to be read. This file contains the text that the assignment requires to be read, and then returned to the user backwards. At the conclusion of the code, the output should return the poem from the file in the reverse order. 

# Lab 1 Code 
```
## Outline of Topics

1. Setting up your own github page and forking a repo
2. Files for Input and Output
3. Write a function to reverse the order of a file.

## Lab task number 1:

Setting up your own github account.

Watch the following youtube video from former Purdue student Yang Wang on setting up your own github account:

<a href="https://www.youtube.com/watch?v=ZhHDfZ-l7ZU" target="_blank">REEU Tutorial 1: Sign Up for Github</a>

Then create your own github account.
## Lab task number 2:

Forking a repo.

Watch the following youtube video from former Purdue student Yang Wang on setting up your own github account:

<a href="https://www.youtube.com/watch?v=ZB9VgHFqqXU" target="_blank">REEU Tutorial 2: Fork a Github Repository</a>

Then fork the repo ...
# Bring in the packages we have used before.

import math
import numpy as np
import matplotlib as mpl
import matplotlib.pyplot as plt
## Files for Input and Output
To this point we have only used the `print()` command for program output. Python also provides an `input()` function for user input of single variables, etc.

However, in order to handle large amounts of data we need a way to handle files for reading and writing.
All of the data in this lab will be located in a `Data` subdirectory relative to the home directory where python is running.
## Lab task number 3: As a simple example of file I/O we will open a file containing a poem and you will write some code to reverse the order of the characters and write it back to disk.

Limericks are five line poems intended to amuse the reader. The rhyming scheme is such that the 1st, 2nd, and 5th lines rhyme with each other and the 3rd and 4th lines rhyme separately.
The `input()` command.
# The text file PLimerick located in the Data subdirectory contains a limerick. Define a string variable 
# to hold the file name (and the path to it) by entering the text:
#
#   Data/PLimerick
#
# into the text box that appears when you execute the input() command below.

my_file_name = input('Enter a filename that you want to open: ')
# Check that you have one ...

print(type(my_file_name))
my_file_name
### The `open()` command. 
When opening a file there are several modes that can be set and one must be careful because it is possible and easy to accidently overwrite an existing file. The modes of most interest are: 
1. `'r'` ... read-only
2. `'w'` ... write-only
3. `'a'` ... write-only but leave old data intact and append new data as file end
# Open the file for read-only. Then print it line by line
# and close the file. To see why the **end=''** is added to the
# print command, remove it, run, and see what happens.
#
# Notice that the open command looks in the current working 
# directory for the file.

print(my_file_name, '\n')
temp_file = open(my_file_name, "r")

for line_str in temp_file:
    print(line_str, end='')

temp_file.close()
### Input and Output from a Python Program

Until now the available ways to communicate with a program have been via what is termed `standard input` and `standard output`. For standard input the input device is the **keyboard** and for standard output the output device is the **terminal window**. Our examples so far have made use of the `print()` command and the `input()` command.

Standard input and output are really only useful for simple communications using very short messages. In the typical case in analyzing large data we need to use `file input` and `file output`.

The `open()` command above creates a sort of pipe between the operating system of the computer, which can access and modify files stored on disk, and the python program.

When it does this the command creates a **file object**. For example:
# Reopen the file ...
temp_file = open(my_file_name, "r")
type(temp_file)
The above is a new type we have not seen. It is sometimes also called a file descriptor or stream. There are various ways to access the stream from a file but they all operate line by line. In otherwords, the file is read one line at a time and written one line at a time. In addition, a `for` loop can be used (as we see above) to step through the entire file one line at a time.
What happens if we print the file?
print(temp_file)
Note that we do not get the contents of the file but rather we see information about the file stream. If we want to see more about the methods for operating on one of the these file stream objects, we can type the filename followed by a .<tab> .... e.g., try to type
    
    temp_file.<tab>
    
into the cell below ...
temp_file
# We should always close the file when we are done with it ...
temp_file.close()
# Create a name for a new file to put the reversed poem in.
my_new_file_name = my_file_name + 'Backwards'

# This creates the new file and, if aleady exists, erases any 
# old content and replaces it with the first part of the poem
fout = open(my_new_file_name, "w")
fout.close()

# Get the data out of the original file and put it into a long
# string variable called "longline" which we initialize as an
# empty string.
longline = ''
fin = open(my_file_name, "r")

for line in fin:
    longline = longline + line

fin.close()
Now let's look at the string variable longline in two ways.

First print as a single string
Then use the print command to see how Python formats it for display
# As a string
longline
# Via print command
print(longline)
### Write a function that takes an input string of arbitrary length and returns the string in reverse order ...

Test it on the string `bananas` and then run it on longline to create a string variable backwardslongline.
**Hint:** A string variable can be iterated through one character at a time just as we did in the Lect 1 with the for loop ... `for x in 'banana:'` Your function will take an input string and return an output string. Before the loop begins the output string will be initialized as the empty string. Then, using the for loop, characters will be read from the input string and pre-pended to the output string, reversing the input.
# Skeleton

def anameforyourfunction(instring):
    #initialize output string
    x = ''
    for char in instring:
        x = char + x
    # pre-pend to output string
    return x
    
# Test it on 'bananas' ...

print(anameforyourfunction(''))

# Reverse longline variable ...

backwardslongline = anameforyourfunction(longline)
print(backwardslongline)
```

# Conclusion
To conclude, this lab used the print and input commands to gather instruction from the user about the file that needs to be used later in the code. Once the file name is input by the user, the open command opens the file for read only, so it is not modified in any way. The file should be closed, and then a new file should be created for any modified text. Finally, the poem in the file is modified to the new file to print the text in the reverse order. 
