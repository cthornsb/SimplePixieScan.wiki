# Online Mode

[Cory R. Thornsberry](cthornsb@vols.utk.edu)

Last updated: September 12, 2019

SimpleScan has the ability to process incoming data in real-time (referred to as *online*)
in addition to processing existing data files (*offline*). Online mode may also be used in
conjunction with [shared-memory mode](https://github.com/cthornsb/SimplePixieScan/wiki/Shared-Memory)
in order to view detector data in real-time.

**NOTE:** Online mode requires ncurses to be installed and for you to have built simpleScan
with the `-DUSE_NCURSES` option enabled.

## Starting simpleScan in Online Mode

I'll assume the user is familiar with the basics of how to run simpleScan (if not, please
refer to [Getting Started](https://github.com/cthornsb/SimplePixieScan/wiki/Getting-Started) 
first).

To start simpleScan in online mode, simply use the `--online` command flag

```
simpleScan -i data.ldf -o data.root --online -f
```

Notice this time that we remove the `-b` flag because we need the interactive terminal in
order to interact with the online plotting screen. The program brings up a TCanvas window
named *Scanner Canvas* as shown below.

![Default Scanner Canvas](images/ScannerCanvas.png "Default Scanner Canvas")

```
Scanner $
[STOP] Acquisition stopped.
```

The command prompt `Scanner $` is shown as well as the status indicator, letting us know
that simpleScan is waiting for us to do something. 

## Online Commands

if you type `help`, simpleScan will print a list of valid online commands which are available to the
user. The top-most commands

```
Scanner $ help
  Help:
   debug               - Toggle debug mode flag (default=false)
   quiet               - Toggle quiet mode flag (default=false)
   quit                - Close the program
   help (h)            - Display this dialogue
   version (v)         - Display Poll2 version information
   run                 - Start acquisition
   stop [offset]       - Stop acquisition
   file <filename>     - Load an input file
   rewind [offset]     - Rewind to the beginning of the file
   sync                - Wait for the current run to finish
   tell                - If stopped, display the current file position
   restart [offset]    - Stop the scan and restart from the beginning of the file
   event-width <width> - Set the width of raw events (in ns, default=500)
```

are for setting parameters pertaining to the run-control and are available even when running in offline 
mode. The lower commands 

```
   refresh [update]           - Set refresh frequency of online diagnostic plots (default=5000).
   list                       - List all plottable online histograms.
   clear                      - Clear the canvas.
   zero [hist]                - Zero a histogram.
   set <pad> <hist> [ID]      - Set the histogram to draw to part of the canvas.
   setopt <pad> [opt]         - Set (or un-set) the draw option for a displayed histogram.
   xlog <pad>                 - Toggle the x-axis log/linear scale of a specified histogram.
   ylog <pad>                 - Toggle the y-axis log/linear scale of a specified histogram.
   zlog <pad>                 - Toggle the z-axis log/linear scale of a specified histogram.
   xrange <pad> <min> <max>   - Set the x-axis range of a histogram displayed on the canvas.
   yrange <pad> <min> <max>   - Set the y-axis range of a histogram displayed on the canvas.
   unzoom <pad> [x|y]         - Unzoom the x-axis, the y-axis, or both.
   range <pad> <xmin> <xmax> <ymin> <ymax>   - Set the range of the x and y axes.
   draw <data|raw|stats> [expr] [gate] [opt] - Draw a histogram using TTree::Draw().
```

are used to control display of online histograms. These commands will be discussed in more detail
in the next section.

## Using the Online Analysis Histograms

If we type the command `run`, the simpleScan will begin processing the file (or shared-memory 
stream), as shown in the image below.

![Default Scanner Canvas](images/ScanRunning.png "Default Scanner Canvas")

As simpleScan processes the file, it will occasionally fill the histograms which are shown
on the canvas.

![Scanner Canvas Filled](images/ScannerCanvasFilled.png "Scanner Canvas Filled")

By default, the histograms are refreshed every 5000 events. If the scan is taking a while, 
we can fill the histograms manually by typing the command `refresh` or setting the auto-fill 
to a lower value by typing `refresh [num]`.

The three histograms which are displayed by default are diagnostic histograms which show the
number of counts per channel, the channel number versus trace maximum, and the channel number
versus trapezoidal filter energy respectively. We can change any of the 4 canvas pads to
whichever histogram we want.

Each processor has its own internal histograms which it is responsible for filling with physics
data. We can get a list of these histograms by typing `list`

```
Scanner $ list
OnlineProcessor: Displaying list of plottable histograms.
 0: chanCounts  2d      Recorded Counts for Module vs. Channel
 1: chanMaxADC  2d      Channel vs. Max ADC
 2: chanEnergy  2d      Channel vs. Filter Energy
 3: trigger_h1  1d      Trigger TQDC
 4: trigger_h2  1d      Trigger Phase
 5: generic_h1  1d      Generic Location vs. TOF [ 2 3 ]
 6: generic_h2  1d      Generic Location vs. TQDC [ 2 3 ]
 7: generic_h3  2d      Generic TOF vs. L [ 2 3 ]
 8: generic_h4  2d      Generic TOF vs. Max ADC [ 2 3 ]
 9: generic_loc 1d      GenericBar Location
```

I have detectors of type *trigger* and *generic* defined in my map file, and so I see histograms
related to those two types. Notice that for some of the generic histograms, there are two numbers 
included after the histogram titles. These numbers indicate the channel IDs which I defined as being 
*generic* types. SimpleScan will allow me to plot *generic_h1*, *h2*, *h3*, and *h4* for either 
detector ID=2 or ID=3.

We can set the histogram to a canvas pad by using the `set <pad> <hist> [ID]` command. The argument
*pad* is the index (starting from zero) of the pad to set, *hist* is the histogram number shown when
we typed `list`, and *ID* is the detector ID (if applicable). I'll set the four pads to new histograms
using

```
set 0 5
set 1 5 2
set 2 6
set 3 6 2
```

Yours will probably vary depending on how your detectors are mapped. This is just an example. When we
set each histogram, simpleScan does a readback to let us know it updated it correctly.

```
Scanner $ set 0 5
Scanner: Set TPad 0 to histogram ID 5.
Scanner $ set 1 5 2
Scanner: Set TPad 1 to histogram '5', detID=2.
Scanner $ set 2 6
Scanner: Set TPad 2 to histogram ID 6.
Scanner $ set 3 6 2
Scanner: Set TPad 3 to histogram '6', detID=2.
```

We're using histograms 5 and 6 for two pads each. Pad 0 and 2 are not given a *detID* and thus will show 
all detectors defined with type *generic*. Running the scan will fill these histograms as shown below.

![Generic Detector Histograms](images/GenericDetHists.png "Generic Detector Histograms")

**NOTE:** Some detector types (such as dual-sided bars and PSPMT detectors) have more than one channel
per detector. Only one ID per detector will show up in the ID field as described above. 

To reset a specific histogram simply type `zero [hist]`, where *hist* is the index of the histogram in
the list shown earlier. Or, to reset all histograms, type `zero` with no argument. This is especially
useful when scanning live data (using Poll2's shared-memory mode output stream), where you may want to
see how changes effect the detector spectra without restarting the scan every time a change is made.

The ROOT draw option (e.g. *COLZ*, *SURF*, etc) for a currently displayed histogram may be set using the 
`setopt` command. The default option is *COLZ*, but it may be changed to any option known to ROOT (see 
documentation for the [THistPainter class](https://root.cern/doc/master/classTHistPainter.html#HP01b)).
Currently, the draw option may only be set for 2d histograms. 

### Interacting with the Canvas

The user may interact with the online canvas as they would any other ROOT TCanvas. However, due to the 
way simpleScan updates the canvas, user settings are cleared every time it is refreshed. This includes
any changes to the canvas pad properties using the editor or the drop down menus. A workaround for this is
to simply stop the scan and edit the settings. This is useful, for example, if you wish to take a screenshot 
of one of the histograms. Just note that all settings will be reset the next time the canvas is refreshed.

Currently, there are commands to set one of the three histogram axes to logarithmic (or back to linear) as
well as zooming or un-zooming the range of one of the axes. 

The commands `xlog`, `ylog`, and `zlog` take a canvas pad index as an argument and will toggle the logarithmic 
axis of the histogram currently drawn on that pad either on or off. This change is persistent to the histogram
and will be retained by that histogram even if you switch the pad to a different one. 

Similarly, the commands `xrange` and `yrange` take a pad index (as well an upper and lower limit) and will
permanently set the user range of the histogram currently drawn on that pad. The command `range` may be used
to set the range of the X and Y axes simultaneously. This range may be un-set by typing `unzoom` and 
specifying the pad index. Additionally, you may specify either the X or the Y axes to clear only one
of them (by typing *x*, *X*, or *0* for the x-axis or *y*, *Y*, or *1* for the y-axis).

### The draw Command

If the histogram you want isn't defined in the list of pre-built ones, you may use the `draw` command to
dynamically generate new histograms. The syntax for this command is `draw <data|raw|stats> <expr> [gate] [opt]` 
and it works the same as TTree::Draw(). 

The `draw` command is powerful, as it draws directly from the TTree which is being filled. It is, however, 
difficult to use because you need to know the exact name of the variable which you wish to draw. For example,
I have two *generic* type detectors defined in my map. I can obtain the structure of the branch for the *generic*
detector type by looking at a simpleScan output file.

![Generic Data Structure](images/GenericDataStructure.png "Generic Data Structure")

The branch has four values *tof*, *tqdc*, *loc*, and *mult*. So I can draw any of these variables on the fly
using the `draw` command. 

```
Scanner $ draw data generic.tqdc:generic.tof>>(250,-200,400,250,0,350000) generic.loc==2 COLZ
```

simpleScan accepts the command and shows us exactly what it's doing. It prints the ROOT draw command which
it is using as well as the return value of that call (the number of entries in the resulting histogram).

```
 data->Draw("generic.tqdc:generic.tof>>(250,-200,400,250,0,350000)", "generic.loc==2", "COLZ")
 draw: 95357
```

A new canvas is opened and the histogram we specified is drawn.

![Draw Command Canavs](images/DataCanvas.png "Draw Command Canvas")

**NOTE:** I set the z-axis to logarithmic via the canvas editor.

In addition to *data*, there are two other output trees. The *raw* and *stats* trees are only available if
the `--raw` and the `--stats` flags are enabled respectively. The *raw* tree contains the trigger time and
trapezoidal filter energies while the *stats* tree contains raw-event window and timing information. These
two trees are really only useful for debugging and are disabled by default.

## Modifying Online Histograms

All online histograms are hard-coded in that all histogram fills are set at compile time inside of each 
detector processor. However, all histogram setup options (range, bins, titles, etc) are read from a
configuration file at runtime. When running in online mode, simpleScan reads histogram setup parameters
from *hist.dat*.

An excerpt from the example *hist.dat* config file included with simpleScan is shown below.

```
generic:TOF:ns:200:-100:100
generic:TQDC:a.u.:200:0:20000
generic:TOF:ns:200:-100:100:L:a.u.:200:0:20000
generic:TOF:ns:200:-100:100:Max ADC:Channels:200:0:4095
```

We see definitions for *generic* type histograms. These two correspond to *generic_h1*, *h2*, *h3*, and *h4*
which we saw when we listed all histograms with the `list` command above. Note that the *generic* type has
definitions for both 1d and 2d histograms (as denoted by the number of parameters in the definition string).

We can modify the range and number of bins for any of the histograms we wish to use with this config file. 
The syntax for a histogram definition is a **colon delimited** string with the format

```
TYPE:XTITLE:XUNITS:XBINS:XLOW:XHIGH[:YTITLE:YUNITS:YBINS:YLOW:YHIGH]
```

where all fields are summarized in the table below.

| Field   | Data Type | Description |
|---------|-----------|-------------|
| TYPE    | string    | The detector type (matches the types from the map file)
| XTITLE  | string    | The title of the x-axis
| XUNITS  | string    | The name of the units of the x-axis
| XBINS   | integer   | The number of bins along the x-axis
| XLOW    | float     | The minimum of the x-axis
| XHIGH   | float     | The maximum of the x-axis
| YTITLE  | string    | The title of the y-axis
| YUNITS  | string    | The name of the units of the y-axis
| YBINS   | integer   | The number of bins along the y-axis
| YLOW    | float     | The minimum of the y-axis
| YHIGH   | float     | The maximum of the y-axis

Note that all y-axis fields are omitted for 1d histograms. Modifying existing histograms is easy, as 
demonstrated. Adding new histograms requires modifying the source code and re-compiling. There is 
currently no way to add a new histogram at runtime.
