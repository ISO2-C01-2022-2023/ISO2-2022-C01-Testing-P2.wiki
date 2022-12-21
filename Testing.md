# Testing
El objetivo marcado es cumplir con una cobertura del 75%.

## Testing de control_Triangulo
Hemos decidido utilizar la cobertura modifica de condición/decisión. En el pdf podrás encontrar de forma detallada la explicación de la cobertura modificada de condición/decisión. A modo de resumen tendremos 11 casos de prueba para realizar el testing de nuestra clase control_Triangulo, la cual contiene la lógica del problema propuesto. Los valores de prueba para los distintos casos de prueba serán los siguientes.
![image](https://user-images.githubusercontent.com/115094288/209005424-cabf694d-7dc6-485a-93a8-c095bb31c719.png)
Añadiremos una duodécima clase para comprobar que el método funciona cuando se le pasa un valor no numérico.
Éstos casos de prueba se podrán ver en la clase control_TrianguloTest. Todos tienen más o menos la misma estructura, una asignación para los lados, otra para los ángulos, una declaración de un objeto Triangulo inicializado a null, una asignación al objeto triangulo del retorno del método saberTipo(String[] lados, String[] angulos) y un assertNull(objeto Triangulo) o un assertNotNull(objeto Triangulo) dependiendo del caso.

## Testing de Triangulo
En el caso del objeto Triángulo contaremos con dos casos de prueba sencillos que comprobarán el correcto funcionamiento de los getters y los setters de los atributos del objeto

# Informe Surefire

![image](https://user-images.githubusercontent.com/115094288/209007400-aa1875c6-f836-487d-a479-773116086c8b.png)
![image](https://user-images.githubusercontent.com/115094288/209007488-bb1dce0e-0094-45ef-bbce-cebf1ed7e2fb.png)
![image](https://user-images.githubusercontent.com/115094288/209007542-a0206df2-a2cf-4d72-8c2e-d705d42609fb.png)

# Informe Jacoco

## A nivel de paquete:
![image](https://user-images.githubusercontent.com/115094288/209007738-cc7f731d-394f-4b06-a051-3d5db5957604.png)

## Nivel de clase:
![image](https://user-images.githubusercontent.com/115094288/209007821-04d1cba0-558c-4a93-a0ab-372ad12c0ada.png)

### control_Triangulo
![image](https://user-images.githubusercontent.com/115094288/209007970-4fbb9a0b-8ee2-467d-b2c6-71cfd8ba0057.png)

### Triangulo
![image](https://user-images.githubusercontent.com/115094288/209008078-0c87d4b5-f974-4c55-a135-9db18d3b2d27.png)


Gracias al testing realizado se han encontrado errores en el código y duplicidades en casos de prueba que ya han sido solucionados.
