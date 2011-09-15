## style
Select styles that are applied to the graph

Tools of type 'style' are simple tools, and can be applied several times (if sensible)
Here is a list of all styles with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --style LineWidthPt:1.0:min=0.1

  * **Default**:
    [/tools/styles/styles.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/styles/styles.py)
    The default style. All lines are black, with no enhancements.

  * **FancyLines**:
    [/tools/styles/styles.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/styles/styles.py)
    Draw particle lines with arrows on them, and draw gluons with curls
       * scale='1.0': scale of the line effects

  * **LineWidthPt**:
    [/tools/styles/styles.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/styles/styles.py)
    Make the particle line width dependent on the transverse momentum.
       * scale='1.0': scale of the line effects
       * min='0.1': minimal width of a line

  * **QCDRGB**:
    [/tools/styles/qcd.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/styles/qcd.py)
    Apply RGBCMY colours arbitrarily according to QCD color.

  * **QCDRainbow**:
    [/tools/styles/qcd.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/styles/qcd.py)
    Colour particles according to their QCD color. Each colour+anticolour pair 
    gets a unique hue, with anti-colours brighter than the colours.

  * **SimpleColors**:
    [/tools/styles/styles.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/styles/styles.py)
    Gluons are drawn green, coloured particles red and anti-coloured blue.
    Photons are orange, bosons magenta and leptons almond.

  * **StatusColor**:
    [/tools/styles/styles.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/styles/styles.py)
    Colour by status codes

  * **ThickenColor**:
    [/tools/styles/styles.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/styles/styles.py)
    This can be used to make a single (anti)colour line very thick, so that it 
    can be easily seen.
       * color_id='None': id of the color to thicken


## layout
Select layout classes that are used to layout the graph.Can also be applied multiple times.

All tools of the type 'layout' are merged into one class. There are 'base' classes (one of which must be included) and supplementary classes.
Here is a list of all layouts with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --layout Circle:1.0:scale=1.0

  * **Circle** (base):
    [/tools/layouts/circle.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layouts/circle.py)
    
       * x='None': width
       * y='None': height
       * ratio='None': aspect ratio
       * label_size='1.0': size of labels (1.0 is normal)
       * gluid='None': label gluons
       * scale='1.0': length scale
       * view='side': view on the event (choices: 'front', 'side', 'eta_pt')
       * phi='0.0': rotate the view in phi [radian]
       * pt='0.0': minimum pT for a particle to be fixed [GeV]

  * **Dual** (base):
    [/tools/layouts/dual.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layouts/dual.py)
    The Dual layout, so named because it is the "Dual" in the graph sense of
    Feynman diagrams, shows particles as nodes.
      This layout uses the options label_size
       * x='None': width
       * y='None': height
       * ratio='None': aspect ratio
       * label_size='1.0': size of labels (1.0 is normal)
       * helper_vertices='True': add helper vertices if there are many-to-many vertices


  * **Feynman** (base):
    [/tools/layouts/feynman.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layouts/feynman.py)
    Produces something analagous to the familiar Feynman diagram. Beware though,
    event records are not really like feynman diagrams.
       * x='None': width
       * y='None': height
       * ratio='None': aspect ratio
       * label_size='1.0': size of labels (1.0 is normal)
       * gluid='None': label gluons

  * **FixHad** (base):
    [/tools/layouts/extra.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layouts/extra.py)
    Place all of the hadronization vertices on the same rank.
       * x='None': width
       * y='None': height
       * ratio='None': aspect ratio
       * label_size='1.0': size of labels (1.0 is normal)

  * **FixIni** (base):
    [/tools/layouts/extra.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layouts/extra.py)
    Place all of the initial vertices on the same rank.
       * x='None': width
       * y='None': height
       * ratio='None': aspect ratio
       * label_size='1.0': size of labels (1.0 is normal)
       * stretch='0.8': pull initial vertices apart, 1 is max

  * **HardProcessSubgraph** (base):
    [/tools/layouts/extra.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layouts/extra.py)
    Place all of the hadronization vertices on the same rank.
       * x='None': width
       * y='None': height
       * ratio='None': aspect ratio
       * label_size='1.0': size of labels (1.0 is normal)

  * **InlineLabels** (base):
    [/tools/layouts/feynman.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layouts/feynman.py)
    Causes particle labels to "interrupt" particle edges, rather than be shown
    by the side of them.
       * x='None': width
       * y='None': height
       * ratio='None': aspect ratio
       * label_size='1.0': size of labels (1.0 is normal)
       * gluid='None': label gluons

  * **Phi** (base):
    [/tools/layouts/phi.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layouts/phi.py)
    
       * x='None': width
       * y='None': height
       * ratio='None': aspect ratio
       * label_size='1.0': size of labels (1.0 is normal)
       * gluid='None': label gluons
       * scale='1.0': length scale

  * **StringClusters** (base):
    [/tools/layouts/feynman.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layouts/feynman.py)
    Causes strings to try and arrange the edges so that gluons go into 
    the middle, coloured particles come in on the left, and anti-colours arrive 
    on the right.
       * x='None': width
       * y='None': height
       * ratio='None': aspect ratio
       * label_size='1.0': size of labels (1.0 is normal)
       * gluid='None': label gluons



## transform
Select a transform that is applied to the graph.Can be applied multiple times.

Tools of type 'transform' are simple tools, and can be applied several times (if sensible)
Here is a list of all transforms with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --transform Pluck:3:keep_down=8

  * **Chainmail**:
    [/tools/transforms/transforms.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/transforms.py)
    So named because lots of gluons all going the same way looks like chainmail.
    
    This function removes sibling particles of the same type.

  * **Clusters**:
    [/tools/transforms/transforms.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/transforms.py)
    Summarize all particles and vertices which decend from hadronization 
    vertices and tag them.

  * **Gluballs**:
    [/tools/transforms/transforms.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/transforms.py)
    Remove gluon self-interaction, replacing them all with one glu-vertex.

  * **MergeVertices**:
    [/tools/transforms/transforms.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/transforms.py)
    Merge vertices by position. Required by some generators which don't connect 
    particles together.

  * **NoKinks**:
    [/tools/transforms/transforms.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/transforms.py)
    Remove vertices in the graph which have the same particle going in and out.
    
    These are, for example, recoil vertices in pythia events which are the
    particle recoiling against the whole event.

  * **NoLoops**:
    [/tools/transforms/transforms.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/transforms.py)
    Drop loops from the graph

  * **OnlyHard**:
    [/tools/transforms/selections.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/selections.py)
    Select only the hard interaction

  * **Pluck**:
    [/tools/transforms/transforms.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/transforms.py)
    Keep a specific vertex and particles travelling through it
       * vno_keep='3': id of vertex to pick
       * keep_down='8': max depth to descend from vertex
       * keep_up='20': max depth to ascend from vertex

  * **Shallow**:
    [/tools/transforms/transforms.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/transforms.py)
    Take only the first `drop_depth`

  * **Unsummarize**:
    [/tools/transforms/transforms.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/transforms/transforms.py)
    Undo a summarization.
    Useful when used in combination with other transforms, 
    e.g. -v{gluballs,pluck,unsummarize}
       * pno='None': id of particle to unsummarize
       * vno='None': id of vertex to unsummarize


## layout-engine
If specified, pipes output through specified graphviz engine

Tools of type 'layout-engine' are simple tools, and can be applied several times (if sensible)
Here is a list of all layout-engines with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --layout-engine dot:False:orientation=TB

  * **circo** (base):
    [/tools/layout_engines/graphviz.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layout_engines/graphviz.py)
    
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input
       * extra='': extra graphviz options

  * **dot** (base):
    [/tools/layout_engines/graphviz.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layout_engines/graphviz.py)
    
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input
       * extra='': extra graphviz options
       * orientation='TB': orientation of the graph (choices: 'LR', 'RL', 'TB', 'BT')

  * **fdp** (base):
    [/tools/layout_engines/graphviz.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layout_engines/graphviz.py)
    
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input
       * extra='': extra graphviz options

  * **neato** (base):
    [/tools/layout_engines/graphviz.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layout_engines/graphviz.py)
    
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input
       * extra='': extra graphviz options

  * **sfdp** (base):
    [/tools/layout_engines/graphviz.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layout_engines/graphviz.py)
    
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input
       * extra='': extra graphviz options

  * **twopi** (base):
    [/tools/layout_engines/graphviz.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/layout_engines/graphviz.py)
    
      This layout-engine uses the options extra_gv_options
       * dump='False': dump raw graphviz input
       * extra='': extra graphviz options


## optionset
option set (hidden since we do not specify short_opt)

Tools of type 'optionset' are simple tools, and can be applied several times (if sensible)
This is a list of all optionsets with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --optionset demo:Dual or --optionset demo:layout=Dual

  * **cl**:
    [/tools/optionsets/optionsets.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/optionsets/optionsets.py)
    

  * **demo**:
    [/tools/optionsets/optionsets.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/optionsets/optionsets.py)
    
       * layout='Dual': choose a layout to demo: Feynman, Dual or InlineLabels (choices: 'Feynman', 'Dual', 'InlineLabels')


## annotation
Add an annotation specifying a property to the label 

Tools of type 'annotation' are simple tools, and can be applied several times (if sensible)
This is a list of all annotations with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --annotation pdg:super or --annotation pdg:position=super

  * **color**:
    [/tools/annotations/annotations.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/annotations/annotations.py)
    Colour indices that the particle has
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')

  * **e**:
    [/tools/annotations/annotations.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/annotations/annotations.py)
    Particle energy (in Monte-Carlo units)
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')

  * **index**:
    [/tools/annotations/annotations.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/annotations/annotations.py)
    Particle index in the event record
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')

  * **pdg**:
    [/tools/annotations/annotations.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/annotations/annotations.py)
    Particle transverse momentum (in Monte-Carlo units)
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')

  * **pt**:
    [/tools/annotations/annotations.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/annotations/annotations.py)
    Particle transverse momentum (in Monte-Carlo units)
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')

  * **status**:
    [/tools/annotations/annotations.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/annotations/annotations.py)
    Monte-Carlo status code for the particle
       * position='super': position of the label (choices: 'super', 'sub', 'over', 'under')


## painter
Set the painter

All tools of the type 'painter' are merged into one class. There are 'base' classes (one of which must be included) and supplementary classes.
Here is a list of all painters with their arguments. Arguments are separated by colons ':'.
Arguments can be positional or specified by name.

Example: --painter navisvg:mcviz.svg:debug=False

  * **dot** (base):
    [/tools/painters/painters.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/painters/painters.py)
    Writes out the graph in dot format
       * output_file='mcviz.svg': output filename

  * **navisvg** (base):
    [/tools/painters/svg.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/painters/svg.py)
    Write out additional javascript into the SVG, making it easy to navigate
    from a recent web browser, through click-drag and scrollwheel.
       * output_file='mcviz.svg': output filename
       * debug='False': add debug information into the SVG

  * **svg** (base):
    [/tools/painters/svg.py](https://github.com/mcviz/repo/tree/master/mcviz/tools/painters/svg.py)
    Write out the result to plain SVG.
       * output_file='mcviz.svg': output filename
       * debug='False': add debug information into the SVG


