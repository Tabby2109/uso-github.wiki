# Información con respecto al manejo de archivos 

## Se recomienda descargar GITHUB DESKTOP para el desarrollo del proyecto, ya que es más sencillo el manejo del proyecto mediante esta aplicación.

### [Link de descarga GITHUB DESKTOP]( https://desktop.github.com/)

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen27.png)

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen28.jpg)
	
### Al seleccionarlo se abrirá la aplicación y aparecerá la opción de clonación del repositorio

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen29.png)

### Así aparecerá una vez clonado

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen30.png)

### La forma más sencilla de trabajar será abriendo Visual Studio Code

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen31.jpg)

### Se abrirá la aplicación mostrando a la izquierda todos los archivos relacionados y subidos al proyecto, ahí se podrán seleccionar para editar, así como crear carpetas y archivos nuevos.

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen32.png)

### La *U* significa que es un archivo nuevo, *M* es cuando un archivo fue modificado.

## Opciones de guardado de información en Github,  - PUSH

### Visual Studio Code

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen33.png)

### GITHUB DESKTOP

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen34.png)

## Al realizarlo en cualquier lado se deben sincronizar los cambios 

### Visual Studio Code

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen35.png)

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen36.png)

### GITHUB DESKTOP

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen37.png)

## Trabajo y creaciones de BRANCH 

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen38.png)

### Para el trabajo se deberá crear una Branch por cada HU

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen39.png)

### Se debe publicar la Branch para que se relacione correctamente al proyecto 

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen40.png)

### Se creará una copia de la rama principal de desarrollo en este caso main, se verá así 

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen41.jpg)

### Se agregan archivos a esta Branch y estos no interfieren con otras ramas

## Archivos en Branch HU-1-development

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen42.png)

## Archivos en Branch main

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen43.png)

### También se puede hacer una copia de una Branch en otra nueva

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen44.png)

### Quedando de la siguiente forma

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen45.jpg)

### Se pueden realizar merge entre branchs para cuando el proyecto vaya más avanzado y así unir todo el desarrollo del proyecto. Cuando esto sucede, si existen conflictos en los cambios, es decir en ambos se modificaron las mismas líneas de código, se abrirá un cuadro que indique los conflictos para así poder decidir con qué cambios se quedan.

### Ejemplo, hacer merge entre Branch HU-1-development y HU-2-development

### Código inicial en HU-2-development

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen46.png)

### Modificación en HU-2-development

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen47.png)

### Código inicial en HU-1-development

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen48.png)

### Modificación en HU-1-development

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen49.png)

## Cómo hacer merge

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen50.jpg)

### Cómo hubieron cambios en la misma línea del archivo aparece lo siguiente

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen51.png)

### Y se indica en qué archivo hay conflicto

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen52.png)

### Así se ve en Visual Studio Code, el conflicto y ahí uno decide si se queda con los cambios actuales (HU-2-development), con los cambios entrantes (HU-1-development) o con ambos

### Así queda con aceptar ambos cambios

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen53.png)

### Y los conflictos quedan resueltos

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen54.png)

### Luego se continua el merge y se hace el push al origin.

### Al abrir nuevamente el proyecto si otra persona a trabajado en él deben seleccionar la opción Fetch origin

![](https://github.com/Tabby2109/uso-github/blob/main/GITHUB/Imagen55.png)