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
The ProgramOutputComponent and the ProgramInputComponent both have a Queue of objects that represent the stream of data in and out of a program:
```
ProgramOutputComponent
    Queue<Object> output
```
```
ProgramInputComponent
    Queue<Object> input
```
When a program wants to output some data or information it uses the ProgramOutputComponent queue. When a different program wants to read that data it still uses the same ProgramOutputComponent. 

When a program wants to use data that comes from a different source it should use the ProgramInputComponent and read from its queue. Similarly when a program wants to input data to another program it should use an attached ProgramInputComponent and add to that queue.

Here is a simple example of both components being used in the `print` terminal program:
```
    public void addedToEngine(Engine engine) {
        ImmutableArray<Entity> inject = engine.getEntitiesFor(Family.all(ProgramEntityInjectionComponent.class).get());
        ProgramEntityInjectionComponent injection = inject.first().getComponent(ProgramEntityInjectionComponent.class);
        
        for(Entity e : injection.entities) {
            engine.addEntity(e);  
            if(e.getComponent(ProgramOutputComponent.class) != null) {
                outputComponent = e.getComponent(ProgramOutputComponent.class);
            }
            if(e.getComponent(ProgramInputComponent.class) != null) {
                inputComponent = e.getComponent(ProgramInputComponent.class);
            }
        }
        
        if(inputComponent != null) inputComponent.input.poll();
    }
    
    public void update(float delta) {
        if(outputComponent != null && inputComponent != null && inputComponent.input.size() > 0) {
            outputComponent.output.add(inputComponent.input.poll());
        }
    }
```
Here we see inside the BootSystem of the `print` program we retrieve the Program Input and Output Components and use them accordingly, to read and write data from and to input and output queues.
An important note: When a program is started from the terminal a FileComponent is passed as the first input data representing the current working directory. 