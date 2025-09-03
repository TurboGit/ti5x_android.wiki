Of course as for the original TI-59, it is possible to use the LRN mode to enter a program. This may be tedious especially if the program is large.

The good news is that TI-5x comes with a set of Python scripts to do that directly from a computer.

Let's have a simple example with the following program:

` +`
 `1`
 `=`
 `R/S`

That is a program which just adds one to the typed number. To create a _plusone.ti5p_ program:

* Enter the program into a file named prog for example
* call makeprog Python tools (available in TI5x util directory) to create the program:

> makeprog plusone.ti5p progsrc00=prog

That's all. You now have _plusone.ti5p_ file in the current directory. Just upload it into your phone under the **Android/Data/net.obry.ti5x/files/Programs** directory (Programs should be created the first time). Now start the calculator on your Android Phone and access the "Load Program..." menu, the new program should be accessible.

Note that it is possible to create a card and an help file for the program. The card is an XML file (see example in the repository) and the help message an HTML file. Then just call makeprog:

> makeprog plusone.ti5p cardsrc00=plusone.xml progsrc00=prog help00=plusone.html
