# DBLP Use Case

We present some plots that emphasize the accuracy of the **EGG** output for the [DBLP use case](https://github.com/karimalami7/EGG/tree/master/use_cases/dblp). More plots are available in the [DBLP output repository](https://github.com/karimalami7/EGG/tree/master/demo/dblp_output).

The plot below shows the validity of authors. At the beginning, all authors are invalid. Once an author becomes valid, he cannot become invalid afterwards.
Consequently, the number of valid authors is always increasing throughout the snapshots.

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byproperty/validity_author.png)

The plot below shows the validity of the coauthorship relation between authors.
At the beginning, there is no collaboration as no author is valid. 
Throughout the snapshots, the number of valid coauthorships varies according to a given probability distribution.

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byproperty/validity_coauthor.png) 

The plot below shows the evolution of the number of publications for every edge of type *coauthor*.

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byproperty/num_publi.png)

The plots below show the validity of two randomly-chosen nodes of type *author*.

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byobject/1.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byobject/9.png)

The plots below show the evolving properties of two randomly-chosen edges of type *coauthor*, each of them having two evolving properties: validity and # of publications (num_publi).

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byobject/100.png)

![](https://github.com/karimalami7/EGG/blob/master/demo/dblp_output/byobject/136.png)
