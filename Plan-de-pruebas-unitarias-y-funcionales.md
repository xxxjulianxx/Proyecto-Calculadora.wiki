| Operación | Entrada | Salida Esperada | Descripción |
|-----------|---------|----------------|-------------|
| **Suma sin `+`** | (3, 5) | 8 | Suma de dos números positivos |
| | (0, 0) | 0 | Suma de ceros |
| | (7, -2) | 5 | Suma con número negativo |
| **Resta sin `-`** | (10, 4) | 6 | Resta de dos números positivos |
| | (5, 5) | 0 | Resta con el mismo número |
| | (2, 6) | -4 | Resta con resultado negativo |
| **Multiplicación sin `*`** | (4, 3) | 12 | Multiplicación de dos números positivos |
| | (0, 8) | 0 | Multiplicación con cero |
| | (-2, 3) | -6 | Multiplicación con número negativo |
| **División sin `/`** | (10, 2) | 5 | División de dos números positivos |
| | (9, 3) | 3 | División exacta |
| | (7, 2) | 3 | División entera (descarta decimales) |
| | (5, 0) | Manejo de error | División por cero |

## **Casos de Prueba Funcionales**

| Escenario | Acción | Salida Esperada |
|-----------|--------|----------------|
| **Flujo Completo de Suma** | Usuario selecciona "suma" e ingresa 3 y 5. | "El resultado es: 8" |
| **Flujo Completo de Resta** | Usuario selecciona "resta" e ingresa 10 y 4. | "El resultado es: 6" |
| **Ingreso de Datos Inválidos** | Usuario ingresa "abc" en lugar de un número. | Mensaje de error indicando que solo se permiten números. |
| **División por Cero** | Usuario selecciona "división" e ingresa 5 y 0. | Mensaje de error indicando que la división por cero no es válida. |
| **Ciclo Continuo de Ejecución** | Usuario realiza varias operaciones sin salir del programa. | El sistema permite múltiples cálculos sin interrupción hasta que el usuario elija salir. |
| **Comando de Salida** | Usuario ingresa el comando "salir". | El programa se cierra correctamente sin errores. |

---