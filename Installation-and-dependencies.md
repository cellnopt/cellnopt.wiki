From source
==============

open a terminal, and clone the source:

```
git clone https://github.com/cellnopt/cellnopt.git
cd cellnopt
```

Cellnopt depends on quite a few python packages. Most of them should be installed automatically if you install 
cellnopt from pypi or manually from the source files using 

```
python setup.py install 
```

However, there are known issues. For the visualisation of the networks, we rely on graphviz, which therefore should be installed on your system. One known issue is that the graphviz version should NOT be 2.30, which has a bug that makes the dot rendering unstable.

## Fedora

Under Fedora, remove your existing graphviz packages, fetch the rpm from graphviz page either on the 
[graphivz download page](http://www.graphviz.org/Download..php)  (Note the 2 dots, which is not a typo; or directly from their [main page](http://www.graphviz.org/). Then, type:

```
sudo yum install  ann-devel.x86_64 ann-libs.x86_64     
sudo rpm -ivh graphviz-libs-2.38.0-1.fc19.x86_64.rpm 
sudo rpm -ivh graphviz-plugins-core-2.38.0-1.fc19.x86_64.rpm  graphviz-2.38.0-1.fc19.x86_64.rpm 
sudo rpm -ivh graphviz-devel-2.38.0-1.fc19.x86_64.rpm
```
For version 2.39, I needed those packages
```
graphviz-2.39.20141118.0545-1.fc19.x86_64.rpm              
graphviz-devel-2.39.20141118.0545-1.fc19.x86_64.rpm        
graphviz-gd-2.39.20141118.0545-1.fc19.x86_64.rpm           
graphviz-libs-2.39.20141118.0545-1.fc19.x86_64.rpm         
graphviz-nox-2.39.20141118.0545-1.fc19.x86_64.rpm          
graphviz-plugins-core-2.39.20141118.0545-1.fc19.x86_64.rpm 
graphviz-plugins-gd-2.39.20141118.0545-1.fc19.x86_64.rpm   
graphviz-plugins-x-2.39.20141118.0545-1.fc19.x86_64.rpm    
```
Don't forget the **gd** files to have PNG format. 

Note that you may also need to type (graphviz bug) if not format are recognised:
```bash
sudo dot -c
```
finally, you can also install from source the latest version. 

```bash
./configure
make
make install
```
Here the package may be installed in a local directory, in which case you may need to type
```bash
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/usr/local/lib/pkgconfig/
```
before installing pygraphviz from pypi