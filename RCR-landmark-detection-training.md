# Guide to train a RCR landmark detection model for facial landmark detection

This page explains how to use the app `rcr-train` to train a landmark detection model.

Note: This guide applies to the `devel` branch.

### You will need:
* LFPW with .pts landmarks from http://ibug.doc.ic.ac.uk/resources/facial-point-annotations/
* the OpenCV face detector (`haarcascade_frontalface_alt2.xml`)
* the mean from `superviseddescent/examples/data/mean_ibug_lfpw_68.txt`
* two configs, `superviseddescent/examples/data/rcr_training_22.cfg` and `superviseddescent/examples/data/rcr_eval.cfg`.

To train a model, just run `rcr-train` with all the arguments (adjust the paths!):

`$ rcr-train -d data/iBug_lfpw/trainset -m superviseddescent/examples/data/mean_ibug_lfpw_68.txt -f haarcascade_frontalface_alt2.xml -c rcr_training_22.cfg -e rcr_eval.cfg -t data/iBug_lfpw/testset -o out.bin`

This will produce a .bin file (nearly) identical to the model in the repo. “Nearly” identical because there is a little randomness involved in the perturbation. The model should have an accuracy of about 0.037 (error in % of the IED) on LFPW-test. The model from our paper achieves around 0.031 - there's a couple of improvements left to do in this library.

### Specifying which landmarks to train

In the file `rcr_training_22.cfg`, you can freely change the landmark IDs you want to train (they correspond to the indices found on the iBug homepage). The indices will be stored in the model and can later be used in `rcr-detect`. There's a few caveats at the moment with training models with more than around 40-45 landmarks - see below (especially on Linux).

**Be sure to always include the landmarks 37, 40, 43 and 46 when you train the model.** They will be used to calculate the inter eye distance and normalise the model update (and calculate the test error). You can also edit `rcr_eval.cfg` and specify a list of landmarks for each eye (see `rightEye`, `leftEye`) - the average of them will be used as the eye center. However, modifying this file is not thoroughly tested yet.

### Training time and important remarks

Make sure to enable `/OpenMP` in Visual Studio (go to Visual Studio project properties, under "C/C++"). There is a potential problem in Linux, see below.

The following are some reference numbers for training time and memory consumption on Windows with Visual Studio 2013/2015 (CPU is a i7-4700MQ):

| num landmarks | training time | RAM usage |
|---------------|---------------|-----------|
| 22            |  5 minutes    |  ~6 GB    |
| 42            | 15 minutes    | ~11 GB    |
| 68            | ~45 minutes   | too much :-) |

**Note 1**: On Linux, Eigen does not seem to parallelise its `PartialPivLU` with `-fopenmp`, even though [it should](http://eigen.tuxfamily.org/dox/group__TopicLinearAlgebraDecompositions.html). But I only did a quick test and may be wrong. If it is in fact a problem of Eigen, I am not sure what we can do - we're inverting a huge matrix and it just takes time without parallelisation. It looks like it takes 5x or more longer on Linux at the moment.

**Update**: `gcc-4.8.2` parallelises `PartialPivLU` just fine with `-fopenmp`, so the training time should be similar to the timings in above table. It does **not** however parallelise on `clang-3.5` and `clang-3.7.0-svn239158`. I guess for now this means: prefer to compile with gcc under Linux.

**Note 2**: RAM usage is probably higher than it should be, I'll look into it after 15 June.