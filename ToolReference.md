## style
Select styles that are applied to the graph

Tools of type 'style' are simple tools, and can be applied several times (if sensible)
This is a list of all styles with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --style FancyLines:1.0 or --style FancyLines:scale=1.0

  * FancyLines: Draw particle lines with arrows on them, and draw gluons with curls
       * scale='1.0': scale of the line effects 
  * QCDRGB: Apply RGBCMY colours arbitrarily according to QCD color.
  * Default: The default style. All lines are black, with no enhancements.
  * ThickenColor: This can be used to make a single (anti)colour line very thick, so that it 
    can be easily seen.
       * color_id='None': id of the color to thicken 
  * StatusColor: Colour by status codes
  * LineWidthPt: Make the particle line width dependent on the transverse momentum.
  * QCDRainbow: Colour particles according to their QCD color. Each colour+anticolour pair 
    gets a unique hue, with anti-colours brighter than the colours.
  * SimpleColors: Gluons are drawn green, coloured particles red and anti-coloured blue.
    Photons are orange, bosons magenta and leptons almond.

## layout
Select layout classes that are used to layout the graph Can also be applied multiple times.

All tools of the type 'layout' are merged into one class. There are 'base' classes (one of which must be included) and supplementary classes.
Here is a list of all layouts with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --layout DualDecongestedHad:1.0:helper_vertices=True

  * StringClusters (base): Causes strings to try and arrange the edges so that gluons go into 
    the middle, coloured particles come in on the left, and anti-colours arrive 
    on the right.
       * x='None': width 
       * y='None': height 
       * ratio='None': aspect ratio 
       * label_size='1.0': size of labels (1.0 is normal) 
       * gluid='None': label gluons 
  * FixIni (base): Place all of the initial vertices on the same rank.
       * x='None': width 
       * y='None': height 
       * ratio='None': aspect ratio 
       * label_size='1.0': size of labels (1.0 is normal) 
       * stretch='0.8': pull initial vertices apart, 1 is max 
  * FixHad (base): Place all of the hadronization vertices on the same rank.
       * x='None': width 
       * y='None': height 
       * ratio='None': aspect ratio 
       * label_size='1.0': size of labels (1.0 is normal) 
  * HardProcessSubgraph (base): Place all of the hadronization vertices on the same rank.
       * x='None': width 
       * y='None': height 
       * ratio='None': aspect ratio 
       * label_size='1.0': size of labels (1.0 is normal) 
  * Feynman (base): Produces something analagous to the familiar Feynman diagram. Beware though,
    event records are not really like feynman diagrams.
       * x='None': width 
       * y='None': height 
       * ratio='None': aspect ratio 
       * label_size='1.0': size of labels (1.0 is normal) 
       * gluid='None': label gluons 
  * Dual (base): The Dual layout, so named because it is the "Dual" in the graph sense of
    Feynman diagrams, shows particles as nodes.
      This layout uses the options label_size
       * x='None': width 
       * y='None': height 
       * ratio='None': aspect ratio 
       * label_size='1.0': size of labels (1.0 is normal) 
       * helper_vertices='True': add helper vertices if there are many-to-many vertices 
  * InlineLabels (base): Causes particle labels to "interrupt" particle edges, rather than be shown
    by the side of them.
       * x='None': width 
       * y='None': height 
       * ratio='None': aspect ratio 
       * label_size='1.0': size of labels (1.0 is normal) 
       * gluid='None': label gluons 

## transform
Select a transform that is applied to the graph Can be applied multiple times.

Tools of type 'transform' are simple tools, and can be applied several times (if sensible)
Here is a list of all transforms with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --transform Unsummarize:None:vno=None

  * Gluballs: Remove gluon self-interaction, replacing them all with one glu-vertex.
  * NoLoops: Drop loops from the graph
  * Shallow: Take only the first `drop_depth`
  * Unsummarize: Undo a summarization.
    Useful when used in combination with other transforms, 
    e.g. -v{gluballs,pluck,unsummarize}
       * pno='None': id of particle to unsummarize 
       * vno='None': id of vertex to unsummarize 
  * NoKinks: Remove vertices in the graph which have the same particle going in and out.

    These are, for example, recoil vertices in pythia events which are the
    particle recoiling against the whole event.
  * Pluck: Keep a specific vertex and particles travelling through it
       * vno_keep='None': id of vertex to pick 
  * Chainmail: So named because lots of gluons all going the same way looks like chainmail.

    This function removes sibling particles of the same type.
  * Clusters: Summarize all particles and vertices which decend from hadronization 
    vertices and tag them.

## layout-engine
If specified, pipes output through specified graphviz engine

Tools of type 'layout-engine' are simple tools, and can be applied several times (if sensible)
Here is a list of all layout-engines with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --layout-engine dot:False:orientation=TB

  * twopi (base)
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input 
       * extra='': extra graphviz options 
  * fdp (base)
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input 
       * extra='': extra graphviz options 
  * circo (base)
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input 
       * extra='': extra graphviz options 
  * neato (base)
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input 
       * extra='': extra graphviz options 
  * dot (base)
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input 
       * extra='': extra graphviz options 
       * orientation='TB': orientation of the graph (choices: 'LR', 'RL', 'TB', 'BT')
  * sfdp (base)
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input 
       * extra='': extra graphviz options 

## optionset
option set (hidden since we do not specify short_opt)

Tools of type 'optionset' are simple tools, and can be applied several times (if sensible)
This is a list of all optionsets with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --optionset demo:Dual or --optionset demo:layout=Dual

  * demo
       * layout='Dual': choose a layout to demo: Feynman, Dual or InlineLabels (choices: 'Feynman', 'Dual', 'InlineLabels')
  * cl

## annotation
Add an annotation specifying a property to the label 

Tools of type 'annotation' are simple tools, and can be applied several times (if sensible)
This is a list of all annotations with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --annotation pt:super or --annotation pt:position=super

  * color: Colour indices that the particle has
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')
  * index: Particle index in the event record
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')
  * status: Monte-Carlo status code for the particle
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')
  * pt: Particle transverse momentum (in Monte-Carlo units)
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')

## painter
Set the painter

All tools of the type 'painter' are merged into one class. There are 'base' classes (one of which must be included) and supplementary classes.
This is a list of all painters with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --painter webnavisvg:mcviz.svg or --painter webnavisvg:output_file=mcviz.svg

  * svg (base): Write out the result to plain SVG.
       * output_file='mcviz.svg': output filename 
  * dot (base): Writes out the graph in dot format
       * output_file='mcviz.svg': output filename 
  * navisvg (base): Write out additional javascript into the SVG, making it easy to navigate
    from a recent web browser, through click-drag and scrollwheel.
       * output_file='mcviz.svg': output filename 
