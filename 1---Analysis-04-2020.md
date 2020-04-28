# Case

In this analysis I'll lead you to my final result step by step. At this point you should at least have run the "Get dataset" & "Run analysis" parts of the README.

#### Disclaimer
The training on full dataset (for more stability) can be computationally expensive on the first run (the preprocessed dataset is stored). So I advise you launch the training at the same time you start reading this analysis.

Contents
--------

  * [Analysis PART I](#analysis-part-i)
    * [1st Exploration](#1st-exploration)
    * [2nd Exploration](#1nd-exploration)
    * [Modeling](#modeling)
      * [1st modeling : naive](#1st-modeling-naive)
    
  * [Analysis PART II](#analysis-part-ii)
    * [Exploration](#exploration)
    * [Modeling](#m)
      * [2nd modeling : version_2](#2nd-modeling-version_2)

  * [Analysis PART III](#analysis-part-iii)
    * [Exploration](#exploration)
    * [Modeling](#m)
      * [3rd modeling : version_3](#3rd-modeling-version_3)

  * [Improvements](#improvements)


# Analysis PART I

**Goal** : Build a model that predicts whether or not a driver will accept a given booking
request.


## 1st Exploration
Follow dataset exploration with the graphs on [streamlit](http://localhost:8501/).

Our target is in the bookingRequests set (ie. "driver_accepted"). In the drivers set we have information of availability. We have to merge that information into bookingRequests. In the rideRequests set we have ride distance and we can build a feature relating the distance between the driver and the client. All datasets have data in a 24 hours window of time.

## 2nd Exploration
Follow dataset exploration with the graphs on [streamlit](http://localhost:8501/).

[[https://github.com/Quentinvajou/heetch-test/blob/master/img/streamlit_2.png | width=500px | alt=streamlit_preview]]

Let's dig into the different dataset :

1. Table rideRequests

Let's first see the distribution of the requests in the day. It seems to be almost normally distributed around midnight.

Now let's see what we can notice from the geospatial data. First we build a map of the pickup points and another of the drop off points. We can't see much difference between pickup and drop off points. We slice it by hour of the day. Even with slice by hour it's difficult to notice any special flow.

2. Table bookingRequests

We notice that the number of booking requests sent for each ride request is not uniform. We won't use as a feature in our model. We want to predict whether or not a driver will accept a given booking, not whether a booking will be accepted or not. The number of booking requests as we can expect (dependant on rideRequests) is almost normally distributed around midnight.

We can't see much from this map of driver positions. Drivers positions seem normally distributed around Paris. The distribution map allow us to notice a general direction after 2am from inside Paris towards the suburbs. The distributions tails increase, the distribution "flattens".

[[https://github.com/Quentinvajou/heetch-test/blob/master/img/streamlit_3.png | width=500px | alt=streamlit_preview]]

Eventually our target : imbalanced as expected. We'll use oversampling in dataset preparation. Also we'll use a measure that balance the result with the distribution of the test set (balanced_accuracy_score).

3. Table drivers

From what we see events are sent on connection and disconnection of the driver and everytime a ride starts or ends. Data seems to have been cleaned already. The number of "connected" and "disconnected" states match. So do the number of "began_ride" and "ended_ride" states.

[[https://github.com/Quentinvajou/heetch-test/blob/master/img/streamlit_4.png | width=500px | alt=streamlit_preview]]


## Modeling

At this point you should have run "Run training" parts of the README.


### 1st modeling : naive
To reproduce the results showed in this section please execute "Run training" with the parameter : `-e TRAINING_TYPE=naive`

So far, we've gathered enough information to run a first modelisation and establish a baseline.

At this point I wasn't sure every booking request was sent to an available driver. So I developed a function to check if the driver is available when the booking request is emitted (check availablity of drivers). After applying I could confirm that this condition is preset before emitting booking request. We don't need to add "driver availablity" as a feature.


To give a first solution let's apply some naive reasoning from the exploration we've done so far (1st & 2nd exploration). Here we'll use 5 features :

1. distance of the driver from the client (straight distance)

2. ride distance (straight distance)

3. duration of workshift of the driver

4. number of rides during workshift of driver

5. mean ride duration

This first naive solution gives a logloss=0.3 and f1_score=0.65. This is mediocre. Adding oversampling we get logloss=0.33 and f1=0.72. We loose a bit in precision overall but gain greatly in recall which improves the model.

Going back to [streamlit](http://localhost:8501/) you can now select :

* a "preprocessed_dataset" suffixed with the fraction you chose at run time for the training

These will be the files stored as preprocessed datasets for data exploration or re-training.

* a "metrics" file

This file will append all metrics of every trained model. This way you can benchmark best preprocessing methods, sampling, outliers filters, different algorithms...

[[https://github.com/Quentinvajou/heetch-test/blob/master/img/streamlit_6.png | width=500px | alt=streamlit_preview]]


# Analysis PART II

This naive approach gives us mediocre results but it's now our baseline.

## Exploration
[streamlit](http://localhost:8501/) > data_preprocessed > naive

[[https://github.com/Quentinvajou/heetch-test/blob/master/img/streamlit_5.png | width=500px | alt=streamlit_preview]]

We now explore the preprocessed dataset we created and the features we trained on. 

Here we must remember that we work on datasets that may be fractions of the real dataset. The sampling seems functional with regards to our case since the distribution of the target doesn't change.

Then we plot the distributions for each features we implemented of the positive and negative values of our target (whether the driver accepted the request or not). 

1. **driver_client_distance** : represent the straight distance (km) between the driver and the client (origin of the ride). the skewness of the distribution is different on positive and negative values. it seems logical that a driver might be positively influenced by the "closeness" of the client. Altough the data seems to have noise (which is not surprising since we used straight distance calculation and not road-distance.)

2. **ride_distance** : the distance (km) of the ride from origin to destination. Longer rides seem to be more accepted. 

3. **workshift_duration** : time (minutes) spent on the shift when the booking request arrive. There is a spike at 0. I suspect the connection event of the driver.logs table are not the event of the connection but rather the driver was in the "connected" list and a log of state is sent as the first log when booking request is sent. This spike will not be treated in preprocessing as it might be due to technical or strategic choice and may be a proper reflect of the reality of the data in production. I'd need more insight on the inner machinery of a booking; how are created driver logs and booking requests.

4. **workshift_rides_count** : count the number of rides done so far. As one might expect bookingRequests are more likely to be accepted when the driver has fewer rides.

5. **workshift_mean_rides_duration** : mean ride length (minutes) cumulated ride after ride.



## Modeling

### 2nd modeling : version_2
To reproduce the results showed in this section please execute "Run training" with the parameter : `-e TRAINING_TYPE=version_2`

**ride_distance** and **driver_client_distance** show a good split between distribution of positive and negative target values. This means they represent information gain, signal, for the model. The same can be said for the **workshift_rides_count**. But this feature may be better exploited to extract more signal.

With that idea in mind we'll add to the previous features :

6. **workshift_rides_prefered** :  maxmimum number of ride in the workshit (from connection to disconnection). The idea is that the driver may have a preference as to how many rides he needs to make before he can sign off. In production this features could be updated with the mean number of rides of the last few workshifts.

7. **workshift_sum_rides_duration** : cumuled sum of the duration of the rides done so far (minutes).

8. **workshift_rides_ratio** : Ratio between **workshift_rides_count** and **workshift_rides_prefered**. The idea is to extract as much signal as possible around the number of rides executed.

This second solution gives us logloss=0.26 and f1=0.79. Still not a good result but it's an improvement.

I try to change the combination of features but there's signal loss. When I add raw features such as latitudes and longitudes I add noise. These solutions weaken the model.


# Analysis PART III

## Exploration
[streamlit](http://localhost:8501/) > data_preprocessed > version_2

We now discover the distribution of 3 new features. We notice a good split for 2 of them : **workshift_mean_rides_duration** and **workshift_rides_ratio**.


## Modeling

### 3rd modeling : version_3
To reproduce the results showed in this section please execute "Run training" with the parameter : `-e TRAINING_TYPE=version_3`

**workshift_rides_ratio** show a particularly good split. Let's expend on this idea of driver habit or preference.

9. **workshift_prefered_duration** : workshift duration (minutes) from connection to disconnection. The idea is to show the prefered workshift duration of the driver. In production we could build a mean duration of the last few workshifts for every driver. 

10. **ride_distance_cumul** : cumuled sum of the distance of the rides done so far (km).

11. **ride_distance_prefered** : cumuled ride distance (km) from connection to disconnection. The idea is to show the prefered ride distance per workshift of the driver. In production we could build a mean distance of the last few workshifts for every driver. 

12. **workshift_duration_ratio** : Ratio between **workshift_duration** and **workshift_prefered_duration**. 

13. **distance_ratio** : Ratio between **workshift_rides_count** and **workshift_rides_prefered**.


For these last 2 ratios the idea again is to extract as much signal as possible around these "habit" features (rides distance and workshift duration).

These features of rides distance, rides count and rides duration are based here on the idea of driver "habit". But with information about pay plan we could improve a lot the relevance of these ratios.


This third solution gives us logloss=0.12 and f1=0.91. This starts to look like good results.

# Improvements

During these cycles of exploration and modeling I noticed some strange behaviors in the training. Some sampled dataset converged to much better results while showing exact same distribution in the features and the target.

This behavior is due to the multiplicity of bookingRequests emitted for a driver at the same time. As the model is designed today only **driver_client_distance** and **ride_distance** bring Information Gain to predict on these bookingRequests.

I added **count_booking_requests_received** feature to help in that regard but it doesn't improve significantly the model. I believe the rest of the signal should be looked for in this direction.

This specificity of the model bring an unexpected result : 

Sampling helps our model to perform better because it reduces multiplicity of bookingRequests sent at the same time to a driver. ⚠️ The model has to be trained on full dataset (`-e DATASET_SAMPLING_FRACTION=1`) to have the real score of precision, recall and accuracy ⚠️

Ideas for improvement : 

1. add road distance instead of straight distance

2. add "busyness" of the platform ~ number of requests ride per driver connected in a shifting time window