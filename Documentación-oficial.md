# namespace a3d:
* `void setPosition(IXAPOParameters* effect, spherical_coordinates position)`

  Función que establece una nueva posición relativa de la fuente de sonido. La posición tiene que estar en coordenadas esféricas, los ángulos en grados.

* `IXAPOParameters* getXAPO(filter_data* filters, size_t filters_size)`

  Función que crea una nueva instancia de xAPO, que usará los filtros HRTF y la posición establecida. Se le pasa por parámetros el puntero a filter_data que previamente hemos pasado a a3d::utils::loadFilters() y el tamaño de este array.

* `XAUDIO2_EFFECT_DESCRIPTOR getEffectDescriptor(IXAPOParameters* pEffect)`

  Función que devuelve una estructura XAUDIO2_EFFECT_DESCRIPTOR para usarla luego en una cadena de efectos de xAudio2. Es necesario pasar por parámetros el objeto retornado por a3d::getXAPO.

# namespace a3d::utils
* `HRESULT FindChunk(HANDLE hFile, DWORD fourcc, DWORD& dwChunkSize, DWORD& dwChunkDataPosition)`

  Función auxiliar que encuentra un trozo (chunk) de datos específico de un fichero .wav. Devuelve los datos en dwChunkSize y dwChunkDataPosition.

* `HRESULT ReadChunkData(HANDLE hFile, void* buffer, DWORD buffersize, DWORD bufferoffset)`

  Función auxiliar para leer los datos que se encontraron en un fichero `.wav`. Nos devuelve el buffer de datos en buffer.

* `HRESULT openWav(const LPCSTR name, WAVEFORMATEXTENSIBLE& wfx, XAUDIO2_BUFFER& buffer)`
  
  Función auxiliar que nos carga un fichero .wav. En wfx tenemos el formato (útil para las source Voices de xAudio2) y en buffer tenemos las muestras de sonido.

* `HRESULT loadFilters(filter_data* filters, size_t* size)`

  Función que carga los filtros HRTF recogidos por el MIT Media Lab en 1994. Es necesario declarar un puntero a la estructura filter_data de tamaño `355 * sizeof(filter_data)` y un puntero a size_t. Se devolverán los datos por estos parámetros.
Es importante que la carpeta de los filtros esté al mismo nivel del ejecutable.

# Conversión de coordenadas

* `spherical_coordinates cartesian3d2spherical(cartesian_coordinates3d input)`

  Convierte de coordenadas cartesianas en espacio 3D a coordenadas esféricas. Los ángulos estarán en radianes.

* `cartesian_coordinates3d spherical2cartesian(spherical_coordinates input)`

  Convierte de coordenadas esféricas a coordenadas cartesianas 3D. Se incluye por completitud, ya que las coodenadas cartesianas no las usamos en esta libreria.

* `double degree2rad(double input)`

  Convierte de grados a radianes

* `double rad2degree(double input)`

  Convierte de radianes a grados

## Estructuras:

### coordinates.h

* `cartesian_coordinates3d`

```
struct cartesian_coordinates3d {
    double x;
    double y;
    double z;
};
```

* `spherical_coordinates`
```
struct spherical_coordinates {
    double radius;
    double azimuth;
    double elevation;
};
```

# Estructuras internas

Estos tipos de datos no hace falta usarlos para nada, a no ser que se vaya a modificar la librería.

* typedef

```
typedef std::complex<double> Complex;
typedef std::valarray<Complex> CArray;
``` 

* `data_buffer`

Estructura que se usa para manejar los buffers de audio y los estados intermedios.

```
struct data_buffer {
    CArray* pdata;
    unsigned size;
};
```

* `stereo_data_buffer`

Doble data_buffer para señales en estéreo.

```
struct stereo_data_buffer {
    data_buffer left;
    data_buffer right;
};
```

* `raw_data`

Usado para cargar los filtros y los ficheros de audio

```
struct raw_data {
    WAVEFORMATEXTENSIBLE* wfx;
    XAUDIO2_BUFFER* buffer;
};
```

* `fir` 

Usado para guardar la DFT del filtro. Se usará en el procesamiento.

```
struct fir {
    CArray* left;
    CArray* right;
};
```

* `filter_data` 

Usado para guardar todos los datos relacionados con una única medición de los filtros.

```
struct filter_data {
    raw_data data;
    fir fir;
    int elevation;
    unsigned angle;
};
```

* `void transformData(CArray& arr, const float* p, const uint32_t size, const uint32_t nfft = 512)`

Función que se encarga de transformar el buffer de audio a CArray.

* `void transformData(CArray& arr, const int16_t* p, const uint32_t size, const uint32_t nfft = 512)`

Sobrecarga de la función anterior que convierte de entero 16 bits a punto flotante 32 bits.