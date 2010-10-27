Styles are specified using -s on the command line. More than one style can be applied. 

Most styles currently only have an effect on SVG output.

Color
--------
Color gluons green, coloured particles are red, anticolored particles are blue and photons are orange.

FancyLines
-----------------
Draw gluons as loops and photons and bosons as wiggly lines. Can cause problems with large graphs or machines with little memory.

QCDColor
---------------
This style colors QCD particles according to their color content; assigning red/green/blue to the color values. Since generators often have more than three colors; this might result in physically strange effects (i.e. green/antigreen gluons).

QCDRainbow
--------------------
This also colors QCD particles; but tries to assign a unique (full chroma) color to each particle. The anticolor is represented by a lighter color with the same hue.

