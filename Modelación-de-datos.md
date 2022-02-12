Se inicia la revisión de los datos revisando el formato de las columnas y dando una breve descripción del contenido de las mismas.

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/Descrip.jpg)

Revisando el contenido de las columnas se identifican algunos valores que reducen la consistencia de los datos y se procede a realizar su modificación, los campos 'country', 'city' poseen registros con tipeado distinto al esperado por lo que se reemplazan estos casos por el valor estándar definido.

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/country_raw.jpg)

Para realizar este cambio crea una nueva columna en el modelo de datos mediante funciones CASE y TRIM

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/country_case.jpg)

Este procedimiento se realizo para la columna 'country' donde en su mayoria se relacionaban a errores de tipeado o por la naturaleza del cargo daban mas información de la requerida. Sin embargo hubo casos que tuvo que revisarse manualmente la información contenida para identificar y editar directamente el archivo, casos como ingresar información en el campo erroneo.

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/country_manual.jpg)

Para el campo de 'city' los distintos valores llegaban casi a la cifra de 5000, por lo que no se procedió a realizar el proceso dado que se encontraban de igual forma muchos campos vacios, en su mayoria relacionaban a la capital del pais y presentaban diversos casos de tipeado o referirse a la ciudad por siglas, lo que dificultaba demasiado el proceso, para realizar la homologación en este campo se podria buscar inicialmente caracteres especiales como "-,/,*" que ensucian los datos, luego buscar los valores unicos y encontrar raices comunes utilizadas para usar expresiones regulares y eliminar errores de tipeo, finalmente usar los case nuevamente para reemplazar siglas. Dado que no se cuenta con la habilidad ni tiempo para realizar estos pasos se decidio ocultar este campo, al igual que el campo de 'state' dado que solo tenia registros significativos para los registros asociados a "USA".

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/city_manual.jpg)
![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/state_manual.jpg)

Los valores monetarios se ingresaron en las diferentes monedas de los paises en los que los trabajadores ejercen, por lo que se realiza una conversión de estas monedas a la moneda colombiana para realizar comparaciónes entre los paises con un contexto mas cercano a los usuarios del reporte. Esta conversión se realiza con la función "CASE".

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/trm_case.jpg)

En la columna 'currency' se encuentra un valor "other" el cual indica que se debe buscar el tipo de moneda en la columna 'currency - other', esta columna permite el ingreso libre de información por lo que se presentan los mismos problemas de tipeado mencionados anteriormente, para corregirlos se revisan los campos proximos como pais, ciudad o las observaciones realizadas para corregir manualmente estos errores, y de esta manera la funcion "CASE" realizada anteriormente funcione en la totalidad de los registros. 

![](https://github.com/davidcastri/Storytelling/blob/gh-pages/Images/trm_manual.jpg)

Los campos de detalle del cargo y compensaciones son ocultados dado que son campos abiertos con valores vacios y en ocasiones grandes parrafos, de los cuales no se podria usar algun grafico para resumir y describir el conjunto o características de los registros.

