# Confirmación de Pedido – Diagrama de Actividades UML

## Descripción
Este proyecto representa el proceso de confirmación de pedido de una tienda online mediante un diagrama de actividades UML realizado en DIA.

El objetivo es modelar las validaciones, el procesamiento del pago y las tareas posteriores a la compra utilizando concurrencia con nodos Fork y Join

# Explicación del Diagrama

## 1. Inicio del proceso
El proceso comienza cuando el usuario selecciona la opción **“Finalizar compra”**.


## 2. Validaciones del sistema
El sistema realiza dos validaciones:

- Validar stock.
- Validar sesión del usuario.

Después se utiliza un nodo **Fork** para ejecutar en paralelo:

- Verificar stock disponible.
- Verificar sesión válida.

### Posibles errores
- Si no hay stock disponible, el sistema muestra el mensaje:
  - **“Stock no disponible”**
- Si la sesión no es válida:
  - **“Sesión no válida”**

Si ambas verificaciones son correctas, el proceso continúa.


## 3. Registro y generación de información
El sistema realiza las siguientes tareas:

- Registrar pedido.
- Generar PDF de la factura.
- Enviar correo electrónico.

Estas actividades representan las tareas posteriores a la validación de compra.


## 4. Proceso de pago
Después del registro del pedido:

- Se inicia el proceso de pago.
- El sistema recibe el resultado del pago.


## 5. Finalización
Si el pago es exitoso, el sistema muestra el mensaje:

**“Mostrar mensaje de confirmación”**

Finalmente, el proceso termina con el nodo final UML.


# Uso de Fork y Join

## Fork
El nodo Fork permite dividir el flujo para ejecutar actividades en paralelo:

- Verificación de stock.
- Verificación de sesión.

Esto mejora la eficiencia del sistema.


## Join
El nodo Join sincroniza ambos procesos antes de continuar con el registro del pedido y el procesamiento del pago.


# Bibliografía

[1] OMG (Object Management Group): Consultar la especificación formal de UML en https://www.omg.org/spec/UML/.

[2] IBM Documentation: "UML activity diagrams", 2021. Disponible en: https://www.ibm.com/docs/en/rhapsody/9.0.1?topic=diagrams-uml-activity.

[3] Visual Paradigm: "UML Activity Diagram Tutorial". Disponible en: https://www.visual-paradigm.com/guide/uml/what-is-activity-diagram/.
