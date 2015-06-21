# Focus of the sprint

[TODO]

# Practical informations

Dates: 13th -- 17th of July 2015
Locations: not determined yet
* 13th, maybe Inria Saclay or Telecom
* 14th, probably La Paillasse
* 15th-17th: to be decided (Inria Saclay or Telecom)

# Pre sprint setup
Follow the instructions [there](http://nilearn.github.io/introduction.html#installation) to install all the dependencies, namely numpy, scipy, scikit-learn and matplotlib, if needed.

Please complain loudly if the instructions are not clear enough, improving them could be your first contribution to the sprint!

In order to contribute to nilearn, you need to fork the nilearn project going [there](https://github.com/nilearn/nilearn).

Clone your own github fork and add the original nilearn repo as a remote
```
git clone https://github.com/your_github_user_name/nilearn.git
cd nilearn
git remote add upstream https://github.com/nilearn/nilearn
```

Tests can be run from your nilearn repo:
```
nosetests -s nilearn
```

In case you need to generate the documentation:
```
cd /path/to/your/nilearn/repo
cd doc
make html
```

This will run the examples which can take a while (~10-20 minutes if you have already downloaded all the datasets and everything has been already cached with joblib, a bit more if nothing is cached and a lot lot more if you need to download some of the biggest datasets).

If your changes to the documentation doesn't involve running the examples, you can get away with ```make html-noplot``` which should be a lot quicker.

You can then browse the generated documenation doing something like:
```
your_favourite_browser _build/html/index.html
```

# Attendants

Please add your name below, if you are planning to attend. Also feel free to mention if you have something in mind you want to work on during the sprint:

* Alexandre ABRAHAM
* Bertrand THIRION: July 15-17 [Nistats + Nilearn e.g. old RPBI PR]
* Arthur MENSCH
* Kamalaker Dadi