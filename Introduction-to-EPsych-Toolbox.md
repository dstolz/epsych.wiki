### Note: This manual is a work in progress!

## Introduction to EPsych Toolbox for Matlab & TDT

The EPsych Toolbox was created in an effort to facilitate implementation of behavioral and electrophysiological experiments using [Tucker-Davis Technologies](http://www.tdt.com) hardware and software while leveraging the relatively easy to use [Matlab](http://www.mathworks.com/) programming environment.

This toolbox contains several GUIs designed to help the user to create, modify, and analyze behavioral and electrophysiological experiments quickly while still providing the flexibility for complete customization of nearly every aspect of the experiment through custom Matlab coding.  In addition, a number of custom macros are included with this toolbox to simplify implementation of operant conditioning paradigms using real-time processors with [TDT RPvds circuits](http://www.tdt.com/rpvdsex.html).

### Approach

- **RPvds and TDT hardware**: Time-critical components
- **Matlab software**: Parameterization, visualization, interactivity, programmatic control

Since real-time, deterministic programming is extremely difficult or impossible using basic Matlab, all real-time (deterministic) events should take place in [RPvds](http://www.tdt.com/rpvdsex.html) circuits running on TDT hardware.  This includes stimulus generation, monitoring subject responses, timing of subject responses, triggering reward or punishment, etc.

Aspects of the experiment which do not require *precise timing* can be accomplished in Matlab.  EPsych GUIs and code have been designed to perform as best as I know how under the limitations of Matlab running on Windows.  Parameterization of experiments, display of performance and other data, as well as programmatic selection of stimulus parameters and experimenter interaction can be done in Matlab.  

### Computer Requirements

Basic recommended system includes:
- Quad core or better with at least 4 GB RAM (faster and more is better)
- Windows 7 64-bit or newer (not yet fully tested on Windows 8.1 or 10)
- Matlab 64-bit R2012b or newer (initially developed on R2012b and some incompatibilities may exist with earlier versions of Matlab)
- Latest TDT drivers (v80 tested)
