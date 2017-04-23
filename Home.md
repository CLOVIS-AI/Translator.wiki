Welcome to the Translator wiki!

This class uses multiple XML files to hold translation data, and loads it to make it easily available in your program.

# The XML file

## Position

The files should be placed inside the `data/languages/` folder (you need to create it for this library to work), or inside any nested folder. Absolute paths are not supported.

## The content

This is an exemple for a french translated file :

    <?xml version="1.0"?>
    <lines>
      <line id="Hello World">Bonjour tout le monde</line>
      <line id="Load a file">Charger un fichier</line> Anything written outside the "line" tags is ignored, so you can create comments extremely easily.
      ...
    </lines>