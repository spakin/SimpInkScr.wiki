Python code to Inkscape
=======================

This represents ordinary Simple Inkscape Scripting usage.  Launch the Simple Inkscape Scripting extension from Inkscape via *Extensions* → *Render* → *Simple Inkscape Scripting…*.  This will bring up a dialog box that gives you the option to enter a filename for a Python program or enter Python code directly in a text box:

![sis-dialog](https://user-images.githubusercontent.com/650041/149469781-000820e3-4514-46ec-a487-5dcfbd0ba788.png)

These options are not mutually exclusive; if both are used, the Python code in the file will be executed first, followed by the Python code in the text box.  This enables one, for example, to define functions in a file and invoke them with different parameters from the text box.

Inkscape to Python code
=======================

Simple Inkscape Scripting can also *save* illustrations from the Inkscape GUI to a Python script that, when run from the Simple Inkscape Scripting extension, reproduces the original illustration.  (Note, though, that not all Inkscape features are currently supported.)  From *File* → *Save a Copy…*, simply select `Simple Inkscape Scripting script (*.py)` from the pull-down menu at the bottom of the dialog box.  This can be useful, for instance, for manually drawing a complex object then using Simple Inkscape Scripting to replicate and transform it.

![save-dialog](https://user-images.githubusercontent.com/650041/149470644-8df5c247-f9da-4ed3-9a50-c3c3e0294fe2.png)
