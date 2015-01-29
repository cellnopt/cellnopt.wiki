Some ideas and resources for new features

- http://nbviewer.ipython.org/gist/rpmuller/5666810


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


