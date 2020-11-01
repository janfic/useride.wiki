## Overview
Terminal is a program that allows the user to enter commands into the operating system. It is common in every Operating System today, from Windows, iOS and Linux machines and more. In USER OS the Terminal program is flexible and easily adapts to the user's programs and environment.
This program has the following features:
1. A command entry for the user to run programs
2. Automatic command detection and program finder
3. Command to Command Piping ( Running and connecting more than one program at once )
4. Able to travel within the file system

### Programs
This program comes with many other small programs that allow the user to do many things within USER OS. Here is the full list of commands that can be used within the terminal:
* `dir [directory name]` - changes the working directory of the terminal to a new directory
* `list` - lists the files within the working directory
* `copy [from] [to]` - copies a file from the working directory to a destination
* `move [from] [to]` - moves a file from the working directory to a destination
* `delete [file]` - deletes a file or directory ( including contents )
* `print [input]` - prints out the input in the terminal

Here is an overview of the USER Terminal architecture. 
![USER Files Architecture]()

## API
The Terminal's features and functionality are heavily based on the USER OS Kernel's systems and components, since it is heavily focused on program and file management

### Adding a program
Adding a program to the terminal so it can be run with a command is simple. One must know how the ProgramOutputComponent and ProgramInputComponents work.
