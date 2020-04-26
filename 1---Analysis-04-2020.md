# How To
To be able to follow the analysis you must have gone run the "Run Analysis" & "Run Training" parts of the README. In these parts we turn up streamlit, the analysis tool we'll use, and we build a model to give a solution to the case.

## Streamlit
Streamlit is a framework to build data apps in pure python. We'll use it to build a dynamic dashboard of the data. As we follow the analysis we'll add more information to the dashboard. You can navigate in the dashboard by selecting the dataset you wish to explore.

# Case

## Analysis

**Goal** : Build a model that predicts whether or not a driver will accept a given booking
request.


### 1st exploration
Our target is in the bookingRequests set (ie. "driver_accepted"). In the drivers set we have information of availability. We have to merge that information into bookingRequests. In the rideRequests set we have ride distance and we can build a feature relating the distance between the driver and the client. All datasets have data in a 24 hours window of time.

### 2nd exploration
Let's dig into the different dataset :

1. Table rideRequests

Let's first see the distribution of the requests in the day. It seems to be almost normally distributed around midnight.

Now let's see what we can notice from the geospatial data. First we build a map of the pickup points and another of the drop off points. We can't see much difference between pickup and drop off points. We slice it by hour of the day. Even with slice by hour it's difficult to notice any special flow.

TODO : 

  - histogram by city needed?
  - only one map with red dot pickup / blue dot drop off

2. Table bookingRequests

We notice that the number of booking requests sent for each ride request is not uniform. We won't use as a feature in our model. We want to predict whether or not a driver will accept a given booking, not whether a booking will be accepted or not. The number of booking requests as we can expect (dependant on rideRequests) is almost normally distributed around midnight.

We can't see much from this map of driver positions. Drivers position seems normally distributed around Paris.

Eventually our target. Inbalanced as expected. We'll use oversampling in dataset preparation. Also we'll use a measure that balance the result with the distribution of the test set.

TODO :

  - map of drivers position with colors for states



3. Table drivers

From what we see event are sent on connection and disconnection of the driver and everytime a ride starts or ends. Data seems to have been cleaned already. The number of "connected" and "disconnected" states match. So do the number of "began_ride" and "ended_ride" states.


## Modeling

I developed a function to check if the driver is available when the booking request is emitted (check availablity of drivers). After applying I could confirm that this condition is preset before emitting booking request. We don't need to add "driver availablity" as a feature.

### 1st modeling

To give a first solution let's apply some naive reasoning from the exploration we've done so far (1st & 2nd exploration). Here we'll use 5 feature :

* distance of the driver from the client (straight distance)
* ride distance (straight distance)
* duration of workshift of the driver
* number of rides during workshift of driver
* mean ride duration 

This first naive solution gives a logloss~0.3 and f1_score~0.65. This is mediocre. If we add oversampling get logloss=0.36 and f1=0.72. We loose a bit in precision overall but gain greatly in recall which improves the model. 


