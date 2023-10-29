Python code to Inkscape
=======================

This represents ordinary Simple Inkscape Scripting usage.  Launch the Simple Inkscape Scripting extension from Inkscape via *Extensions* → *Render* → *Simple Inkscape Scripting…*.  This will bring up a dialog box that gives you the option to enter a filename for a Python program or enter Python code directly in a text box:

![sis-dialog](https://user-images.githubusercontent.com/650041/222027650-02c50b46-f52f-46cf-b7a4-8c14601e86cf.png)

These options are not mutually exclusive; if both are used, the Python code in the file will be executed first, followed by the Python code in the text box.  This enables one, for example, to define functions in a file and invoke them with different parameters from the text box.

If Python complains about bad bytes in the input, this may imply that your script was written using a different character encoding from your operating system's native encoding.  The _input encoding_ combo box can be used to tell Simple Inkscape Scripting explicitly what character encoding to use.


Inkscape to Python code
=======================

Simple Inkscape Scripting can also *save* illustrations from the Inkscape GUI to a Python script that, when run from the Simple Inkscape Scripting extension, reproduces the original illustration.  (Note, though, that not all Inkscape features are currently supported.)  From *File* → *Save a Copy…*, simply select `Simple Inkscape Scripting script (*.py)` from the pull-down menu at the bottom of the dialog box.  This can be useful, for instance, for manually drawing a complex object then using Simple Inkscape Scripting to replicate and transform it.

![save-dialog](https://user-images.githubusercontent.com/650041/153736249-26cf0c41-bc39-4f6d-b51b-f9a20c44b16e.png)

Command-line execution
======================

Simple Inkscape Scripting, like any Inkscape extension, can be run from the command line, not just from the Inkscape GUI:
```console
$ python ./simpinkscr/simple_inkscape_scripting.py --help
usage: simple_inkscape_scripting.py [-h] [--output OUTPUT] [--tab TAB]
                                    [--program PROGRAM]
                                    [--py-source PY_SOURCE] [--id IDS]
                                    [--selected-nodes SELECTED_NODES]
                                    [INPUT_FILE] [USER_ARGS ...]

Help the user create Inkscape objects with a simple API.

positional arguments:
  INPUT_FILE            Filename of the input file or "-" for stdin (default
                        is stdin)
  USER_ARGS             Additional arguments to pass to Python code via the
                        user_args global variable

options:
  -h, --help            show this help message and exit
  --output OUTPUT       Optional output filename for saving the result
                        (default is stdout).
  --tab TAB             The selected UI tab when OK was pressed
  --program PROGRAM     Python code to execute
  --py-source PY_SOURCE
                        Python source file to execute
  --id IDS              id attribute of object to manipulate
  --selected-nodes SELECTED_NODES
                        id:subpath:position of selected nodes, if any
```

If you receive a `ModuleNotFoundError: No module named 'inkex'` error, you may need to add the Inkscape extensions directory to your `PYTHONPATH`, e.g., via
```bash
export PYTHONPATH="/usr/share/inkscape/extensions:$PYTHONPATH"
```

As a basic example, the following command applies the code in `my-script.py` to `input.svg` to produce `output.svg`:
```bash
python "$SISDIR/simple_inkscape_scripting.py" --py-source=my-script.py --output=output.svg input.svg
```
(where `SISDIR` may be something like `$HOME/.config/inkscape/extensions/simple_inkscape_scripting/simpinkscr`).

Script-specific arguments can be included on the command line after the name of the input file.  These are made available to scripts via the `user_args` global variable, which is a list of strings.

**Variable**: `user_args` (type `[string]`)

As an example, the following script accepts a width, a height, and a color and draws a rectangle of the specified size and color:

```Python
wd, ht = float(user_args[0]), float(user_args[1])
clr = user_args[2]
rect((0, 0), (wd, ht), fill=clr)
```

This script might be run as follows:
```bash
python "$SISDIR/simple_inkscape_scripting.py" --py-source=draw-rect.py --output=red-rect.svg /usr/share/inkscape/templates/default.svg 50 40 red
```

As a more sophisticated example, the following script uses Python's [`argparse`](https://docs.python.org/3/library/argparse.html) module to parse the script-specific arguments and supports a default value for each option:

```Python
import argparse

# Parse the command line.
parser = argparse.ArgumentParser()
parser.add_argument('--shape', choices=['square', 'circle'], default='square')
parser.add_argument('--size', type=float, default=100)
parser.add_argument('--color', default='#008000')
args = parser.parse_args(user_args)

# Draw either a square or a circle.
style(fill=args.color)
sz = args.size
if args.shape == 'square':
    rect((0, 0), (sz, sz))
elif args.shape == 'circle':
    circle((sz/2, sz/2), sz/2)
else:
    raise ValueError(f'unknown shape {args.shape}')
```

Note that `parser.parse_args` is passed `user_args`.  Otherwise, it would attempt to parse the *entire* command line, not just the script-specific subset.

One might run the preceding script as follows:

```bash
python "$SISDIR/simple_inkscape_scripting.py" --py-source=draw-shape.py --output=orange-circle.svg /usr/share/inkscape/templates/default.svg -- --shape=circle --size=120 --color='#ff8040'
```

Note the use of `--` to separate the script-specific arguments from the arguments intended for processing by Simple Inkscape Scripting.

_Caveat_: If script-specific arguments are provided but an input file is not (because it will be read from the standard input device), Simple Inkscape Scripting will mistake the first script-specific argument for the filename.  In this case, `-` should be used as the name of the input file to indicate explicitly that input is provided via standard input.  The following command is equivalent to the previous but reads from standard input instead of from a named file:

```bash
cat /usr/share/inkscape/templates/default.svg | python "$SISDIR/simple_inkscape_scripting.py" --py-source=draw-shape.py --output=orange-circle.svg - -- --shape=circle --size=120 --color='#ff8040'
```

Visual Studio Code
==================

[Visual Studio Code](https://code.visualstudio.com/) can be used to construct and execute Simple Inkscape Scripting scripts and even supports [IntelliSense](https://code.visualstudio.com/docs/editor/intellisense).  Configure your environment by ensuring that the Python interpreter that Visual Studio Code launches knows how to find Simple Inkscape Scripting and Inkscape's `inkex` module.  In Linux, this can be achieved with a shell command like,
```bash
export PYTHONPATH="$HOME/.config/inkscape/extensions/simple_inkscape_scripting:/usr/share/inkscape/extensions:$PYTHONPATH"
```
An OS-independent alternative would be to install an additional copy of Simple Inkscape Scripting directly into Python's package directory:
```bash
pip install git+https://github.com/spakin/SimpInkScr#egg=simpinkscr
```

To run Simple Inkscape Scripting scripts directly from the Visual Studio Code run icons or menu items, add a `launch.json` configuration like the following to your workspace (_Run_ → _Add Configuration…_ → _Python File_):

```JSON
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "/home/user/.config/inkscape/extensions/simple_inkscape_scripting/simpinkscr/simple_inkscape_scripting.py",
            "args": ["--py-source=${file}", "--output=/home/user/my-output.svg", "/home/user/.config/inkscape/templates/default.svg"],
            "console": "integratedTerminal",
            "justMyCode": true
        }
    ]
}
```

Be sure to edit `program` and `args` appropriately.

Python scripts that are run from the Simple Inkscape Scripting extension have all of the Simple Inkscape Scripting functions preloaded, but Visual Studio Code has no way to know that.  Consequently, IntelliSense will not provide assistance on Simple Inkscape Scripting functions.  Although a script explicitly can import Simple Inkscape Scripting with
```Python
from simpinkscr import *
```
such a script will not execute correctly.  (It loads Simple Inkscape Scripting twice, which yields errors like `'NoneType' object has no attribute 'append_obj'`.)  One option is to comment out the `from simpinkscr import *` line when running the code and uncomment that line when editing.  Another is to import Simple Inkscape Scripting only if it's not already imported:

```Python
try:
    rect
except NameError:
    from simpinkscr import *
```

Unfortunately, in the version of Visual Studio Code available at the time of this writing, IntelliSense runs in a degraded mode when encountering that construct. Specifically, name completion works, and Ctrl-Space correctly presents Simple Inskcape Scripting function prototypes, but Visual Studio Code no longer shows which function parameter you're typing as you're typing it.
