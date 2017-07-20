# DBLP Use Case

We present some plots that emphasize the accuracy of the **EGG** output for the DBLP use case. More plots are available in the [DBLP output repository](https://github.com/karimalami7/EGG/tree/master/demo/dblp_output).

The plot below shows the validity of authors. At the beginning, all authors are not valid. Once an author becomes valid, he cannot become invalid afterwards.
Consequently, the number of valid authors is always increasing throughout the snapshots.

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byproperty/validity_author.png)

The plot below shows validity of collaboration between authors, at the beginning, there is no collaboration as no author is valid. And then vary depending on the distribution.

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byproperty/validity_coauthor.png) 

The plot below shows the evolution of number of publications for every edge of type *coauthor*.

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byproperty/num_publi.png)

The 2 plots below show the validity of nodes of type *author*.

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byobject/1.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byobject/11.png)

The 2 plots below show the evolving properties of edges of type *coauthor*. Those edges has 2 evolving properties: validity and # of publications(num_publi)

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byobject/100.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byobject/136.png)
