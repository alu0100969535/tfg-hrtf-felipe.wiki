Para instalar esta librería hay que hacer tres cosas en VS2019:

* Indicar al compilador los encabezados (headers):
  Propiedades del proyecto, C/C++, Directorios de inclusión adicionales, añadimos la carpeta donde están los encabezados (headers).

* Indicar al enlazador (linker) la librería.
  Propiedades del proyecto, Enlazador, Entrada, añadimos 'xaudio2.lib', 'xapobase.lib' y '3d-audio.lib' a dependencias adicionales.

* Copiar carpeta 'filters' en la localización del ejecutable:
  Estos son los filtros que se cargarán al principio del programa. Si falla alguno y no carga, el programa se cerrará.