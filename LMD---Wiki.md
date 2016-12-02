# Algunas notas de instalación

Para usar `pyeda` se necesita `python3`, esto hay que tenerlo encuenta en los pasos que se describen a continuación. 
(Podemos crear un entorno virtual con `virtualenv -p python3 mientorno3`.)

## Linux (o mac os o windows 10 con el bash de canonical)

Por ejemplo, en ubuntu o en windows 10 WSL podemos proceder como sigue

- **sympy** `pip install sympy`, lo mismos con **pyeda**, **pydot** y **networkx**
- **graphviz** Instalamos graphviz en el sistema `sudo apt-get install graphviz` y luego `pip install graphviz`
- **planarity** requiere `cython`, así que hacemos `pip install cython` y luego `pip install planarity`

## Windows 
En windows se puede utilizar anaconda, que ya viene con `sympy` y `networkx`. Una vez abierta la línea de comandos de anaconda se pueden instalar los paquetes necesarios de la siguiente forma.

- **graphviz** `conda install graphviz` y luego `pip install graphviz`. Además, necesitaremos descargar e instalar graphviz, esto se puede hacer desde su [página oficial](http://www.graphviz.org/Download_windows.php) (por ahora), y luego hay que agregar el path para que anaconda lo encuentre

- **pyeda** instalamos  [Visual Studio 2012 Redistributable](http://www.microsoft.com/en-us/download/details.aspx?id=30679) y luego el wheel [Christophe Gohlke’s](http://www.lfd.uci.edu/~gohlke/pythonlibs/) de pyeda que corresponda con la versión de `python` instalada

- **pydot** hacemos `pip install pydot` (podemos también instalar pydotplus)

- **planarity** (extra) para instalar este paquete necesitamos las [Microsoft Visual C++ Build Tools](http://landinghub.visualstudio.com/visual-cpp-build-tools), y después podemos hacer `pip install planarity`