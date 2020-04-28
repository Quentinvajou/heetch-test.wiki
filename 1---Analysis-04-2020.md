# Case

In this analysis I'll lead you to my final result step by step. At this point should should have at least have run the "Get dataset" & "Run analysis" parts of the README.

#### Disclaimer
The training on full dataset (for more stability) can be computationally expensive on the first run (the preprocessed dataset is stored). So I advise you launch the training at the same time you start reading this analysis.

## Analysis

**Goal** : Build a model that predicts whether or not a driver will accept a given booking
request.


### 1st exploration
Follow dataset exploration with the graphs on [streamlit](http://localhost:8501/).

Our target is in the bookingRequests set (ie. "driver_accepted"). In the drivers set we have information of availability. We have to merge that information into bookingRequests. In the rideRequests set we have ride distance and we can build a feature relating the distance between the driver and the client. All datasets have data in a 24 hours window of time.

### 2nd exploration
Follow dataset exploration with the graphs on [streamlit](http://localhost:8501/).

Let's dig into the different dataset :

1. Table rideRequests

Let's first see the distribution of the requests in the day. It seems to be almost normally distributed around midnight.

Now let's see what we can notice from the geospatial data. First we build a map of the pickup points and another of the drop off points. We can't see much difference between pickup and drop off points. We slice it by hour of the day. Even with slice by hour it's difficult to notice any special flow.

2. Table bookingRequests

We notice that the number of booking requests sent for each ride request is not uniform. We won't use as a feature in our model. We want to predict whether or not a driver will accept a given booking, not whether a booking will be accepted or not. The number of booking requests as we can expect (dependant on rideRequests) is almost normally distributed around midnight.

We can't see much from this map of driver positions. Drivers position seems normally distributed around Paris.

Eventually our target. Imbalanced as expected. We'll use oversampling in dataset preparation. Also we'll use a measure that balance the result with the distribution of the test set.

3. Table drivers

From what we see event are sent on connection and disconnection of the driver and everytime a ride starts or ends. Data seems to have been cleaned already. The number of "connected" and "disconnected" states match. So do the number of "began_ride" and "ended_ride" states.


## Modeling

At this point you should have run "Run training" parts of the README.


### 1st modeling : naive
To reproduce this results show in this section please execute "Run training" with the parameter : `-e TRAINING_TYPE=naive`

So far, we've gathered enough information to run a first modelisation and establish a baseline.

At this point I wasn't sure every booking request was sent to an available driver. So I developed a function to check if the driver is available when the booking request is emitted (check availablity of drivers). After applying I could confirm that this condition is preset before emitting booking request. We don't need to add "driver availablity" as a feature.


To give a first solution let's apply some naive reasoning from the exploration we've done so far (1st & 2nd exploration). Here we'll use 5 features :

* distance of the driver from the client (straight distance)
* ride distance (straight distance)
* duration of workshift of the driver
* number of rides during workshift of driver
* mean ride duration

This first naive solution gives a logloss=0.3 and f1_score=0.65. This is mediocre. Adding oversampling we get logloss=0.36 and f1=0.72. We loose a bit in precision overall but gain greatly in recall which improves the model.

Going back to [streamlit](http://localhost:8501/) you can now select :

* a "preprocessed_dataset" suffixed with the fraction you chose at run time for the training
* a 

