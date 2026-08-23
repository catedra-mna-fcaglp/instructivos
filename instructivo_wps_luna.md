# Instructivo para correr WPS en LUNA

**Modelado Numérico de la Atmósfera — FCAG UNLP**

## Estructura del Modelo WRF

WRF consta de dos partes principales:

1. **WPS (Preprocesador):** Define el dominio, las condiciones iniciales y de frontera. Consta de `geogrid`, `ungrib` y `metgrid`.
2. **WRF (Modelo):** Procesa e integra la simulación a través de `real.exe` y `wrf.exe`.

> ⚠️ **Ubicación de archivos compilados en el servidor:**
> `/home/gberri/Build_WRF` (contiene las carpetas `WRFV3` y `WPS`).

## Paso 1 y 2: Preparación de Directorios y GFS

En el directorio de usuario, crear la carpeta de trabajo y la subcarpeta para datos meteorológicos:

```bash
mkdir corrida1
cd corrida1
mkdir gfs
```

> ⚠️ **Mucho Muy Importante:**
> En la carpeta `gfs` únicamente debe haber archivos de GFS. Si usaron un script para descargar los datos y quedó en esa carpeta, muévanlo luego de finalizar la descarga.

## Paso 3: Correr GEOGRID

Prepara la malla del modelo con información geográfica y de relieve.

```bash
mkdir geogrid
cd geogrid

# Enlaces simbólicos y copia de configuración
ln -s /home/gberri/Build_WRF/WPS/geogrid/geogrid.exe
ln -s /home/gberri/Build_WRF/WPS/geogrid/GEOGRID.TBL.ARW/GEOGRID.TBL
cp /datos/materia/scripts/namelist.wps ./
```

> ⚠️ **Importante:** Modificar `namelist.wps` según la simulación proyectada. Asegurarse de definir los datos geográficos apuntando a:
> `geog_data_path = '/datos/materia/datos_geograficos/WPS_GEOG/'`

Ejecutar el programa:

```bash
./geogrid.exe
```

*Resultado esperado: Se debe generar el archivo `geo_em.d01.nc`.*

## Paso 4: Correr UNGRIB

Extrae los datos meteorológicos GRIB y los convierte a formato intermedio.

```bash
cd ..
mkdir ungrib
cd ungrib

# Enlaces simbólicos de ejecutables y scripts
ln -s /home/gberri/Build_WRF/WPS/ungrib/ungrib.exe ./
ln -s /home/gberri/Build_WRF/WPS/link_grib.csh ./

# Linkear archivos GFS
./link_grib.csh ../gfs/*
ls -1

# Linkear Vtable para GFS
ln -s /home/gberri/Build_WRF/WPS/ungrib/Variable_Tables/Vtable.GFS ./Vtable

# Cargar librerías grib2 al sistema
export LD_LIBRARY_PATH=/home/gberri/Build_WRF/LIBRARIES/grib2/lib:$LD_LIBRARY_PATH

# Copiar configuración e ingresar ejecución
cp ../geogrid/namelist.wps ./
./ungrib.exe
```

*Resultado esperado: Se deben generar archivos con el prefijo `FILE:YYYY-MM-DD_hh`.*

## Paso 5: Correr METGRID

Interpola los datos meteorológicos sobre la malla del modelo generada por geogrid.

```bash
cd ..
mkdir metgrid
cd metgrid

# Enlaces simbólicos necesarios
ln -s /home/gberri/Build_WRF/WPS/metgrid/metgrid.exe ./
ln -s /home/gberri/Build_WRF/WPS/metgrid/METGRID.TBL.ARW/METGRID.TBL

# Linkear salidas de ungrib y geogrid
ln -s ../ungrib/FILE* ./
ln -s ../geogrid/geo_em.d* ./

# Copiar namelist y ejecutar
cp ../geogrid/namelist.wps ./
./metgrid.exe
```

*Resultado esperado: Se deben generar los archivos `met_em.d01...nc` de preprocesamiento listos para `real.exe`.*

---

*Servidor Luna — Facultad de Ciencias Astronómicas y Geofísicas (UNLP)*
