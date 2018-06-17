**Note: this page is a work in progress and is not ready yet!**

### Background

APLpy has undergone significant internal refactoring to make use of [astropy.visualization.wcsaxes](http://docs.astropy.org/en/stable/visualization/wcsaxes/index.html), and these changes will be included in APLpy 2.0. However, since previous versions of APLpy have been widely used, I am putting out a beta release of APLpy 2.0 so that a few people can try it out with their existing scripts.

### Installing

To install APLpy 2.0beta1, you can do:

    pip instal aplpy --pre

If you use conda, you can also do:

    conda install -c astropy -c astrofrog/dev aplpy

### Documentation

The documentation for APLpy 2.0 can be found here: http://aplpy.readthedocs.io/en/latest/

### Trying out APLpy 2.0

I'd be interested in the following:

* Do your previous scripts work out of the box with the new APLpy? If not, what breaks or gives different results?

* Did you previously make use of private attributes on FITSFigure, such as e.g. ``_ax1`` or ``_ax2``? If so, what were you trying to do? (this will currently be broken)

* Are any parts of the new documentation unclear or out of date?

Please report any feedback, including 'it all works fine', in [this issue](https://github.com/aplpy/aplpy/issues/394)