# Introduction
Regrettably, Notepad++ is written for Windows only. It can, however, run under WINE in Linux, but there are many IDEs to chose from in Linux. I like Notepad++ because it is lightweight yet packed with features. I only wanted syntax highlighting, but got so much more.

For more information, check out the [Notepad++ Official Website](https://notepad-plus-plus.org/).
# Getting Started
For my purposes, I use a portable version of Notepad++ so that I can literally code C++ anywhere with a USB port. While the official Notepad++ installer has an option to extract the files into a directory for portability, I prefer the organization and flexibility of the [PortableApps.com version](http://portableapps.com/apps/development/notepadpp_portable).

As a platform, [PA.c](http://portableapps.com/) has the ability to essentially turn your storage media into a personalized, portable workstation that can automate updating all of the software you use.
## Digital Mars Compiler
Unfortunately, Notepad++ is a text editor, but not a compiler; however, it provides many tools to integrate compilers.

To strike a balance between lightweight and full featured, I went with the [Digital Mars C++ Compiler](http://digitalmars.com/download/dmcpp.html).

If you get the compiler on its own, you have to get Digital Mars' port of the STL along with it.  
Extract the STLport.zip in the same folder as the compiler (the dm folder) and modify the INCLUDE line of the file \dm\bin\sc.ini to be:

    INCLUDE="%@P%\..\stlport\stlport";"%@P%\..\include";"%@P%\..\mfc\include";%INCLUDE%


## Notepad++ Configuration
Unfortunately, in order to [setup a Run command](http://docs.notepad-plus-plus.org/index.php/Defining_User_Commands) under the Run menu, the path to the Digital Mars Compiler must be added to your environment variables. The relevant run command is like so:  

    cmd /K "dmc.exe -o "$(FULL_CURRENT_PATH)""

And name it "Run DMC" or whatever you like.

Though not tested, you can, theoretically, put the compiler folder in the same folder as your source file and use the following command:

    cmd /K "$(CURRENT_DIRECTORY)\dm\dmc.exe"

Which would let you not have to setup an environment variable and be more portable.

To setup a Run command to automatically run the executable made by the compiler, you can add the run command:

    cmd /K "$(CURRENT_DIRECTORY)\$(NAME_PART).exe"

And name it "Run EXE" or whatever you like. Note that this run command takes advantage of the Digital Mars compiler outputting the executable in the same folder as the source by default.

# Alternatives
If none of these work out, you can use PA.c's many other applications to create your own development environment.

If the run commands aren't working, you can try [Command Prompt Portable](http://portableapps.com/apps/utilities/command_prompt_portable) or [Console Portable](http://portableapps.com/apps/utilities/console_portable) to get your own console to work from.

If Notepad++ is not to your liking, you can try out [Geany Portable](http://portableapps.com/apps/development/geany_portable) or [gVim Portable](http://portableapps.com/apps/development/gvim_portable) to re-create your own IDE.

If the Digital Mars Compiler is "too big" you can try out the [Tiny C Compiler](http://bellard.org/tcc/).