# Informe de plan de mantenimiento
## Estado inicial y estudio de posibles cambios

Los informes producidos PMD y Findbugs indican los fallos siguientes:

_Informe PMD:_

![m1](https://user-images.githubusercontent.com/92174955/209008741-0e4e4c06-41ec-4cce-aaa0-67b5ed1ed7f7.jpeg)
![m2](https://user-images.githubusercontent.com/92174955/209008755-07c4c6bc-328f-4aa8-ad82-f37d0fb4d29a.jpeg)
![m3](https://user-images.githubusercontent.com/92174955/209008770-674380b5-7242-44ef-9cef-7a6d765a9f4e.jpeg)

* Clase Main

* Clase Triangulo

* Clase control_Triangulo

_Informe Findbugs:_

![mf1](https://user-images.githubusercontent.com/92174955/209009135-10838346-8e4f-4571-930c-3b872fc6a48b.jpeg)

---
# Informe de diagnóstico
## Estudio de posibles cambios
Los posibles cambios al sistema para solucionar los problemas detectados  serían los siguientes:

* Bug en Main - La solución en principio es sencilla y sería especificar una codificación, en nuestro caso UTF-8.
* Bug en control_Triangulo (método saberTipo())- La solución igual que la anterior es sencilla, bastaría con agregar la opción default al switch.

## Análisis e impacto de los posibles cambios

Tras estudiar la posibilidad de solucionar el bug de la clase control_Triangulo, hemos decidido que agregar la opción default al switch no tendría sentido, ya que nunca se podría alcanzar esa opción, afectando así a la cobertura. Si se desea comprobar estos hechos hemos dejado comentado ese fragmento del código de la clase control_Triangulo.

## Criterio de prioridad

| Cambio  | Prioridad |
| ------------- | ------------- |
| Codificación Scanner clase Main  | Alta  |
| Añadir default a saberTipo() | Media-baja  |

## Asignación de tareas

Ya que el plan para realizar esta práctica era hacer el trabajo correspondiente por parejas, decidimos que unificaremos el esfuerzo y tiempo, trabajando de forma conjunta.

## Plan de mantenimiento

| Cambio  | Esfuerzo (Tiempo) | Hora límite |
| ------------- | ------------- | ------------- | 
| Codificación Scanner clase Main | 15 min  | 22:15 |
| Añadir default a saberTipo()  | 30 min  | 22:45 |
| Informes | 1h | 23:45 |

## Registro de aprobación

El registro de aprobación es aprobado el día 21/12. Se adjunta captura de los issues creados relativos a la tarea de corrección realizada.

![g1](https://user-images.githubusercontent.com/92174955/209018581-8b16c1b2-2179-4cb8-8cea-e04d38069050.JPG)

Todos ellos han sido cerrados de forma satisfactoria. Más información ha sido añadida dentro de cada commit como comentario después del cierre de este.

# Informe de ejecución

## Uso de ramas para cambios en mantenimiento


Para tratar con el mantenimiento, se crea la rama Mantenimiento, que contendrá los informes y cambios correspondientes a los incrementos de estos. A su vez, en caso de que los cambios sean fructíferos, se planteará la opción de realizar un pull&request hacia la rama main, con el objetivo de incrementar esta hasta su versión 0.1.3, ya con el mantenimiento comprobado.

## Estado del sistema tras los cambios
Si se ha accedido a los comentarios del commit Triangulo 0.1.2 podemos ver que existe una solución sencilla para el bug, pero tras estudiar la solución hemos concluido que es preferible no corregirlo. Al solucionar el bug se pierde cobertura, además no se podrá cubrir nunca esa parte del código (o eso creemos) ya que posibles entradas que podrían llegar al default son controladas antes de llegar a éste. Por lo que nuestro informe final de findbugs sería el siguiente.

![cn1](https://user-images.githubusercontent.com/92174955/209015854-b08076d0-5890-441b-905c-51278ece8006.jpeg)
