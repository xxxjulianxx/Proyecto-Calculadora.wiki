1.R/
Funcionales

1. El sistema debe permitir al usuario seleccionar una operación (suma, resta, multiplicación, división).
2. Debe recibir los números de entrada desde la línea de comandos.
3. Debe calcular el resultado sin utilizar operadores aritméticos (+, -, *, /).
4. Debe mostrar el resultado en la salida estándar.
5. Debe permitir la ejecución continua hasta que el usuario decida salir.
6. Debe ser extensible para futuras operaciones (factorial, potencia, raíz cuadrada).

No Funcionales

1. Debe ser eficiente y rápido en la ejecución de operaciones.
2. Debe ser modular para facilitar la integración de nuevas funciones.
3. Debe ser tolerante a errores en la entrada del usuario.
4. Debe ser multiplataforma (Windows, Linux, Mac).
5. Debe contar con pruebas unitarias y funcionales

2.R// 
Priorización de Atributos de Calidad

Extensibilidad: Permitir agregar nuevas operaciones sin modificar las existentes.
Fiabilidad: Manejo de errores en la entrada y ejecución precisa de operaciones.
Usabilidad:Interfaz simple basada en la línea de comandos.
Eficiencia:Algoritmos optimizados sin operadores aritméticos.
Mantenibilidad:Código modular y bien documentado.

3.R// 
Definición de ASR’s (Architectural Significant Requirements)

Extensibilidad: El sistema debe permitir agregar nuevas operaciones fácilmente
Modularidad: Cada operación debe estar en su propia función o clase para mantener el código limpio.
Gestión de Errores: Debe manejar entradas incorrectas y prevenir bloqueos del programa.
Ejecución Continua: El usuario puede realizar múltiples operaciones sin reiniciar el programa.

4.R// 
Escenarios de Calidad

Escenario 1 (Extensibilidad): Se debe poder agregar una nueva operación (ej. factorial) sin modificar el código existente.
Escenario 2 (Fiabilidad): Si el usuario ingresa un valor no numérico, el sistema debe manejarlo y pedir la entrada nuevamente.
Escenario 3 (Eficiencia): La operación de multiplicación y división debe ejecutarse en un tiempo aceptable sin operadores * y /.
Escenario 4 (Usabilidad): La interfaz debe ser clara y fácil de entender para cualquier usuario.

5.R// 
Justificación de Decisiones Arquitectónicas

Uso de estructuras modulares: Cada operación se maneja en una función separada para facilitar mantenimiento y extensibilidad.
Uso de bucles y operaciones bit a bit: Para evitar el uso de operadores aritméticos, utilizaremos sumas iterativas, restas sucesivas y desplazamientos binarios.
Entrada validada: Se usará try-except en Python para evitar fallos al ingresar valores no válidos.
Ejecución en bucle: Permite continuar sin reiniciar el programa










