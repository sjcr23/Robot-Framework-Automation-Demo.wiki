## Reporte de errores

A continuación se detalla una guía para el reporte errores. Se recomienda leer primero la especificación de [Etiquetas](https://github.com/sjcr23/ic-6831-proyectoII-demo/labels) del repositorio. Revisar también el Apéndice de Definiciones al final de este página.

### Especificación

Categoría | Detalle.
-- | --
Ambiente | El entorno donde se se realizó la falla. _(Sistema operativo, servidor, navegador, etc..)_
Descripción | Acá se detalla cuál fue la falla acontecida.
Resultado esperado | ¿Qué tenía que haber sucedido?
Resultado actual | ¿Qué sucedió?
Prioridad | Crítica, Mayor, Estándar o Menor.
Severidad | Puede ser un _"Arreglar ahora"_ o bien una especificación de qué funcionalidad se ve afectada por la falla.
Mensaje de Error | Aquí puede incluirse el mensaje de error de la terminal. (Opcional)

### Pasos para reproducir el problema

Número | Detalle.
-- | --
1 | Descripción del paso #1
2 | Descripción del paso #2
3 | Descripción del paso #3

## Apéndice de definiciones

Esta sección detalla el significado de ciertos términos utilizados a la hora de reportar errores.

### Especificación de rubros de Prioridad

Prioridad | Detalle.
-- | --
Crítica | Impide seguir probando el producto. No hay una “alternativa” o “workaround” relacionada.
Mayor | Cierta funcionalidad no trabaja como se espera o como fue diseñada o puede causar que otra funcionalidad falle en cumplir los requerimientos. Existe una alternativa.
Estándar | Cierta funcionalidad no está conforme a los estándares o convenciones. Existe una o varias alternativas fáciles con el fin de que se alcancen los objetivos de la funcionalidad.
Menor | Defectos cosméticos o similares que no afectan la funcionalidad del sistema.