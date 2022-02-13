Se inicia la revisión de los datos revisando el formato de las columnas y dando una breve descripción del contenido de las mismas.

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/Descrip.jpg)

Revisando el contenido de las columnas se identifican algunos valores que reducen la consistencia de los datos y se procede a realizar su modificación, los campos 'country', 'city' poseen registros con tipeado distinto al esperado por lo que se reemplazan estos casos por el valor estándar definido.

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/country_raw.jpg)

Para realizar este cambio crea una nueva columna en el modelo de datos mediante funciones CASE y TRIM

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/country_case.jpg)

Este procedimiento se realizo para la columna 'country' donde en su mayoría se relacionaban a errores de tipeado o por la naturaleza del cargo daban mas información de la requerida. Sin embargo hubo casos que tuvo que revisarse manualmente la información contenida para identificar y editar directamente el archivo, casos como ingresar información en el campo erróneo.

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/country_manual.jpg)

Para el campo de 'city' los distintos valores llegaban casi a la cifra de 5000, por lo que no se procedió a realizar el proceso dado que se encontraban de igual forma muchos campos vacíos, en su mayoría relacionaban a la capital del país y presentaban diversos casos de tipeado o referirse a la ciudad por siglas, lo que dificultaba demasiado el proceso, para realizar la homologación en este campo se podría buscar inicialmente caracteres especiales como "-,/,*" que ensucian los datos, luego buscar los valores únicos y encontrar raíces comunes utilizadas para usar expresiones regulares y eliminar errores de tipeo, finalmente usar los case nuevamente para reemplazar siglas. Dado que no se cuenta con la habilidad ni tiempo para realizar estos pasos se decidió ocultar este campo, al igual que el campo de 'state' dado que solo tenia registros significativos para los registros asociados a "USA".

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/city_manual.jpg)
![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/state_manual.jpg)

Los valores monetarios se ingresaron en las diferentes monedas de los países en los que los trabajadores ejercen, por lo que se realiza una conversión de estas monedas a la moneda colombiana para realizar comparaciones entre los países con un contexto mas cercano a los usuarios del reporte. Esta conversión se realiza con la función "CASE".

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/trm_case.jpg)

En la columna 'currency' se encuentra un valor "other" el cual indica que se debe buscar el tipo de moneda en la columna 'currency - other', esta columna permite el ingreso libre de información por lo que se presentan los mismos problemas de tipeado mencionados anteriormente, para corregirlos se revisan los campos próximos como país, ciudad o las observaciones realizadas para corregir manualmente estos errores, y de esta manera la función "CASE" realizada anteriormente funcione en la totalidad de los registros. 

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/trm_manual.jpg)

Los campos de detalle del cargo y compensaciones son ocultados dado que son campos abiertos con valores vacíos y en ocasiones grandes párrafos, de los cuales no se podría usar algún grafico para resumir y describir el conjunto o características de los registros.

El campo de genero tiene varios registros vacíos, dado que se cuenta con una categoría "Other or prefer not to answer", se reemplazan estos valores vacíos por dicha categoría.

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/genre_manual.jpg)

Para el campo de raza se realiza el mismo procedimiento anterior y se da prioridad al primer grupo étnico relacionado, dado que se presentan diversas combinaciones se utiliza el primero como mas representativo en la identidad del encuestado.

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/race_manual.jpg)

Ambos campos son filtrados en la visualización en las categorías de "prefer not to answer", dado que pueden incluir características presentadas en otras categorías ya presentadas en la visualización y su interpretación podría verse afectada.
