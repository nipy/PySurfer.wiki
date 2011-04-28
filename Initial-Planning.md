#Basic Organizational Principles#

##Package Structure##

Here's how I think what we (I, in some cases) have so far should be generally organized.

    PySurfer/
        pysurfer/
            __init__.py # duh
            io.py  # read_*() functions currently, eventually write_*() functions, maybe?
            viz.py # what is currently base.py -- objects that wrap mayavi stuff and provide a visualization interface
         bin/
            pysurfer  # tiny script that turns around and calls 'ipyhton -wthread _pysurfer-load.py *args'
            _pysurfer-load.py  # tksurfer-like command line interface to boot up a visualization and drop into IPython

The first thing you may not have seen yet is the stuff in bin/, which are some command-line oriented scripts to boot into IPython with a visualization running.  This is designed to, at the moment and probably in the long run, emulate tksurfer pretty closely.

## my comments (Alex) ##

+1 for separating data containers + IO and viz tools.

+1 (what I started to do in my pull request) for providing 2 ways to read .surf and .curv files:

   - with simple functions read_surf, read_curv, read_label
   - with an object (higher level interface) like the Surface object we have now. This relies on the proper definition of SUBJECTS_DIR to load a Surface + curvature + annotation from a FS database layout.

Regarding the viz I am not sure:

   - option 1: plain functions like view_surface(surf, overlay=np.array(...), vmin, vmax, cmap, cmap_overlay)
   - option 2: a Viewer object that takes an mlab.pipeline obtained with Surface.as_mesh() or directly a Surface container (maybe better to keep mlab out of io.py) + a numpy array for the overlay. I am not a big fan of the Brain object as I find it too restrictive. The Viewer object could then implement show_lat(), show_med(), rotate(), savefig(), make_movie() for easy scripting. For MEG an important aspect is the temporal dimension. An overlay as multiple columns for each time point. Also we often want to smooth the overlay just for visualisation. I already have pure python code for this.

also I would name the package surfer for import:

    >>> from surfer import Surface

that's it !

## scott's comments ##

All potential users have some knowledge of tksurfer, so to ease their transition to pysurfer I think we need to emulate its operation for the most part. I envision two (user) classes:

 - the surface class the represents any "viewable" object, whether that is a subjects hemisphere/surf/curv, a functional overlay, a M/EEG source space overlay, etc.  I think this object should be initialized with a filename OR a (subject and hemisphere and surf and curv). 
 - The viewer class is instantiated with at least one surface object. It maintains all mlab.pipelines (from each surface.get_mesh() ) and exposes show_med(), rotate(), and a hand-picked subset of tksurfer's scripting interface.

I didn't capitalize either class name because I'm not a fan of either one but don't have good suggestions for now. I think io.py and viz.py are good ways to organize but I'd only expose viz.py. 

##Core Python Package##

Then there's the python package itself in pysurfer/ which I think should be reorganized somewhat.  My proposal:

###io.py###
Move all functions that load data from disk to io.py as read_foo().  Eventually, if we add the ability to edit stuff/define ROIs, etc. then write_bar() routines can go there too.  

###viz.py###
viz.py (i'm open to other suggestions for this name, but it parallels nipy nicely) should define the objects that are interacted with in visualization.  I still think that a two-class model makes sense here -- one class that defines a pipeline/surface from Mayavi's perspective, and then another object that exposes and interface for scripting/operating in IPython.  At the moment, it seems natural to call these Surface() and Brain(), although again I'm not wedded to these names.  

We want to be careful about mentally overloading "surface", which means something from a Freesurfer perspective.  At the very least, it should be convention to refer to those surfaces (ie when distinguishing between the white/pial/inflated meshes) only by "surf", which is basically Freesurfer convention anyway.

The main reason the two-class model makes sense to me is that most visualizations involve at least two Mayavi pipelines (one for rendering the underlying brain and curvature, the other for the overlay.  three, if you want negative activations).  But it makes sense to have one class that serves as the interface, I think.  Open to feedback, though.

MLW: Better way to explain the labor division: io.py -- gets data from disc, returns as numpy arrays; viz.Surface -- takes numpy arrays, returns mayavi pipeline objects; viz.Brain -- takes mayavi pipeline objects, exposes Freesurfer-focused visualization interface.


I suppose I could see an argument for a three-class model, Brain, Geometry, Overlay, or something similar.  Also, Alex's MEG (EEG?) source localization stuff could maybe have a class too.  Classes for everything!


##The \'Brain\' Interface##

We should talk about what exactly we want to expose about the visualization directly, and then how to sensibly allow access to the underlying Mayavi machinery for those who know what they are doing.