# Sistema de Optimización y Distribución de Medicamentos (SODIM)

## 1. Descripción del Proyecto

El proyecto busca desarrollar un sistema de software para la optimización de la entrega de medicamentos en EPS en Colombia. El objetivo es reducir los tiempos de espera, mejorar la trazabilidad de los medicamentos y garantizar que los pacientes reciban sus tratamientos de manera oportuna. Se implementará un sistema basado en **Flask** para el backend, **PostgreSQL** como base de datos y una web app en **React con Vite** para la gestión y consulta del estado de los medicamentos.

## 2. Diseño Arquitectónico del Proyecto

El sistema constará de los siguientes componentes:

### **Backend:**
- Desarrollado en Django y FastAPI.
- Gestión de órdenes de medicamentos y seguimiento de entregas.
- Base de datos PostgreSQL alojada en la nube.
- API REST para la comunicación con el frontend.

### **Frontend:**
- HTML, CSS & JS
- Interfaz para que pacientes y administradores consulten el estado de sus pedidos.
- Panel para farmacias y personal de salud para gestionar las órdenes.

### Flujo del Sistema SODIM:

#### 1. Médico Genera la Prescripción (Actor: Médico)
- **Acción**: El médico de una EPS genera una prescripción médica para un paciente a través de la GUI para médicos.
- **API involucrada**: Prescripción Médica API
  - **Endpoint**: `POST /prescriptions` (envía los datos de la prescripción).
  - **Entrada**: Datos de la prescripción médica (medicamento, dosis, condiciones del paciente, etc.).
  - **Proceso**: El sistema calcula el puntaje de prioridad basándose en el estado de salud, grupo poblacional, condiciones especiales (como enfermedades crónicas), y el tiempo de espera del paciente.
- **Responsabilidad**: Este servicio maneja el cálculo de la prioridad para cada prescripción y la registra en la base de datos.

#### 2. Verificación de Sistema de Distribución de la EPS (Actor: Sistema de EPS / Operador Logístico Externo)
- **Acción**: La prescripción generada es enviada a la siguiente etapa para determinar el sistema de distribución.
- **API involucrada**: Distribución API
  - **Endpoint**: `GET /distribution-system/{eps_id}` (verifica si la EPS tiene su propio sistema de distribución).
  - **Entrada**: ID de la EPS que recibe la prescripción.
  - **Salida**: Identificación del sistema de distribución (interno de EPS o externo).
- **Responsabilidad**: Determina si la EPS tiene su propio sistema de distribución o si debe enviarse a un operador logístico externo.

#### 3. Envío de Solicitud de Entrega (Actor: EPS / Operador Logístico Externo)
- **Acción**: Si la EPS tiene un sistema propio, la solicitud se enviará a este. Si no, se enviará al operador logístico externo de la ciudad.
- **API involucrada**: Distribución API
  - **Endpoint**: `POST /orders` (envía la prescripción para su procesamiento).
  - **Entrada**: Datos de la prescripción con el puntaje de prioridad y los detalles de distribución.
  - **Proceso**: El sistema procesa la prescripción en función del sistema de distribución determinado (interno o externo).

#### 4. Gestión de Inventario de Medicamentos (Actor: Sistema de Inventario EPS / Operador Logístico Externo)
- **Acción**: El sistema de distribución verifica si el medicamento está disponible en el inventario.
- **API involucrada**: Inventario API
  - **Endpoint**: `GET /inventory/{medication_id}` (verifica el stock disponible para el medicamento solicitado).
  - **Entrada**: ID del medicamento (prescripción) y la EPS/operador logístico que gestiona la entrega.
  - **Salida**: Disponibilidad del medicamento.
- **Responsabilidad**: El sistema verifica si hay stock suficiente para cumplir con la entrega. Si no, puede asignar el medicamento a un paciente con mayor prioridad o crear un aviso para reabastecimiento.

#### 5. Orden de Entrega Generada y Confirmación de Medicamento POS (Actor: EPS / Operador Logístico Externo)
- **Acción**: Si la prescripción es de un medicamento POS (medicamento del Plan Obligatorio de Salud), se acepta automáticamente y se genera la orden de entrega.
- **API involucrada**: Orden de Entrega API
  - **Endpoint**: `POST /delivery-orders` (genera la orden de entrega de medicamentos POS).
  - **Entrada**: Datos de la orden (incluyendo medicamento POS, paciente, dirección de entrega).
  - **Proceso**: La orden se acepta y se crea en el sistema, notificando al paciente por correo electrónico o teléfono.
- **Responsabilidad**: Crear y enviar la orden de entrega de medicamento POS al paciente.

#### 6. Procesamiento de Medicamentos No POS (Actor: EPS / Operador Logístico Externo)
- **Acción**: Si la prescripción es para un medicamento No POS (requiere autorización especial), el sistema verifica la prioridad del paciente.
- **API involucrada**: Medicamentos No PBS API
  - **Endpoint**: `POST /non-pos-orders` (gestiona la orden de medicamentos No POS).
  - **Entrada**: Prescripción, puntaje de prioridad, detalles del paciente.
  - **Proceso**: Si el puntaje de prioridad es alto, la solicitud se procesa de inmediato y se notifica al paciente sobre la fecha y lugar de entrega.
- **Responsabilidad**: Este servicio evalúa la prioridad y acelera el proceso de entrega según el puntaje.

#### 7. Confirmación de la Orden de Entrega (Actor: Operador Logístico Externo / Farmacia EPS)
- **Acción**: El operador logístico o la farmacia EPS confirma la entrega del medicamento al paciente.
- **API involucrada**: Confirmación de Entrega API
  - **Endpoint**: `POST /delivery-confirmation` (confirma la entrega del medicamento).
  - **Entrada**: ID de la orden, estado de entrega (completa o fallida).
  - **Salida**: Confirmación de entrega o notificación de fallo.
- **Responsabilidad**: El operador logístico o farmacia actualiza el estado de la entrega, asegurando que el medicamento haya sido recibido correctamente.

#### 8. Notificación al Paciente (Actor: Paciente)
- **Acción**: El paciente recibe una notificación (por teléfono o correo electrónico) sobre el estado de su orden.
- **API involucrada**: Notificación API
  - **Endpoint**: `POST /notifications` (envía la notificación de la orden).
  - **Entrada**: Información del paciente (teléfono, correo) y detalles de la orden.
  - **Salida**: Confirmación de que la notificación ha sido enviada correctamente.
- **Responsabilidad**: Enviar al paciente la información de la entrega, incluyendo la fecha, hora y lugar de la entrega.

### Modelo de Contexto

![Modelo_Contexto_Multimedia drawio](https://github.com/user-attachments/assets/e538df5f-99ce-44c2-922f-4443962b8c3e)



# Historia de Usuario Sugerida

(Propuesta) Historia Seleccionada: Seguimiento del estado de un pedido de medicamentos

Como paciente, quiero consultar en tiempo real el estado de mi pedido de medicamentos, para saber cuándo y dónde debo recogerlo, y evitar filas o confusiones.

Se enfoca directamente en la interfaz de usuario, especialmente desde el rol del paciente.
Permite aplicar elementos visuales enriquecidos como:
- Línea de progreso del pedido (solicitado → aprobado → despachado → entregado)
- Mensajes y alertas contextuales
- Colores, íconos y microinteracciones
- Brinda una experiencia útil, clara y centrada en el usuario final, ideal para mostrar calidad visual y de usabilidad.
- Puede incluir elementos de accesibilidad (texto alternativo, contrastes, adaptabilidad móvil).

![image](https://github.com/user-attachments/assets/f800d84e-6fb2-490b-a964-df938dfb615a)

## 3. Actividades y Artefactos

### 3.1. Definición del Contexto y Alcance

#### **Descripción del Dominio:**
Optimización de entrega de medicamentos en EPS.

**Objetivo:**
Mejorar la eficiencia en la distribución de medicamentos, reducir tiempos de espera y garantizar la entrega efectiva.

#### **Descripción General del Alcance:**
- **Gestión de Órdenes:** Registro de solicitudes de medicamentos.
- **Seguimiento de Entrega:** Estado del pedido en tiempo real.
- **Notificaciones:** Aviso a pacientes cuando el medicamento esté disponible.
- **Reportes y Análisis:** Generación de estadísticas sobre distribución y tiempos de entrega.

### 3.2. Definición de Funcionalidades (Requisitos Funcionales)

#### **Historias de Usuario**

**HU1: Registro de Solicitudes de Medicamentos**  
**Como** paciente, **quiero** solicitar medicamentos de mi tratamiento a través del sistema, **para** evitar desplazamientos innecesarios.  
**Beneficio:** Agiliza la solicitud de medicamentos y mejora la accesibilidad.  
**Criterios de Aceptación:**  
- El paciente puede buscar medicamentos disponibles.
- Se debe registrar la EPS a la que está afiliado.
- La solicitud debe ser validada por la EPS antes de su procesamiento.

---

**HU2: Seguimiento del Estado del Pedido**  
**Como** paciente, **quiero** consultar el estado de mi pedido, **para** saber cuándo puedo recogerlo o si ya ha sido enviado.  
**Beneficio:** Reduce la incertidumbre y permite planificación del paciente.  
**Criterios de Aceptación:**  
- El sistema debe mostrar el estado de la solicitud en tiempo real.
- El paciente debe recibir notificaciones sobre cambios en el estado del pedido.

---

**HU3: Gestión de Inventario en Farmacias**  
**Como** farmacia, **quiero** visualizar y administrar el inventario de medicamentos, **para** asegurar que haya suficiente stock y evitar retrasos.  
**Beneficio:** Previene desabastecimientos y mejora la planificación de pedidos.  
**Criterios de Aceptación:**  
- El sistema debe alertar cuando un medicamento esté por agotarse.
- Los administradores pueden actualizar el stock manualmente o mediante integración con sistemas externos.

---

**HU4: Generación de Reportes de Distribución**  
**Como** EPS, **quiero** generar reportes sobre la distribución de medicamentos, **para** analizar tiempos de entrega y mejorar la logística.  
**Beneficio:** Permite tomar decisiones basadas en datos para optimizar la distribución.  
**Criterios de Aceptación:**  
- Se pueden descargar reportes en PDF/Excel.
- Se pueden visualizar métricas clave como tiempos de espera y frecuencia de pedidos.

---

**HU5: Notificación Automática a Pacientes**  
**Como** paciente, **quiero** recibir una notificación cuando mi medicamento esté listo, **para** evitar demoras innecesarias.  
**Beneficio:** Agiliza la recolección y reduce visitas innecesarias a la farmacia.  
**Criterios de Aceptación:**  
- El sistema debe enviar notificaciones por correo/SMS.
- La notificación debe contener el nombre del medicamento y la farmacia donde debe recogerse.

## 4. Vista Arquitectónica del Sistema

### **Módulo Backend (Flask):**
- **Gestión de Usuarios:** Registro de pacientes, farmacias y administradores.
- **Gestión de Pedidos:** Creación, actualización y validación de órdenes de medicamentos.
- **Notificaciones:** Envío de alertas automáticas.
- **Reportes:** Generación de informes sobre distribución y tiempos de entrega.
- **Base de Datos:** PostgreSQL para almacenar información de usuarios, pedidos e inventario.

### **Módulo Frontend (React + Vite):**
- **Dashboard de Administración:** Vista de pedidos en tiempo real.
- **Interfaz de Pacientes:** Seguimiento del estado del pedido.
- **Gestión de Inventario:** Administración de stock en farmacias.

## 5. Selección de Tecnologías

- **Lenguaje:** Python para el backend, JavaScript (React) para el frontend.
- **Framework Backend:** Flask, por su flexibilidad y facilidad de integración con PostgreSQL.
- **Base de Datos:** PostgreSQL, por su robustez en la gestión de datos transaccionales.

## 6. Diseño General de la Base de Datos

- **Tabla de Pacientes:** Almacena información de los pacientes registrados.
- **Tabla de Pedidos:** Registra las órdenes de medicamentos con su estado y tiempos de entrega.
- **Tabla de Farmacias:** Contiene información sobre farmacias y su stock de medicamentos.
- **Tabla de Notificaciones:** Almacena registros de alertas enviadas a los pacientes.

### **Relaciones y Flujo de Datos:**
- Los pacientes pueden hacer múltiples pedidos.
- Cada pedido está vinculado a una farmacia específica.
- La farmacia actualiza el estado del pedido según su disponibilidad.
- Los reportes se generan a partir de los registros de pedidos y entregas.

## 7. Funcionamiento General del Sistema

1. El paciente solicita un medicamento.
2. La EPS valida la solicitud.
3. La farmacia recibe la orden y verifica stock.
4. Se notifica al paciente cuando el medicamento esté listo.
5. El paciente confirma la recepción del medicamento.
6. Se generan reportes y métricas para optimizar el proceso. (POR DEFINIR)