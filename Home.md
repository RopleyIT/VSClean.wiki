# VSClean - a source folder cleaning tool for Visual Studio

This is a simple utility for cleaning unnecessary files from a Visual Studio source folder. It can be used to clean VS-generated files from a source folder leaving just the minimal set of files ready for the next time Visual Studio works in that folder. It can also be used to create a ZIP file containing the minimal set of source files so that the source can be backed up or given to someone else.

The tool operates in two modes: as a command line tool, or as a windows application. The command line tool can be run as part of a script, whereas the Windows application is intended for one off interactive cleaning or zipping.

Simple options exist to let the user decide whether any version control folders in the source folder should be included in the zipped file. Version control systems that are known about are TFS version control (sub folder $tf) and Git (sub folder .git and configuration files .git* in the source folder).

## Using the command line tool

At present this command only allows you to create a backup zip file of a source folder's essential files. Usage is as follows:

`vsclean [-v] sourceFolder`

The `-v` option if set allows you to include the version control files into the output zip file. If omitted, only the latest local copy is backed up into the zip file.

Output from the command is placed in the source folder with the name `sourceFolder.zip`.

## The WinVSClean application

The windows version of the application can be used to clean files within a source folder, or to perform the backup of source files into a zip. When launched, the application main window accepts its commands via items in the menu bar. Progress is reported in a status bar at the bottom of the main window, and a log of program activity is viewable in the middle panel of the main window on command.

Menu commands are as follows:

`File | ZIP source ...` invokes a folder browser dialogue. Select the source folder to be zipped. Once the folder dialog has been dismissed, a zip file with the same name as the folder is placed into that folder, containing the minimal set of source files for the visual studio solutions and projects under that folder. No version control files are included in the zip file.

`File | ZIP source with VC ...` behaves the same as the menu command above, except that the version control folder and files are also included into the zip file.

`Clean folder ...` invokes a folder browser dialogue. Select the source folder to be cleaned. Once the folder dialog has been dismissed, any unnecessary files Visual Studio folders and files are deleted, leaving the minimal set of files needed to load and compile the project(s) next time Visual Studio is started. The version control folders are always left intact when cleaning a folder.

`File | Exit` terminates the program.

`View log` populates the text area in the middle of the main window with a file by file log of what files were included or deleted from the output zip or from the folder being cleaned.