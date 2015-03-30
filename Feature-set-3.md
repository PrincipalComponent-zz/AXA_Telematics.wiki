# Feature Extraction

These are the features we extracted contained in `featurematrix3.csv`

***

## Measurements
For a given trip, we just receive the (x,y) cartesian data sampled at 1second.
From this information we get:
* cartesian speed (x', y'), instantaneous and cumulated distance, speed (ie. the instantaneous distance)
* tangential acceleration (a_t), cartesian acceleration (x'', y'')
* curvature (K = \frac{|x'y''-y'x''|}{(x'^2+y'^2)^{3/2}})
* normal acceleration (v^2/K)

***

## Global Features
The following global features can be used:
* average-max-std speed
* max-std tangential acceleration
* max-std normal acceleration
* flying and total distance 

***

## Local Features

### Building local ranges
We define a set of speed range and curvature range
**Speed Range**
We define the variable Speed_INT and the following constants:
> SPEED_DELTA_PORTION = 20 # discretization of speed into trunc of 20
 SPEED_TRONCON = range(8) #How much speed portions do we keep

For Speed in 
* [0, 20km/h[ ==> Speed_INT = 0
* [20, 40km/h[ ==> Speed_INT = 1
* ...
* [140,inf[ ==> Speed_INT = 7

**Curvature Range**
We define the variable K_INT and the following constants:
> CURV_TRONCON = range(7) #How much portions do we keep

However, since the curvature varies in a wide range, we first take its log
For log(curvature) in 
* [-1, 1[ ==> K_INT = 0
* [1, 2[ ==> K_INT = 1
* ...
* [6, inf[ ==> K_INT = 6

### Aggregation of data to local ranges
We group all portions of the trip having eg. Speed_INT = 5.
We identify a set of features in this band.

> 		# AGGREGATE ON SPEED TRONCON 
		agg_data_speed = { 'a_t': ['std', 'max'],
					'a_n': ['mean','std','max']}
		
		# AGGREGATE ON CURV TRONCON
		agg_data_curv = { 'speed': ['mean','std','max'],
					'a_t': ['mean','std','min','max']}

* For each speed part, we get 5 values, std and max for tangential acceleration and meand, std, max for normal acceleration. ==> 8*5 = 40 features
* For each curvature troncon,  we get 7 values. ==> 7*7 = 49 features
==> Total = 89 features.


