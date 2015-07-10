Practical information
======================

* Where and how: https://github.com/mne-tools/mne-python/wiki/NeuroCoding-2015

* Discussion: https://github.com/nilearn/nilearn/issues/616

* Milestone (the set of issues that we'd like tackled): https://github.com/nilearn/nilearn/milestones/july_2014_sprint

People present and tasks
=========================

* Gael Varoquaux: reviewing and merging
* Bertrand Thirion (**July 15-17**): Nistats [pandas-based design matrices] + some of [[#535](../issues/535), [#489](../issues/489), [#445](../issues/445), [#212](../issues/212), [#194](../issues/194)]
* Alexandre Abraham: dictionary learning integration ([#634](../issues/634)) with Arthur, region extraction methods ([#633](../issues/633)) with Kamalakar
* Elvis DOHMATOB: Merge SpaceNet / sparse-models PR [#219](../issues/219) into master. A necessary condition is to kill all issues concerning this PR, mainly [#265](../issues/265), [#286](../issues/286),  [#402](../issues/402), and [#635](../issues/635).
* Michael Hanke (Jul 13-14):
  1. Re-use of nilearn components in other frameworks (treatment of NIfTI images [#380](../issues/380); wrappers in PyMVPA)
     https://github.com/PyMVPA/PyMVPA/blob/master/mvpa2/clfs/skl/base.py
     https://github.com/PyMVPA/PyMVPA/blob/master/mvpa2/mappers/skl_adaptor.py
  2. Implementation of convenience IO functionality for future BIDS-compliant fMRI datasets
     http://bids.neuroimaging.io -- there is a connection with Bertrand's task
* Thomas Deneux: visitor, will learn about nilearn by trying to take on a "beginner" task
* Salma Bougacha (July 15 or 16, may be remotely): nilearn tangent space embedding PR [#227], pyHRF (doc /GLM)
* Chris Gorgolewski: Neurovault downloader ([#640](../issues/640)), visualisation([#639](../issues/639), [#545](../issues/545), [#455](../issues/455), [#212](../issues/212)), anything BIDS related.