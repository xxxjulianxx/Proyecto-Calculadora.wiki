# Requerimientos de la Calculadora sin Operadores Aritméticos

## Requerimientos Funcionales
- El sistema debe permitir la ejecución continua sin necesidad de reiniciarse manualmente.
- El usuario debe poder seleccionar una operación entre **suma, resta, multiplicación y división**.
- El sistema debe recibir los datos de entrada desde la **línea de comandos (stdin)**.
- El cálculo de las operaciones debe realizarse **sin el uso de los operadores aritméticos** (`+`, `-`, `*`, `/`).
- El sistema debe mostrar el resultado en la **salida estándar (stdout)**.
- El usuario debe poder seleccionar otra operación sin reiniciar el programa.
- El sistema debe permitir al usuario **finalizar la ejecución** cuando lo indique.
- La solución debe ser flexible para agregar futuras operaciones como **factorial, raíz cuadrada y potencia**.
- Se deben implementar **pruebas unitarias** para cada operación matemática.
- Se deben realizar **pruebas funcionales** para verificar el correcto ingreso y salida de datos.

## Requerimientos No Funcionales
- La aplicación puede desarrollarse en cualquier **lenguaje de programación**.
- El código debe seguir principios de **modularidad** para facilitar mantenimiento y expansión.
- La aplicación debe responder en un **tiempo razonable**.
- Se debe garantizar **precisión en los cálculos** para evitar errores numéricos.

# Definición de ASR’s (Requisitos Arquitectónicos Significativos)

### **Modularidad**

- **Contexto:** El sistema es una calculadora matemática implementada en Python, que debe permitir fácil mantenimiento y extensibilidad.
- **Estímulo:** Un desarrollador desea agregar una nueva operación matemática o modificar una existente sin afectar el resto del código.
- **Respuesta:** La arquitectura del sistema separa las operaciones matemáticas, la interfaz de usuario y la validación en módulos distintos (operaciones.py,menu_opciones.py,calculadora.py). Esto permite modificaciones localizadas sin impactar otros módulos.
- **Medida:** Se debe poder agregar una nueva operación matemática editando solo operaciones.py y una pequeña parte de calculadora.py. El tiempo estimado para la adición de una operación no debe superar los 10 minutos.

### **Extensibilidad**
- **Contexto:** Se desea agregar una nueva operación matemática, como el cálculo del factorial.
- **Estímulo:** Un desarrollador introduce la nueva operación en el código.
- **Respuesta:** El sistema acepta la modificación sin afectar las funcionalidades existentes.
- **Medida:** La nueva operación se integra correctamente sin necesidad de cambios significativos en el código base.

### **Mantenibilidad**
- **Contexto:** Un error en la función de multiplicación necesita ser corregido.
- **Estímulo:** Un desarrollador revisa y actualiza la implementación de la multiplicación.
- **Respuesta:** La modificación se realiza sin afectar otras funciones del sistema.
- **Medida:** El tiempo de modificación y prueba del código es mínimo.

### **Seguridad**
- **Contexto:** El usuario ingresa valores no numéricos o nulos.
- **Estímulo:** Se introduce un texto en lugar de un número.
- **Respuesta:** El sistema detecta la entrada inválida y solicita un nuevo ingreso sin fallar.
- **Medida:** El sistema no se bloquea y proporciona un mensaje de error adecuado.

### **Usabilidad**
- **Contexto:** Un usuario novato intenta utilizar la calculadora.
- **Estímulo:** El usuario ejecuta la aplicación y sigue las instrucciones.
- **Respuesta:** Puede operar la calculadora sin necesidad de instrucciones externas adicionales.
- **Medida:** El usuario completa una operación sin dificultades.

# Justificación de Decisiones Arquitectónicas

### **Lenguaje de Programación: Python**
**Motivo:** Python es fácil de entender y permite trabajar con bits para realizar cálculos sin los operadores aritméticos tradicionales.

### **Interfaz de Línea de Comandos (CLI)**
**Motivo:** No se necesita una interfaz gráfica, facilitando el uso en cualquier computadora sin instalación adicional.

### **Código Organizado en Módulos**
**Motivo:** Cada operación matemática estará en su propia función dentro del código, facilitando modificaciones o nuevas funciones sin afectar el resto.

### **Validación de Datos de Entrada**
**Motivo:** Si el usuario ingresa datos inválidos (ej. letras en lugar de números o división por cero), el sistema lo detectará y solicitará corrección sin cerrar el programa.

### **Uso de Algoritmos Alternativos en Lugar de Operadores Matemáticos**
**Motivo:** Se utilizarán métodos basados en manipulación de bits para realizar operaciones sin `+`, `-`, `*`, `/`.

### **Ejecución en un Bucle Continuo**
**Motivo:** El programa seguirá funcionando hasta que el usuario decida salir, permitiendo múltiples cálculos sin reiniciar.

### **Fácil Expansión para Nuevas Operaciones**
**Motivo:** Se podrán agregar funciones como raíz cuadrada o factorial sin modificar el código existente.