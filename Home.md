# **Welcome to the structural-variation repository!**

The structural-variation repository contains a suite of programs written in Python aimed at visualizing variant call data in a quick and simple fashion.
All programs are command line based to allow for server- and terminal-based usage. 

_SVread.py_ and _SVsee.py_ respectively handle processing and rendering (using matplotlib utilities) of VCF-formatted call data.

_SVpipe.py_ and _SVgui.py_ unite the two steps and thus go directly from VCF to image.

The produced figure consists of (in the least) a view of the currently selected chromosome/contig and the variants that have been called on it. Annotation data in the form of a GFF, BED or blast output file can be added as well as a heatmap corresponding to variant density, each displayed as individual track underneath the variant track.

_SVgui.py_ makes exploration of data as well as finding proper parameters for visualization easier with its simple, intuitive goal.

These tools were developed as part of a master thesis.

