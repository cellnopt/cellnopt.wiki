Cellnopt depends on quite a few python packages. Most of them should be installed automatically if you install 
cellnopt from pypi or manually from the source files using 

```
python setup.py install 
```

However, there are knonw issues. For the visualisation of the networks, we rely on graphviz, whihc therefore should be installed on your system. One known issue is that the graphviz version should NOT be 2.30, which has a bug that makes the dot rendering unstable.
[ggg](gggggg)

[graphivz download page](http://www.graphviz.org/Download..php)  (Note the 2 dots, which is not a typo; otherwise go directly to the [main page](http://www.graphviz.org/)

Under Fedora, remove your existing graphviz packages, fetch the rpm and type:

```
sudo yum install  ann-devel.x86_64 ann-libs.x86_64     
sudo rpm -ivh graphviz-libs-2.38.0-1.fc19.x86_64.rpm 
sudo rpm -ivh graphviz-plugins-core-2.38.0-1.fc19.x86_64.rpm  graphviz-2.38.0-1.fc19.x86_64.rpm 
```