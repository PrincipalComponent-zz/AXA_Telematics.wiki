These are the features we extracted, contained in `featurematrix1.csv`

# Preprocessing

### 1. Speed & Acceleration

Speed was computed by the euclidean distance between subsequent coordinates _(1st derivative; coordinates are sampled at 1s-intervals)._

Acceleration was computed by the difference between subsequent (smoothed) speeds _(2nd derivative)_

### 2. Speed Smooting

The computed speed was smoothed using a moving average at a window length of 10.

# Feature Extraction

For every trip, the following **81 features** were extracted, resulting in a **[547200 x 81] matrix**.
The numbers in front of the feature specify the coloumn number in the matrix.

* 1-25 `speed_quantiles`  

          2% - 99% quantiles of smoothed speed in 25 increments (0.02, 0.06041667,  0.10083333,...,0.90916667,  0.94958333,  0.99)

      ```
          ss.mstats.mquantiles(smooth_speed,np.linspace(0.02,0.99,25))
      ```
   
* 26-50 `accel_quantiles`  

         2% - 99% quantiles of smoothed acceleration in 25 increments 

      ```
         ss.mstats.mquantiles(smooth_accel,np.linspace(0.02,0.99,25))
      ```
   
* 51-60 `head_quantiles_x`  

        2% - 99% quantiles of heading direction changes in x in 10 increments 
   
* 61-70 `head_quantiles_y`

        2% - 99% quantiles of heading direction changes in y in 10 increments 

* 71 `duration`     trip duration in seconds (=number of data points)
* 72 `total_dist` 

     trip distance in meters (=sum over euclidean distance between coordinates)

* 73 `stopping time` 

     what fraction of the trip time did they car not move, i.e speed<1m/s? (time normalized by total time)

* 74 `std_speed`           standard deviation (SD) speed   
* 75 `std_breaking`        SD negative acceleration
* 76 `std_acceleration`    SD acceleration (negative & positive)
* 77 `std_posAccel`        SD positive acceleration
* 78 `mean_posAccel`       mean positive acceleration
* 79 `max_posAccel`        maximum value positive acceleration
* 80 `n_stops`                number of stops, i.e. where
* 81 `hometrip`               

          boolean: does the trip end where it started? The trajectory was 
          converted to cell traversions. 
          If the last cell is equal to the first cell, hometrip is 1, 0 
          otherwise.