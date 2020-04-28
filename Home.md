Welcome to the heetch-test wiki!

# Context
In the process of recruitment [Heetch](https://www.heetch.com/fr) asks applicants to provide a solution for business case. This repo gives an approach to both data analysis and modelisation of a solution. You can follow the instructions of installation in the README to run the solution. Analysis of the data can be found in the next section.

# How To
To be able to follow the analysis you must run the "Run Analysis" & "Run Training" parts of the README. In these parts we turn up streamlit, the analysis tool we'll use, and we build a model to give a solution to the case.

## Streamlit
Streamlit is a framework to build data apps in pure python. We'll use it to build a dynamic dashboard of the data. As we follow the analysis we'll add more information to the dashboard. You can navigate in the dashboard by selecting the dataset you wish to explore.

# Solution
I decided to present a solution that can be followed dynamically (with streamlit). The convention in datascience is often to present a train of thoughts, a "recipe" to achieve a certain result, using notebooks. Altough they are powerfull in such cases, they have major downsides when it comes to maintainability and code redundancy. In this repo the analysis is fully integrated with the modeling. That is to say when working on analysis, preprocessing, training and testing one has to ensure not to break previous analysis.

I decided to use streamlit which in turn has its own downsides but is convenient for rapid analysis and presentation of results. Other solutions were on the way (i.e. Metabase with Mysql database) but due to lack of time to implement them left for now. You can find Metabase and mysql images in the [docker-compose](https://github.com/Quentinvajou/heetch-test/blob/master/Dockerfiles/docker-compose.yml).

I use boosting trees algorithm for this project. It provides a good balance between fast convergence and explainability. This will allow us to track more precisely our features and signal extraction at every iteration of the training.