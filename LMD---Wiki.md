# Algunas notas de instalación

En Linux/Mac OS, simplemente instalar los paquetes necesarios con pip

En windows se puede utilizar anaconda, y una vez abierto la línea de comandos de anaconda se pueden instalar los paquetes necesarios de la siguiente forma

- **graphviz** `conda install graphviz` y luego `pip install graphviz`. Necesitaremos descargar e instalar graphviz, esto se puede hacer desde su [página oficial](http://www.graphviz.org/Download_windows.php) (por ahora), y luego hay que agregar el path para que anaconda lo encuentre

- **pyeda** instalamos  [Visual Studio 2012 Redistributable](http://www.microsoft.com/en-us/download/details.aspx?id=30679) y luego el wheel [Christophe Gohlke’s](http://www.lfd.uci.edu/~gohlke/pythonlibs/) de pyeda