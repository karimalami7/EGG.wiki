# Trip Use Case

We present some plots that emphasize the accuracy of the **EGG** output for the [Trip use case](https://github.com/karimalami7/EGG/tree/master/use_cases/trip). More plots are available in the [Trip output repository](https://github.com/karimalami7/EGG/tree/master/demo/trip_output).

We first present examples of plots showing the evolution of the properties throughout the snapshots:

* properties *weather* and *qAir* of nodes of type *city*

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byproperty/weather.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byproperty/qAir.png)

* properties *validity* and *trainPrice* of nodes of type *train*

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byproperty/validity_train.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byproperty/trainPrice.png).

* properties *availableRooms*, *star*, and *hotelPrice* of nodes of type *hotel*

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byproperty/availableRooms.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byproperty/star.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byproperty/hotelPrice.png)

Next, we present examples of plots showing the evolution of the properties for some randomly-chosen nodes and edges:

* two nodes of type *hotel* (notice the anti-correlation between *hotelPrice* and *availableRooms*)

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byobject/10.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byobject/16.png)

* two nodes of type *city* (notice that, as specified in the configuration file, a city with weather sunny at a snapshot i cannot be rainy at snapshot i+1)

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byobject/0.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byobject/2.png)

* two nodes of type *train*

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byobject/52.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/trip_output/byobject/54.png)

