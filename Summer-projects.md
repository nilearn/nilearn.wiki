Examples: gallery and IPython notebooks
=========================================

nilearn, scikit-learn, scipy-lectures, and other projects use different variants of a Python script (https://github.com/nilearn/nilearn/blob/master/doc/sphinxext/gen_rst.py) and CSS rules to generate a gallery from their examples (see for instance http://nilearn.github.io/auto_examples/index.html).

The goals of this project is:
* To add the functionality to generate IPython notebooks alongside with the gallery:
  - For this, the examples would be turned into notebooks that would be hosted on-line
* To establish a separate repository to host this code and avoid redundancy across scikit-learn, nilearn, ...
* To merge the enhancements and cleanups that have been done in nilearn and scikit-learn to this code
