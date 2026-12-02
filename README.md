# 🚚 TraceQ — Diseño de app móvil para gestión logística de flotas

**TraceQ** es el diseño (UI/UX) de una aplicación móvil para empresas de transporte y distribución. Permite **monitorear la flota en tiempo real, gestionar pedidos, planificar y optimizar rutas** y reaccionar rápido ante incidentes, todo desde un solo lugar.

> *"Optimiza tus rutas en tiempo real y transforma la logística de tu flota con tecnología de punta."*

El diseño se realizó en **Figma**. Este repositorio reúne las pantallas exportadas y la documentación del producto.

🔗 **Prototipo en Figma:** https://www.figma.com/design/NsCDRTIfsgQQFDPCjNCN67/TraceQ?node-id=0-1&t=mSx8qhbhtpNTs4lK-1

---

## 📌 Contenido

- [Problema que resuelve](#-problema-que-resuelve)
- [Vista general](#-vista-general)
- [Módulos y funcionalidades](#-módulos-y-funcionalidades)
- [Flujos principales](#-flujos-principales)
- [Sistema de diseño](#-sistema-de-diseño)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Autores](#-autores)

---

## 🎯 Problema que resuelve

Los equipos de logística suelen gestionar pedidos, rutas e incidentes en herramientas separadas, lo que retrasa la reacción cuando algo sale mal. TraceQ concentra esa información y propone acciones claras:

- Ver el estado de **envíos, vehículos y pedidos** de un vistazo.
- **Detectar y atender incidentes** (retrasos, desviaciones de ruta) con prioridad.
- **Planificar rutas** optimizadas según carga, vehículo y zona.
- **Avisar a clientes y destinatarios** cuando hay cambios en la entrega.

En la pantalla de bienvenida se destacan los beneficios esperados: **+24 % de velocidad promedio** y **−15 km de ruta optimizada** (cifras de ejemplo del prototipo).

## 🖼️ Vista general

![Acceso, panel, pedidos, mapa y alertas](docs/recorrido_1.png)

_Onboarding · Login · Panel · Gestión de pedidos · Mapa en vivo · Alertas activas_

![Creación de pedido, confirmación, incidentes, reasignación y ruta](docs/recorrido_2.png)

_Plantilla · Validar dirección · Pedido creado · Detalle de incidente · Reasignar conductor · Ruta activa_

![Planificación, filtros, simulación, ETA y evidencia](docs/recorrido_3.png)

_Pedidos pendientes · Filtros · Simulación de ruta · ETA dinámico · Notificar destinatario · Evidencia de entrega_

## 🧩 Módulos y funcionalidades

La app se navega con una barra inferior de tres secciones: **Monitoreo**, **Pedidos** y **Planificación**.

### 🔐 Acceso
- **Onboarding** con propuesta de valor y métricas clave.
- **Login corporativo**: las cuentas las gestiona la organización, así que no hay registro público.

### 📊 Panel (Home)
- Indicadores del día: **envíos activos, vehículos en ruta, pedidos fallidos y pedidos entregados**, con la variación respecto al día anterior.
- Gráfica de **pedidos entregados en la semana**.
- **Personalizar panel**: el usuario elige qué indicadores y gráficas ver.
- **Búsqueda de pedidos** por ID y centro de notificaciones.

### 🗺️ Monitoreo
- **Mapa en vivo** con la ruta del vehículo y una tarjeta del conductor: próxima parada, combustible y velocidad promedio.
- **Alertas activas** clasificadas por prioridad (alta, media y baja): incumplimiento del SLA, desviación de ruta, retrasos leves.
- **Detalle del incidente**: pedido afectado, tiempo transcurrido y cronograma del envío (depósito, zona de retraso, destino).
- **Reasignar conductor**: muestra al conductor actual y propone a los disponibles cerca, con el "mejor match", su carga y tiempo estimado.
- **Notificar al cliente** con confirmación antes de enviar.
- **ETA dinámico**: hora estimada de llegada, tiempo restante, estado del tráfico, causa del retraso y seguimiento en vivo.
- **Notificar al destinatario** por **SMS o email**, con vista previa del mensaje.
- **Evidencia fotográfica**: foto, firma del destinatario, hora, estado y ubicación geolocalizada, con opción de descargarla.

### 📦 Pedidos
- **Gestión de pedidos** con búsqueda y pestañas: *Todos*, *Plantillas* y *Mis plantillas*.
- **Crear pedido**: remitente, destinatario, dirección de entrega y detalles del paquete.
- **Validar dirección** con geocodificación y opción de **ajustar el pin en el mapa** (muestra el nivel de precisión).
- **Plantillas de ruta** reutilizables: guardar, usar, **editar** y **eliminar** (con confirmación).
- **Confirmación del pedido** con ID de seguimiento, estado, transportadora y fecha estimada de entrega; permite compartir los detalles.
- **Buscar pedido** con resultados por ID.

### 🗓️ Planificación
- Lista de **pedidos pendientes** con prioridad, fecha, carga y distancia del viaje.
- **Filtros**: área (norte/sur), fecha de entrega, tipo de vehículo (camión, van, EV) y solo rutas disponibles.
- **Enrutamiento**: ruta activa con paradas ordenadas, distancia y tiempo.
- **Simulación y optimización**: peso, volumen, tiempo estimado y resumen de paradas, con opción de editar antes de **confirmar y despachar**.

## 🔄 Flujos principales

```text
Login → Panel ──┬─ Monitoreo → Alertas → Detalle del incidente ─┬─ Reasignar conductor
                │                                               └─ Notificar al cliente
                │            └─ ETA dinámico → Notificar destinatario (SMS / Email)
                │            └─ Evidencia de entrega
                ├─ Pedidos → Crear pedido → Validar dirección → Confirmación
                │          └─ Plantillas → Usar / Editar / Eliminar
                └─ Planificación → Filtros → Enrutamiento → Simulación → Confirmar y despachar
```

## 🎨 Sistema de diseño

- **Formato:** pantallas móviles de 393 px de ancho.
- **Paleta:** azul marino para acciones principales, azules claros para tarjetas y paneles, y naranja como acento de marca.
- **Estados con color:** prioridad alta (rojo), media (naranja) y baja (verde); en tránsito (azul) y pendiente (rojo).
- **Componentes reutilizables:** barra de navegación inferior, tarjetas de métricas, tarjetas de incidente, modales y hojas inferiores (filtros, notificaciones, confirmaciones).

## 📂 Estructura del repositorio

```text
.
├── README.md
└── docs/
    ├── recorrido_1.png        # resumen visual del recorrido (1/3)
    ├── recorrido_2.png        # resumen visual del recorrido (2/3)
    ├── recorrido_3.png        # resumen visual del recorrido (3/3)
    └── pantallas/             # las 135 pantallas exportadas (PNG)
```

Cada archivo de `docs/pantallas/` corresponde a un estado de una pantalla. Por ejemplo, `alertas_1_1.png` o `detalle_incidente_2.png`. Los números indican las variaciones del mismo flujo.

> ℹ️ Los nombres, empresas, pedidos y cifras que aparecen son **datos de ejemplo** del prototipo.

## 👥 Autores

- _Isabella García Gómez_
- _Ana María Vélez Ramírez_
- _Juan José Galvis Copete_

**Universidad del Quindío** · Ingeniería de Sistemas y Computación
