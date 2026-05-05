Task 1: Basic File Reading
The program uses:

read() to read the full file content

readline() to read the first two lines

readlines() to read all lines and display the last two lines

It prints:

Total number of lines

First 2 lines

Last 2 lines

Task 2: Log Classification
The program counts the occurrences of these keywords:

INFO

WARNING

ERROR

The results are stored in a Python dictionary.

Task 3: Filtered Files
The program creates these output files:

info_logs.txt for lines containing INFO

warning_logs.txt for lines containing WARNING

error_logs.txt for lines containing ERROR

Task 4: Search Feature
The user enters a keyword such as ERROR.
The program:

Searches matching lines in CS4.txt

Prints matching lines on screen

Saves the result in search_result.txt

Task 5: File Pointer Operations
The program demonstrates file pointer movement using seek():

seek(0) to move to the beginning

seek(len(file)//2) to move to the middle

seek(-100, 2) to read the last 100 characters (done in binary mode)
