# Standalone extensions

Inkscape makes it easy to create an extension that simply calls Simple Inkscape Scripting using a hard-wired script.  The approach is to write an [INX file](https://inkscape.gitlab.io/extensions/documentation/authors/inx-overview.html) that specifies default parameters for the script filename and/or literal code and invokes Simple Inkscape Scripting without prompting for any parameters.

As an example, let's say we want to create an extension that recolors all selected objects green using the following Simple Inkscape Scripting script:
```Python

for obj in selected_shapes():
    clr = inkex.Color(obj.style()['fill'])
    hsl = clr.to('hsl')
    hsl.hue = 85   # ...because 120/360 = 85/255
    rgb = hsl.to('rgb')
    obj.style(fill=rgb)
```

As the first step in making that a standalone extension, identify your Inkscape extensions directory.  From within Inkscape, go to _Edit_ → _Preferences_ → _System_ and note the value of the _User extensions_ field.  (On my Linux system the Inkscape extensions directory is `~/.config/inkscape/extensions/`.)  Assuming you've already installed Simple Inkscape Scripting, this directory should contain a `simple_inkscape_scripting` subdirectory.

Examine the [`simple_inkscape_scripting.inx`](https://github.com/spakin/SimpInkScr/blob/master/simple_inkscape_scripting.inx) file that lies within the subdirectory.  It is an XML file that supplies all of the information that Inkscape needs to incorporate Simple Inkscape Scripting's functionality, including the complete layout for [[Simple Inkscape Scripting's user interface|Running#Python code to Inkscape]].

Create a new INX in the top level of your extensions directory.  For our green-recoloring example, let's call this file `make-green.inx`.  Give the file these contents:
```XML
<?xml version="1.0" encoding="UTF-8"?>
<inkscape-extension xmlns="http://www.inkscape.org/namespace/inkscape/extension">
  <name>Make Green</name>
  <id>com.example.make-green</id>
  <param name="program" type="string" gui-hidden="true">
<![CDATA[
for obj in selected_shapes():
    clr = inkex.Color(obj.style()['fill'])
    hsl = clr.to('hsl')
    hsl.hue = 85
    rgb = hsl.to('rgb')
    obj.style(fill=rgb)
]]>
  </param>

  <effect needs-live-preview="false">
    <object-type>all</object-type>
    <effects-menu>
      <submenu name="Color" />
    </effects-menu>
  </effect>
  <script>
    <command location="inx" interpreter="python">simple_inkscape_scripting/simpinkscr/simple_inkscape_scripting.py</command>
  </script>
</inkscape-extension>
```

The following is a description of the interesting components of that XML.  Everything else can be consider mundane boilerplate.

* `<submenu name="Color" />` specifies that the extension should appear in the Inkscape GUI under _Extensions_ → _Color_.
* `<name>Make Green</name>` specifies that the menu item in the Inkscape GUI should be called "Make Green".  Combined with the preceding bullet, this implies that the user will invoke the extension via  _Extensions_ → _Color_ → _Make Green_.
* `<id>com.example.make-green</id>` is a unique ID for the extension.  Among other uses, the ID serves as an [action name](https://wiki.inkscape.org/wiki/Action) for use in scripting Inkscape from the command line or from other extensions.  Traditionally, the ID is specified as your computer's [DNS name](https://en.wikipedia.org/wiki/Domain_Name_System) with its components in reverse order followed by the extension name.  However, any string of letters, numbers, periods, dashes, and underscores should work as long as no two extensions use the same ID.  (Using a DNS name helps maintain uniqueness.  If your computer doesn't have its own DNS name, you might consider using your own name: `last.middle.first.extension-name`.)
* `<param name="program" type="string" gui-hidden="true">`…`</param>` provides the code to run.  It tells Simple Inkscape Scripting that the "…" is a Python program represented as a string and that Inkscape should not bring up a dialog box in the GUI to prompt the user for the program.  To provide code via a file rather than literally, use instead `<param type="path" name="py-source" mode="file" gui-hidden="true">`…`</param>`.  Literal code should be bracketed by `<![CDATA[`…`]]>` to avoid having to escape "<", ">", and "&" as `&lt;`, `&gt;`, and `&amp;` respectively.
* `<command location="inx" interpreter="python">simple_inkscape_scripting/simpinkscr/simple_inkscape_scripting.py</command>` tells Inkscape that Simple Inkscape Scripting's main source file, [`simple_inkscape_scripting.py`](https://github.com/spakin/SimpInkScr/blob/master/simpinkscr/simple_inkscape_scripting.py), is written in Python and where this file can be found _relative to the INX file's location_.
