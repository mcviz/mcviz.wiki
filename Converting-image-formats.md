The SVG output of MCViz currently doesn't set the canvas size appropriately since vector images needn't have a preferred scale. This can cause issues if you try to convert images into different formats. You might end up with plots like this:

[[susy_broken.png|frame]]

Or pdf files with missing lines and huge numbers. To fix the canvas size, you can pass dimensions to the base layout. E.g:

    ./mcv -psvg -sSimpleColors -sFancyLines -tCut -tNoKinks -tGluballs -tChainmail -lFeynman:x=600:y=450 -lFixIni -lFixHad hepmc_skim.dat --output=susy.svg

[[susy_fixed.png|frame]]

Note the `-lFeynman:x=600:y=450` argument roughly sets the canvas size. The result may be smaller in one dimension due to different aspect ratios. It may also exceed these dimensions if elements get placed close to the edge.

To convert the SVG into PNG as above we recommend [Inkscape](https://inkscape.org/en/). Inkscape can be invoked at the command line like so:

    inkscape --without-gui --file=susy.svg --export-png=susy_fixed.png --export-area-drawing

Inkscape can also produce PDF:

    inkscape --without-gui --file=susy.svg --export-pdf=susy_fixed.pdf --export-area-drawing