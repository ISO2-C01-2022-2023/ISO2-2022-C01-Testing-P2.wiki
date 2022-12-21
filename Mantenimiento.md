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
| Codificación Main  | Alta  |
| Añadir default a saberTipo() | Media-baja  |

## Asignación de tareas

## Plan de mantenimiento

## Registro de aprobación

# Informe de ejecución

## Uso de ramas para cambios en mantenimiento

## Estado del sistema tras los cambios