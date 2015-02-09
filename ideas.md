# Some ideas and resources for new features

## 
- http://nbviewer.ipython.org/gist/rpmuller/5666810

## replace node by an image. Used in CORDA pacakge

- multi cnograph. replace nodes by images using
```
ax.add_artist(Rectangle((0.1,0),0.1,1, color='yellow'))
 c.node['tgfa']['image'] = 'box.svg'
```


```
import pandas as pd
import string
import numpy as np
from cno import CNOGraph
c = CNOGraph()

for x in string.ascii_uppercase:
    df = pd.DataFrame(np.random.uniform(2,5,10).reshape(2,5))
    c.add_node(x)
    c.node[x]['mse'] = df

#create some edges
 for n1 in c.nodes():
    for n2 in c.nodes():
        if n1!=n2:
            if random.random()>0.8:
                c.add_edge(n1,n2,link="+")

figure(figsize(2,1))
for x in c.nodes():
    df = c.node[x]['mse']
    mpl.imshow(df, colorbar=False, xticks_on=False, yticks_on=False,rotation_x=0)
    savefig("%s_test.png" % x)
    c.node[x]['image'] = "%s_test.png" % x
close('all')
figure(figsize(8,6))
c.plot()
```


## graph comparison

One common thread that runs though many of the examples in the previous section is the need to be able
 to compare two graphs and somehow assess their similarity. Certainly, what one means by 'similarity' 
is
particular  to the application; there are many kinds of similarities
one may be interested in between two graphs. A first list of such similarity questions might include:

    * Are these graphs identical copies of each other?
    * How many changes must I make to one graph to change it into the other?
    * Do each of these graphs contain an identical     subgraph? How large is this subgraph
      Can we contain both of these graph in a single larger graph? How small can this graph be?
    * If we allow the graph to change over time, can we assess whether two graphs were generated from 
the same set of evolutionary rules from a common ancestor graph?
    * How much does the neighborhood of  a given node in one graph
     look like the neighborhood of     a given
     node in another     graph? Can we compare the neighborhoods
     of edges?
     
Each of these questions corresponds to a distinct similarity
     notion. Indeed, having many different notions
     of similarity
     available allows a researcher to select the most appropriate
     measure for his or her application.
     There exists an array of answers
     for each of these questions, many of which will be discussed
     in Chapter 



