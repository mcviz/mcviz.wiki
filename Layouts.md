Layouts can be specified on the command line using -l

More than one layout can be specified; though they may not be compatible. The order matters.

InlineLabels
-----------------
The default layout. Inserts particle labels as extra vertex in the center of the line.
Wreaks complete havoc on fdp, sfdp and related layout engines.

Feynman
-------------
Standard layout with particles as lines and interaction vertices as vertices. Labels are to the side of the lines.

Dual
-------
Layout where particles are drawn as vertices. More faithful to pythia log output; but usually quite cluttered.

FixHad
----------
Can be combined with InlineLabels, Feynman and Dual. Puts all hadronization vertices on one layer if using dot.