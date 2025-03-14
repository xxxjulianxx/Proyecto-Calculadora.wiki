1. Requerimientos de la calculadora sin Operadores Aritméticos

Requerimientos Funcionales

El sistema debe permitir la ejecución continua sin necesidad de reiniciarse manualmente.
El usuario debe poder seleccionar una operación entre suma, resta, multiplicación y división.
El sistema debe recibir los datos de entrada desde la línea de comandos (stdin-- Entrada estándar).
El cálculo de las operaciones debe realizarse sin el uso de los operadores aritméticos (+, -, *, /).
El sistema debe mostrar el resultado de la operación en la salida estándar (stunt-- Salida estándar).
El usuario debe poder seleccionar otra operación sin necesidad de reiniciar el programa.
El sistema debe permitir al usuario finalizar la ejecución cuando lo indique.
La solución debe ser flexible para la futura adición de nuevas operaciones como factorial, raíz cuadrada y potencia sin afectar la funcionalidad existente.
Se deben implementar pruebas unitarias para cada operación matemática.
Se deben realizar pruebas funcionales para verificar el correcto ingreso y salida de datos.
Requerimientos No Funcionales
La aplicación puede ser desarrollada en cualquier lenguaje de programación.
El código debe seguir principios de modularidad para facilitar su mantenimiento y expansión.
La aplicación debe responder en tiempo razonable a las solicitudes del usuario.
Se debe garantizar la precisión en los cálculos para evitar errores numéricos significativos.

2. Definición de ASR’s (Requisitos arquitectónicos significativos)
Extensibilidad: La arquitectura del software debe permitir la adición de nuevas operaciones matemáticas sin afectar las funcionalidades existentes.
Mantenibilidad: El código debe estar modularizado para facilitar la corrección de errores y la implementación de nuevas funciones.
Seguridad: Debe manejar correctamente entradas inválidas para evitar errores en tiempo de ejecución.
Usabilidad: La interacción con el usuario debe ser clara y sencilla a través de la línea de comandos.

3. Escenarios de Calidad
Extensibilidad
Contexto: Se desea agregar una nueva operación matemática, como el cálculo del factorial.
Estímulo: Un desarrollador introduce la nueva operación en el código.
Respuesta: El sistema acepta la modificación sin afectar las funcionalidades existentes.
Medida: La nueva operación se integra correctamente sin necesidad de cambios significativos en el código base.
Mantenibilidad
Contexto: Un error en la función de multiplicación necesita ser corregido.
Estímulo: Un desarrollador revisa y actualiza la implementación de la multiplicación.
Respuesta: La modificación se realiza sin afectar otras funciones del sistema.
Medida: El tiempo de modificación y prueba del código es mínimo.
Seguridad
Contexto: El usuario ingresa valores no numéricos o nulos.
Estímulo: Se introduce un texto en lugar de un número.
Respuesta: El sistema detecta la entrada inválida y solicita un nuevo ingreso sin fallar.
Medida: El sistema no se bloquea y proporciona un mensaje de error adecuado.
Usabilidad
Contexto: Un usuario novato intenta utilizar la calculadora.
Estímulo: El usuario ejecuta la aplicación y sigue las instrucciones.
Respuesta: Puede operar la calculadora sin necesidad de instrucciones externas adicionales.
Medida: El usuario completa una operación sin dificultades 

4. Justificación de Decisiones Arquitectónicas
Lenguaje de Programación: Python
Motivo: Python es fácil de entender y utilizar para el desarrollador . Además, permite trabajar con bits de manera sencilla, lo cual es necesario para hacer cálculos sin los operadores aritméticos tradicionales.
Interfaz de Línea de Comandos (CLI)
Motivo: No se necesita una pantalla gráfica para usar la calculadora, lo que facilita su uso en cualquier computadora sin requerir instalación de software adicional.
Código Organizado en Módulos
Motivo: Cada operación matemática estará en su propia función dentro del código, lo que facilita hacer cambios o agregar nuevas funciones en el futuro sin afectar el resto del programa.
Validación de Datos de Entrada
Motivo: Si el usuario ingresa algo incorrecto (como letras en lugar de números o intenta dividir por cero), el sistema detectará el error y pedirá corregirlo sin que el programa se cierre inesperadamente.
Uso de Algoritmos Alternativos en Lugar de Operadores Matemáticos
Motivo: Como no se pueden usar los operadores tradicionales (+, -, *, /), se emplearán métodos basados en manipulación de bits para hacer las operaciones de manera eficiente.
Ejecutar en un Bucle Continuo
Motivo: El programa seguirá funcionando hasta que el usuario decida salir, permitiendo realizar múltiples cálculos sin necesidad de reiniciarlo cada vez.
Fácil Expansión para Nuevas Operaciones
Motivo: Si en el futuro se quieren agregar más funciones como raíz cuadrada o factorial, se podrá hacer sin modificar el código ya existente, lo que facilita el crecimiento del proyecto sin riesgos.

5. Plan de Pruebas Unitarias y Funcionales
Se diseñarán pruebas unitarias para cada operación matemática implementada, asegurando que los algoritmos funcionan correctamente sin el uso de operadores aritméticos.

