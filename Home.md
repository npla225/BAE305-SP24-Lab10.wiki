# Lab 10 - Data Informatics

# By: Noah Lane
# Summary
The goal of this lab was to serve as an introduction to coding in python and to learn how to set up and navigate a notebook on Anaconda Cloud. The data was brought in from the HEC-Spring-2024UK github page in the lab1 DATA folder in addition to the lecture 1 files as well. After the files were brought in the lab went through step by step instruction on how to call and use commands that will be useful in the final portion of the lab. The first half of the lab utilized the imported data in order to demonstrate how to open a file and the different viewing options that can be used. It then went on to explain how to create temp files and print them to the screen. This all led to the final part of the project which was to design a program that could be given an input string of characters and return them in a reverse order.       
# Test Procedures 
1. Download the Lab 1 binder and data files from the HEC-Spring-2024UK page
2. Complete the tutorial
3. Using the skeleton, write a code that can output a string of characters in reverse order of the input as show below
```
def reversed_str(input_str):
    reversed_str = ''
    for char in input_str:
        reversed_str = char + reversed_str
       
    return reversed_str
print(reversed_str('hannah'))
``` 

# Conclusion
This lab served as an introduction to the python coding language and syntax on the anaconda cloud platform. The platform also provides helpful tools such as Anaconda Assistant which is an AI that can provide useful feedback and functions that can be used in your program design. For the final portion of the lab the reversed string output was achieved by first establishing the provided input string, setting up a for loop that will reverse the order of the characters and store the output in the variable called reversed_str and then printing the end result using the print command. With the code completed the limerick file could be inserted into the equation and the returned result would the poem in reversed order as specified by the problem statement.