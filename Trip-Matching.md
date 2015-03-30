For the trip matching the initial algorithm used for feature extraction was the Ramer-Douglas-Peucker algorithm (RDP). 

This algorithm can take a series of points and de-feature it so that only a handful of points remain, but still retains the approximate shape of the original list of points. 
From a practical standpoint, this approach reduced most of the trips, which had several hundred or a few thousand points to a few dozen.

We ran the algorithm at different sensitivities and ensembled the results which made our probabilistic estimates of whether a trips was rivern by the given driver much more robust.