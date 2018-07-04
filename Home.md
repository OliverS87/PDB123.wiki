# Welcome to the PDB123 wiki!

PDB123 was developed as a student project during my time at the University of Tuebingen. The software is miles away from being finished, but it gives a good impression about the possibilities of 3D rendering of biomolecules with the JavaFX framework.

## What PDB123 does

PDB123 reads RNA structures from files in [PDB file format](https://www.rcsb.org/pdb/static.do?p=file_formats/pdb/index.html). The coordinates stored in these files are used to display an interactive 3D rendering of the polynucleotide. Hydrogen bonds between complementary bases are predicted (and displayed) based on interatomic distances. 
The predicted  basepairings are utilized to sketch the RNA secondary structure. Nucleotides can be highlighted in the 3D, 2D and '1D' representation. Highlighting events are passed through into all dimensions.

## What PDB123 does not
PDB123 is not an editor. PDB input files are only displayed, edits are (currently) not possible. The 2D and '1D' renderings are created from atomic positions in 3D. It is not possible to generate the 3D rendering from 2D inputs. Exporting images or animations are not yet supported. The software currently only supports PDB files exclusively containing RNA chains. Loading other PDB files may result in an error. Also, thanks to the flexibility of the PDB format, not all RNA-only PDB files may load correctly. 

## Getting started
The following demonstrates all features of PDB123 using PDB structure [2FDT](http://www.rcsb.org/structure/2FDT) (2FDT.pdb).

### Installation
PDB123 requires Java >= 8.0. Download the precompiled .jar file from the "bin" folder. Then start the application with `java -jar PDB123.jar`. Alternatively, download the sources and compile `javac GUI/Main/PDB123StartUp.java` and run `java GUI.Main.PDB123StartUp` from within the src folder.

### The main window
Run PDB123 and `File -> Open` 2FDT.pdb. After importing and rendering has finished, the 2D and 3D structure are shown in the upper-right and lower-right window. The nucleotide sequence is shown in the upper-left above the status message window.
![PDB123 main window](https://github.com/OliverS87/PDB123/blob/master/img/PDB123_main.png)
The 2D and 3D renderings can be rotated using the mouse. Ctrl+mouse translates the visualization and shift+mouse can be used to zoom. A click on a nucleotide in 1D, 2D or 3D highlights this position in all dimensions. Multiple nucleotides can be selected by holding the shift key. In 2D and 3D the hydrogen bond (and the donor/acceptor nucleotides) are highlighted on mouse click as well. In 3D, nucleotide components can be hidden using the check boxes on the bottom.

### Settings window
![PDB123 settings window](https://github.com/OliverS87/PDB123/blob/master/img/PDB123_Settings.png)

**H-bond detection sensitivity** defines the maximum allowed distance between potential donor/acceptor pairs for a hydrogen bond to be called. Lowering the sensitivity may reduce the number of detected bondings:


_Low sensitivity_
![Low H.-bond detection sensitivity](https://github.com/OliverS87/PDB123/blob/master/img/PDB123_lowsens.png)
_High sensitivity_
![High H-bond detection sensitivity](https://github.com/OliverS87/PDB123/blob/master/img/PDB123_highsens.png)

**Pseudoknot detection**: When activated, PDB123's visualization includes non-nested hydrogen bonds ([more information](https://en.wikipedia.org/wiki/Pseudoknot)). Those hydrogen bonds will be marked green in the 2D representation. This feature is not yet fully tested and may produce some creative results.

The **color by** radiobuttons switch the coloring scheme from nucleotide-specific to pyrimidine/purine-specific.

The **color selection** buttons allow the definition of individual colors for selected and unselected nucleotides.

### Statistics
PDB123 calculates some (simple) statistics for a loaded PDB file. The stats window is found in `View->Statistics`.
![PDB123 statistics](https://github.com/OliverS87/PDB123/blob/master/img/PDB123_Stats.png)