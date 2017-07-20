# Univ Use Case

We present some plots that emphasize the accuracy of the **EGG** output for the [Univ use case](https://github.com/karimalami7/EGG/tree/master/use_cases/univ). More plots are available in the [Univ output repository](https://github.com/karimalami7/EGG/tree/master/demo/univ_output).

The plots below show the evolution of the validity of nodes of type *student*, *professor*, and *course*.

Once it becomes valid, a node of type *student* remains valid for six snapshots only (intuitively, a student is allowed to be in a university only for three years i.e., six semesters).

![](https://github.com/karimalami7/EGG/blob/master/demo/univ_output/byproperty/validity_Student.png)

Once it becomes valid, a node of type *professor* remains valid until the last snapshot.

![](https://github.com/karimalami7/EGG/blob/master/demo/univ_output/byproperty/validity_Professor.png)

Nodes of type *course* are always valid.

![](https://github.com/karimalami7/EGG/blob/master/demo/univ_output/byproperty/validity_Course.png)

The plots below show the evolution of the validity of two randomly-chosen nodes of type *student*.

![](https://github.com/karimalami7/EGG/blob/master/demo/univ_output/byobject/20.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/univ_output/byobject/23.png)

The plots below show the evolution of the validity of two randomly-chosen nodes of type *professor*.

![](https://github.com/karimalami7/EGG/blob/master/demo/univ_output/byobject/11.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/univ_output/byobject/12.png)