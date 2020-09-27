Files is a simple file explorer that is commonly found on existing Operating Systems.
This program has the following features:
1. View and go through directories
2. Copy and Paste Folders and Files
3. Delete Files

## API
Here is documentation on how to use the Files program's Systems and Components to your advantage:

### The FileCopy and FilePaste Systems
The FileCopySystem uses the components FileCopyComponent and FileComponent to add files to a list of copied files.
The FilePasteSystem uses the components FilePasteComponent and FileComponent to mark files or directories to paste the list of copied files to.

Simply use the components and systems to copy and paste files of your choosing. 
It is recommended to use the USER Kernel's FileLoadSystem to easily get FileComponents.

Example: 
```
/** Frame 0 **/
Entity copyFile = new Entity()
copyFile.add(new FileLoadRequestComponent(fileName: "copiedFile.txt"));
copyFile.add(new FileCopyComponent());

Entity pasteFile = new Entity()
pasteFile.add(new FileLoadRequestComponent(fileName: "targetDirectory"));
pasteFile.add(new FilePasteComponent());
```
After this a frame of the program will pass and the update method of systems will run. Because the FileLoadSystem has not given these entities FileComponents the FilePasteSystem and FileCopySystem do not use these entities until after.
Here is a demonstration frame by frame the `->` represents computation by systems between frames. 
```
Frame 0                            Frame 1                             Frame 2
--------------------------   ->    ---------------------------    ->   -----------------------------
copyFile                           copyFile                            copyFile
  FileLoadRequestComponent           FileComponent                       FileComponent
  FileCopyComponent                  FileCopyComponent

pasteFile                          pasteFile                           pasteFile
  FileLoadRequestComponent           FileComponent                       FileComponent
  FilePasteComponent                 FilePasteComponent
```

As you can see the FileCopyComponent and FilePasteComponent are both removed from the entities after the process is complete.

### The FileDeleteSystem
The FileDeleteSystem is not part of the Files program but is rooted in the USER Kernel itself. Refer to Kernel documentation instead.

### The FileRenameSystem
