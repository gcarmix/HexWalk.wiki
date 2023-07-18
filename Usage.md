### Main window

HexWalk main dialog is simple and intuitive.

In the toolbar several actions are available like:
- Open file
- Save file
- Undo/Redo
- Advanced find
- Entropy analysis
- Binwalk analysis
- Diff analysis
- Go to Address
- Bytes Pattern

![Main Window](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui0.png)

To start analyzing a binary file just drag and drop it into the main window, the file contents will show up with address, hex view and ascii view:

![Main Window](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui1.png)

In the bottom part of the view theres an info box that will show the Hex, Dec, Oct and Bin value of the currently selected byte.

In the status bar the current address, file size and current Mode are shown.



The Go To Address feature make it very easy to jump to specific address in big files (or you can simply slide on the right)



### Editing

It is possible to edit the binary content by simply modifying the byte value, the modified values will be shown in red:

![Editing](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui7.png)

To revert any editing done just press Ctrl+Z or the icon Undo in the toolbar

### Find and Replace

A simple find and replace interface is useful in editing the binary file:

![Find and Replace](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui12.png)


### Advanced Find

This feature is very useful in forensics or whenever you have to do a pattern search on even huge files.
In the example below I have searched for the word "openwrt" in case insensitive mode.
The output is shown in a table. It is regex compliant, so complex pattern matching can be done.
It supports UTF8/UTF16/HEX searches.
The table columns show the address, the content in ASCII mode and the content in HEX mode. 
In the table are also shown some bytes before and some bytes after the target string, so to help finding the right occurrency.
A useful feature is that by clicking on a single row HexWalk goes to the relevant address.

![Advanced Find](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui8.png)

### Entropy Analysis

Entropy analysis is a very useful feature in binary analysis because it helps the reverser to find parts of binary 
file that are compressed/enctrypted. These parts in fact appear with a high value of entropy (next to 1.0).
Unencrypted/Uncompressed zones, like plain text have somewhat less entropy (approx 0.5-0.8).
Empty zones, like zero padding or ff padding have zero entropy.
A useful feature is that by clicking on the entropy graph the main windows goes to the relevant address

![Entropy Analysis](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui9.png)

### Binwalk Analysis

The integration with binwalk allows to parse the file looking for firmware signatures.
In the picture below openwrt binary is analysed with binwalk and the output is shown in the table.
Also here is possible to select a row and go to the specified address.
Moreover, by clicking on "Extract All" button binwalk extracts the contents of the binary file in a separated folder.
This feature is experimental on Windows because binwalk support there is only partial.

![Binwalk Analysis](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui6.png)

### Byte Patterns
In order to enhance your file analysis Hexwalk allows you to group bytes and tag them like shown in the example in the figure.
Byte patterns are very useful when parsing binary files that have a known header like the example shown below with a WAV file. 
![Byte Patterns](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui15.png)
Defining a new pattern is very easy, every pattern must have a:

- Name (should be unique, start with a letter and containing only letters and numbers, no spaces or hyphens allowed)
- Color (colors must be defined in #AABBCC format)
- Offset (the offset can be a decimal number, hexadecimal, or a math operation containing the name as a variable)
- Size (the size can be a decimal number, hexadecimal, or a math operation containing the name as a variable)
- Type (type can be Big Endian,Little Endian, Hex string or a String)
- Value (the content of the byte sequence)


![Byte Patterns Detail](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui16.png)

It is also possible to load and save a byte pattern sequence using the YAML format like shown below:
```
- name: MAGIC
  offset: 0
  size: 4
  color: #880000
  type: string
- name: FILE_SIZE
  offset: 4
  size: 4
  color: #008800
  type: leint
```

Follow the samples pattern provided with the release to better understand the pattern process



###  Diff Analysis

HexWalk can also compare two files byte to byte and search for differences like shown in picture

![Diff Analysis](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui13.png)

### Utility tools

Additional tools are available during the analysis by clicking in the Tools menu,
there is a number converter which converts Decimal/Hexadecimal/Binary numbers

![Converter](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui10.png)

and a Hash calculator that calculates the hash of the file in MD5, SHA1, SHA256

![Hash Calculator](https://github.com/gcarmix/HexWalk/blob/main/screenshots/hexwalk_gui11.png)








