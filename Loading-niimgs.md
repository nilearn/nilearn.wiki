Two functions are needed:
* `check_niimg` to load 3D images only
* `check_niimgs` to load 4D images only

# `check_niimg`

Possible input:
* Path to nifti file
* nibabel.Nifti1Image

Contract:
* Nifti must be 3D or 4D with shape [..., 1]. In the latter case, it will be converted to 3D.

Output:
* 3D nibabel.Nifti1Image

# `check_niimgs`

Possible input:
* Path to 4D nifti file
* List of paths to nifti files
* nibabel.Nifti1Image
* list of nibabel.Nifti1Image

Contract:
* Input must be 4D or list of 3D files with same affine.
* 3D images are not allowed but [3D_nifti] works.
* 4D image with shape [..., 1] is accepted and will be loaded accordingly

Output:
* 4D nibabel.Nifti1Image

# Idea

I think that usage has shown our need to separate 3D and 4D images. Some files are inherently 3D (mask, labels), others are 4D (atlases). Iterating on a 4D structure should output 3D structure. This is why I think that we should set an explicit difference in the code, for example by creating Nifti1Image subtypes:
```python
class Niimage(nibabel.Nifti1Image):
    def __init__(self, *args, *kwargs):
        # Ensure that data is 3D
        pass
```

And the same for Niimages. This may seem odd at first but it solves a lot of programming patterns we had in nilearn because it underlines the *intention* of the user. For example, we avoided polymorphic functions because dimensionality checks were too hazardous. Here, we can say that NiftiMasker.transform takes Niimage or Niimages, but not a list of them (note that a list of Niimage is not a Niimages, it is a list of Niimage).

In my mind, it solves a lot of ambiguous situations in nilearn but I know that it will displease some people around here.