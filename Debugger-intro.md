# Introduction to debugger
### What is the ABAP debugger and how can help us.

When a developer creates a program, despite all the help available, whether it be syntax checks or software checks during compilation, it regularly happens that everything is not perfect, and that certain problems have not been considered.

Thus, it is undeniable that the ABAP debugger is primarily a tool for developers to help them avoid this kind of message, which is called "a Dump". Indeed, it is a very important tool that allows to analyze ABAP programs to correct errors, understand the logic and check live the values of a table retrieval.

### An example of a DUMP.

![image](https://github.com/user-attachments/assets/12f50fe5-f38d-4f16-8bf2-a597adbc103f)

Of course, to activate the debugger or to debug something, its not necessary to have a DUMP. We can use the debugger to check how our report extracts data from SELECT or what are the values on a specific IF condition.

### SAP offers 2 debuggers:

1. The classic one (not used nowadays). The classic version use the same window for debug as the application. If there are many windows, there is a probability that the classic one will start.

2. The newer version (mostly used). The newer version opens a new GUI window.

### How to activate the debugger.

The debugger can be activated by “/h” anywhere, where the command field is available.

![image](https://github.com/user-attachments/assets/b110a950-330e-482d-bc8b-cfbb8050a167)

On some cases that the command filed is not available we have an alternative way to activate by creating an (file_name).TXT file on Desktop for example and inserting the below code. (Very useful!!)

[Function]

Command=/H

Type=SystemCommand

> [!TIP]
> Helpful when we need to debug a popup.

### Change from classic to newer debugger

Because the new debugger uses 2 windows and in most of the systems there is a limit on 5 by default, after closing an opened window we can change back from classic to newer debugger.
![image](https://github.com/user-attachments/assets/de0e084e-8601-4e6e-a8aa-5781fd5175ea)












