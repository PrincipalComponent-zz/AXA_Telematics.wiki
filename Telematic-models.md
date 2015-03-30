This section describes our telematics modelling approach.

### Conversion of raw data to numpy arrays

This was only done for feature set 1, because Janto did this before he joined the team.

Being able to test your models as fast as possible without having to wait for a day or two is precious.
After one of our models took 1 or 2 days to compute, we converted the raw GPS data from .csv to .npy files. This saved a massive amount of time for I/O routines. I could now train one model in about 30min to 1 hour (on an old 4GB RAM laptop, running Windows 7 (64-bit)).

### Approach I : contrast drivers

This scheme was applied to feature set 1.

The framework in which I trained my models was supervised classification based on the trips of the current driver and a pool of trips from other drivers. The idea was that this would pick up separable, consistent driver characteristics.

The approach was to contrast a randomly chosen set of "contrast drivers" with the trips of each driver by assigning class labels. Subsequently, classifiers were trained on this "labeled" dataset.

### Choice of contrast drivers

1000  contrast trips form 1000 different drivers were sampled randomly and used as contrast set for every driver (800 contrast drivers were used for the random forest). If there to-be-processed driver was contained in this set the corresponding sample in the contrast set was ignored to prevent class similarity.

Including more contrast drivers didn't work for me as it slightly decreased performance.

### Models

The Random Forest (250 estimators) scored ~0.84, Logistic Regression (C=10) yielded ~0.76 when submitted
individually. Ensembling both solutions increased the score to 0.857.

### Local model evaluation

Artificial outlier injection. This correlated well with the LB score which justified using the LB score as a reference.

### Approach II : blockwise modelling

This scheme was performed on feature set 2 and 3.

The features were first broken into 28 separate blocks of 100 drivers per block (36 drivers for block 28) so that they could be more easily run in parallel.  The method for the Random Forest was to train on 175 routes for each driver, and then test on the other 25 routes.  This was
done 8 times so that all 200 routes were covered for every driver. We used 8205 ''false routes'', 
3 from every other driver. The routes used were route 5, 110, 151 from each driver. In this scheme we trained the Random Forest with 500 estimators and a maximum depth of 11. 

Subsequently we evaluated the model and recorded the probabilistic output.
