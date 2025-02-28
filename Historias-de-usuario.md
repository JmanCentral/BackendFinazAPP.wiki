### Historias de Usuario

#### **HU-01: Registro de Usuarios**
**Como** usuario nuevo  
**Quiero** crear una cuenta en la aplicación  
**Para** poder acceder a sus funcionalidades  

**Criterios de Aceptación**  
- Debe permitir ingresar nombre, correo y contraseña  
- Debe validar que el correo no esté registrado  
- La contraseña debe tener un mínimo de 8 caracteres  

---

#### **HU-02: Autenticación de Usuarios**
**Como** usuario registrado  
**Quiero** iniciar sesión en la aplicación  
**Para** acceder a mi cuenta de manera segura  

**Criterios de Aceptación**  
- Debe validar el correo y contraseña  
- Debe generar un JWT al autenticar correctamente  
- Si las credenciales son incorrectas, debe mostrar un mensaje de error  

---

#### **HU-03: Registro de Ingresos Mensuales**
**Como** usuario  
**Quiero** registrar mis ingresos mensuales  
**Para** tener un control de mis finanzas  

**Criterios de Aceptación**  
- Debe permitir ingresar la cantidad y la fuente del ingreso  
- Debe actualizarse automáticamente cada mes  

---

#### **HU-04: Registro de Ingresos Casuales**
**Como** usuario  
**Quiero** registrar ingresos eventuales como regalos o deudas  
**Para** llevar un control preciso de mis ingresos  

**Criterios de Aceptación**  
- Debe permitir ingresar la cantidad y el motivo del ingreso  
- Se debe actualizar el saldo total  

---

#### **HU-05: Modificación de Ingresos Mensuales**
**Como** usuario  
**Quiero** modificar mis ingresos mensuales  
**Para** corregir errores o actualizar valores  

**Criterios de Aceptación**  
- Debe permitir modificar la cantidad de ingresos  
- No debe permitir modificar ingresos de meses anteriores  

---

#### **HU-06: Modificación de Ingresos Casuales**
**Como** usuario  
**Quiero** modificar mis ingresos casuales  
**Para** actualizar valores cuando sea necesario  

**Criterios de Aceptación**  
- Debe permitir editar la cantidad y la descripción del ingreso  

---

#### **HU-07: Eliminación de Ingresos**
**Como** usuario  
**Quiero** eliminar ingresos mensuales y casuales  
**Para** mantener un registro limpio y actualizado  

**Criterios de Aceptación**  
- Debe permitir eliminar ingresos de la lista  
- No debe permitir eliminar ingresos de meses cerrados  

---

#### **HU-08: Registro de Gastos**
**Como** usuario  
**Quiero** registrar mis gastos en diferentes categorías  
**Para** llevar un control detallado de mis finanzas  

**Criterios de Aceptación**  
- Debe permitir seleccionar una categoría  
- Debe registrar la cantidad y fecha del gasto  

---

#### **HU-09: Listado de Gastos por Categoría**
**Como** usuario  
**Quiero** ver mis gastos organizados por categorías  
**Para** analizar mejor mis hábitos de consumo  

**Criterios de Aceptación**  
- Debe mostrar los gastos agrupados por categoría  
- Debe permitir seleccionar el período de consulta  

---

#### **HU-10: Modificación y Eliminación de Gastos**
**Como** usuario  
**Quiero** modificar o eliminar mis gastos  
**Para** corregir errores o eliminar registros innecesarios  

**Criterios de Aceptación**  
- Debe permitir editar la cantidad y categoría de un gasto  
- Debe permitir eliminar gastos registrados  

---

#### **HU-11: Visualización de Gastos en Gráfico**
**Como** usuario  
**Quiero** ver mis gastos en un gráfico de torta  
**Para** tener una representación visual de mis finanzas  

**Criterios de Aceptación**  
- Debe mostrar los gastos en un gráfico circular  
- Debe incluir el dinero disponible como referencia  

---

#### **HU-12: Creación de Recordatorios**
**Como** usuario  
**Quiero** crear recordatorios de pagos  
**Para** recibir alertas sobre pagos pendientes  

**Criterios de Aceptación**  
- Debe permitir agregar fecha y descripción del pago  
- Debe permitir personalizar la notificación  

---

#### **HU-13: Actualización de Recordatorios**
**Como** usuario  
**Quiero** marcar recordatorios como pagados o vencidos  
**Para** mantener mi lista de pendientes actualizada  

**Criterios de Aceptación**  
- Al marcar como pagado, debe cancelar la notificación  
- Si un recordatorio vence, debe alertar al usuario  

---

#### **HU-14: Creación de Alertas de Gasto**
**Como** usuario  
**Quiero** establecer un límite de gasto para cada categoría  
**Para** recibir alertas cuando me exceda  

**Criterios de Aceptación**  
- Debe permitir configurar un monto límite  
- Debe notificar cuando se supere el límite  

---

#### **HU-15: Modificación y Eliminación de Alertas**
**Como** usuario  
**Quiero** modificar o eliminar alertas de gasto  
**Para** ajustar mis límites cuando sea necesario  

**Criterios de Aceptación**  
- Debe permitir modificar los montos límite  
- Debe permitir eliminar alertas  

---

#### **HU-16: Generación de Reportes Gráficos**
**Como** usuario  
**Quiero** ver reportes gráficos de mis gastos  
**Para** analizar mis finanzas en diferentes períodos  

**Criterios de Aceptación**  
- Debe mostrar reportes semanales, mensuales y anuales  

---

#### **HU-17: Generación de Recomendaciones**
**Como** usuario  
**Quiero** recibir recomendaciones personalizadas  
**Para** mejorar mi manejo financiero  

**Criterios de Aceptación**  
- Debe basarse en mis patrones de gasto  

---

#### **HU-18: Creación de Alcancías Digitales**
**Como** usuario  
**Quiero** crear metas de ahorro  
**Para** planificar mis finanzas a largo plazo  

**Criterios de Aceptación**  
- Debe permitir definir un objetivo y un monto meta  

---

#### **HU-19: Listado de Gastos Ascendente**
**Como** usuario  
**Quiero** ver mis gastos ordenados de menor a mayor  
**Para** identificar gastos pequeños que suman  

**Criterios de Aceptación**  
- Debe ordenar los gastos de menor a mayor  

---

#### **HU-20: Listado de Gastos Descendente**
**Como** usuario  
**Quiero** ver mis gastos ordenados de mayor a menor  
**Para** identificar en qué gasto más dinero  

**Criterios de Aceptación**  
- Debe ordenar los gastos de mayor a menor  

---

#### **HU-21: Recuperación de Contraseña**
**Como** usuario  
**Quiero** recuperar mi contraseña  
**Para** acceder a mi cuenta si la olvido  

**Criterios de Aceptación**  
- Debe permitir recuperar la contraseña por email  

---

#### **HU-22: Generación de Consejos Financieros**
**Como** usuario  
**Quiero** recibir consejos sobre manejo financiero  
**Para** aprender mejores prácticas  

**Criterios de Aceptación**  
- Debe mostrar consejos generales sobre finanzas  

---

#### **HU-23: Consejos Financieros Personalizados**
**Como** usuario  
**Quiero** recibir consejos adaptados a mi situación  
**Para** mejorar mi manejo financiero  

**Criterios de Aceptación**  
- Debe usar IA para generar consejos basados en mi uso  

---

#### **HU-24: Consulta de Gastos por Fechas**
**Como** usuario  
**Quiero** consultar mis gastos en un rango de fechas  
**Para** analizar mis hábitos de consumo en períodos específicos  

**Criterios de Aceptación**  
- Debe permitir seleccionar una fecha de inicio y fin  

---

Cada historia está estructurada con el formato clásico de **"Como... Quiero... Para..."**, junto con los **criterios de aceptación** que permiten verificar su correcta implementación. ¡Espero que te sirva! 🚀
