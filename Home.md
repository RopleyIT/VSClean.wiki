# VSClean - a source folder cleaning tool for Visual Studio

This is a simple utility for cleaning unnecessary files from a Visual Studio source folder. It can be used to clean VS-generated files from a source folder leaving just the minimal set of files ready for the next time Visual Studio works in that folder. It can also be used to create a ZIP file containing the minimal set of source files so that the source can be backed up or given to someone else.

The tool operates in two modes: as a command line tool, or as a windows application. The command line tool can be run as part of a script, whereas the Windows application is intended for one off interactive cleaning or zipping.

Simple options exist to let the user decide whether any version control folders in the source folder should be included in the zipped file. Version control systems that are known about are TFS version control (sub folder $tf) and Git (sub folder .git and configuration files .git* in the source folder).

## Using the command line tool

At present this command only allows you to create a backup zip file of a source folder's essential files. Usage is as follows:

`vsclean [-v] sourceFolder`

The `-v` option if set allows you to include the version control files into the output zip file. If omitted, only the latest local copy is backed up into the zip file.

Output from the command is placed in the source folder with the name `sourceFolder.zip`.
