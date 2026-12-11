# 🍺 BURZUM BEER — Interactive Web Frontend & Landing Page

> **Sitio Web Interactivo, Catálogo de Cerveza Artesanal, Comanda Dinámica y Sistema de Reservas**
> *Desarrollado con HTML5 Semántico, CSS3 Arquitectónico (Grid/Flexbox) y JavaScript Vanilla (ES6+)*

---

## 🍺 Acerca del Proyecto

**BURZUM BEER Frontend** es la interfaz gráfica de usuario (GUI) diseñada para la presencia digital y atención al cliente de BURZUM BEER, un GastroPub temático inspirado en la aviación aeronáutica vintage (aviones emblemáticos como el *Spitfire*, *B-17 Heavy Stout*, *P-51 Mustang*) combinada con la cultura del **Rock & Metal**.

Esta aplicación web actúa como la cara pública del establecimiento, permitiendo a los clientes explorar la historia de la cervecería, filtrar la carta de bebidas y platillos temáticos, calcular su consumo mediante una **comanda digital interactiva** y realizar **reservas de mesa en línea**.

---

## 🎯 Requerimientos del Sistema

El desarrollo del frontend satisface los estándares de ingeniería de software definidos en la ruta **SENA ADSO**:

### 📋 Requerimientos Funcionales (RF)

| Código | Requerimiento Funcional | Descripción de la Lógica en Frontend |
| :---: | :--- | :--- |
| **RF-01** | **Navegación SPA / Smooth Scroll** | Permite desplazarse fluidamente entre las secciones (*Inicio, Carta, Reservas, Nosotros, Contacto*) sin recargar la página. |
| **RF-02** | **Catálogo Interactivo con Filtros** | Clasificación dinámica de productos entre *Cervezas Artesanales* y *Comida Temática* usando JavaScript DOM. |
| **RF-03** | **Comanda / Carrito Digital** | Agregar ítems desde el catálogo, modificar cantidades, calcular subtotales/totales en tiempo real y eliminar productos. |
| **RF-04** | **Sistema de Reserva de Mesas** | Formulario interactivo con selección de fecha, hora, número de comensales y tipo de mesa, incluyendo validaciones de campos. |
| **RF-05** | **Modal de Confirmación y Feedback** | Notificaciones flotantes e informativas al usuario tras completar reservas o actualizar la comanda. |
| **RF-06** | **Menú de Navegación Responsivo** | Adaptación automática a dispositivos móviles con menú tipo hamburguesa (*toggle navigation*). |

### 🛡️ Requerimientos No Funcionales (RNF)

* **RNF-01 (Diseño Responsive & Mobile First):** Interfaz adaptativa optimizada mediante CSS Media Queries para Smartphones (320px+), Tablets (768px+) y Escritorios (1024px+).
* **RNF-02 (Rendimiento y Ligereza):** Desarrollado en JavaScript Vanilla puro (ES6+) sin dependencias de frameworks pesados, logrando tiempos de carga inferiores a 1 segundo.
* **RNF-03 (Semántica y Accesibilidad HTML5):** Uso riguroso de etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`) y contraste cromático adecuado (WCAG AA).
* **RNF-04 (Identidad Visual Temática):** Variables CSS globales (`:root`) para consistencia en la paleta de colores (Dorado Ámbar `#f39c12`, Negro Carbón `#111111`, Gris Acero `#2c3e50`).

---

## 🧩 Fases de Desarrollo del Proyecto

El desarrollo del frontend de BURZUM BEER se ejecutó en **4 Fases Sistemáticas de Ingeniería**:

```mermaid
flowchart LR
    classDef phase fill:#2b1055,stroke:#9d4edd,stroke-width:2px,color:#fff;
    classDef step fill:#1e1e2e,stroke:#45475a,stroke-width:1px,color:#cdd6f4;

    subgraph F1["Fase 1: Arquitectura & HTML5"]
        A1["Estructura Semántica"]:::step --> A2["Maquetación de Secciones"]:::step
    end

    subgraph F2["Fase 2: Layout & CSS3"]
        B1["Variables :root"]:::step --> B2["Flexbox & CSS Grid"]:::step
    end

    subgraph F3["Fase 3: Lógica & JS ES6+"]
        C1["DOM & Event Listeners"]:::step --> C2["Estado Reactivo del Carrito"]:::step
    end

    subgraph F4["Fase 4: QA & Responsive"]
        D1["Pruebas Multi-Dispositivo"]:::step --> D2["Optimizaciones UX/UI"]:::step
    end

    F1:::phase --> F2:::phase --> F3:::phase --> F4:::phase
```

### 🔨 Detalle de las Fases:

1. **Fase 1 — Maquetación Semántica (HTML5):**
   * Definición de la estructura documental limpia en `index.html`.
   * Integración de fuentes tipográficas e iconografía vectorial (*Font Awesome*).
   * Creación de contenedores semánticos para el Hero Banner, la sección de productos, la calculadora de comanda y el formulario de reservas.

2. **Fase 2 — Sistema de Diseño y Layout (CSS3):**
   * Creación de `style.css` utilizando **Variables CSS (`:root`)** para centralizar la paleta de colores.
   * Maquetación responsiva combinando **CSS Grid** para la rejilla del menú y **Flexbox** para la barra de navegación y la comanda.
   * Efectos visuales de inmersión: sombreados estilo neón/ámbar, transiciones suaves (`transition: 0.3s ease`) y micro-interacciones hover en botones.

3. **Fase 3 — Programación de Interactividad (JavaScript ES6+):**
   * Implementación de `script.js` utilizando manipulación directa del DOM (`querySelector`, `addEventListener`, `createElement`).
   * Motor de filtrado de productos mediante data-attributes (`data-category`).
   * Objeto estado del carrito para agregar, calcular totales matemáticos en tiempo real y renderizar dinámicamente la lista de consumos.
   * Manejador de eventos para el menú hamburguesa móvil y prevención de envíos por defecto en formularios (`e.preventDefault()`).

---

## ⚡ Problemáticas que Soluciona esta Interfaz Web

<details open>
<summary><b>1. 📜 Catálogo Digital Atractivo e Interactivo</b></summary>
<br>

> **Problema:** Los menús en PDF o papel dificultan la visualización limpia de los ingredientes, graduación alcohólica (ABV), IBU y maridajes del GastroPub.
> 
> **Solución BURZUM BEER:** Una rejilla dinámica con pestañas de filtrado inmediato (*Todas*, *Cervezas Artesanales*, *Cocina del Comando*) con tarjetas enriquecidas visualmente.

</details>

<details open>
<summary><b>2. 🛒 Transparencia de Precios y Autogestión de Comanda</b></summary>
<br>

> **Problema:** Incertidumbre de los clientes sobre el costo total antes de ordenar al mesero.
> 
> **Solución BURZUM BEER:** Comanda digital interactiva en el lateral de la pantalla que suma subtotales por producto y muestra el total exacto de la cuenta en tiempo real.

</details>

<details open>
<summary><b>3. 📅 Agilidad en el Proceso de Reserva de Mesas</b></summary>
<br>

> **Problema:** Congestión en líneas telefónicas o chat manual para consultar disponibilidad de mesas.
> 
> **Solución BURZUM BEER:** Formulario de reservas integrado directamente en la web con selector de fecha, horario, número de personas y confirmación inmediata en pantalla.

</details>

<details open>
<summary><b>4. 📱 Experiencia Multi-Dispositivo (Smartphones & Desktop)</b></summary>
<br>

> **Problema:** Sitios web rígidos que se ven mal en dispositivos móviles.
> 
> **Solución BURZUM BEER:** Diseño adaptativo mediante Breakpoints CSS. Los meseros y clientes pueden consultar la web desde cualquier teléfono o tablet con total comodidad.

</details>

---

## 🏗️ Arquitectura del Repositorio y Archivos

```text
burzum-beer_frontend/
│
├── 📄 index.html          # Estructura de marcado semántico HTML5
├── 🎨 style.css           # Hoja de estilos CSS3, Variables y Responsive Design
├── ⚡ script.js           # Lógica JavaScript ES6+ (DOM, Carrito, Filtros, Modales)
└── 📘 README.md           # Documentación general del repositorio
```

---

## 🔀 Diagramas Visuales de Flujo y Arquitectura (Mermaid)

### 1. 🔄 Diagrama de Flujo de Usuario en la Aplicación Web

```mermaid
graph TD
    A[🚀 Cliente Ingresa a la Web] --> B{¿Qué desea hacer?}
    
    B -->|Explorar Menú| C[📜 Revisa Catálogo de Productos]
    C --> D{Aplica Filtro}
    D -->|Cervezas| E[🍺 Ver Carta de Cervezas]
    D -->|Comida| F[🍔 Ver Carta de Comida]
    E --> G[➕ Agregar a la Comanda]
    F --> G
    G --> H[🛒 Ver Subtotal y Total en Tiempo Real]
    
    B -->|Reservar Mesa| I[📅 Completa Formulario de Reserva]
    I --> J{Validación de Datos}
    J -->|Campos Incompletos| K[⚠️ Alerta: Completar campos requeridos]
    K --> I
    J -->|Datos Válidos| L[✅ Mostrar Modal de Confirmación de Reserva]
    
    B -->|Conocer el Bar| M[🛩️ Leer Sección Sobre Nosotros / Historia]
```

### 2. 🧩 Diagrama de Arquitectura de Módulos JavaScript (DOM Controller)

```mermaid
graph LR
    subgraph HTML_DOM [Página Web - index.html]
        NAV[Barra de Navegación]
        GRID[Rejilla de Catálogo]
        CART_UI[UI Comanda / Carrito]
        FORM[Formulario Reservas]
    end

    subgraph JS_ENGINE [Motor script.js]
        FILTER[Filter Manager]
        CART[Cart State Manager]
        MODAL[Modal Controller]
        NAV_TOGGLE[Mobile Nav Handler]
    end

    NAV <--> NAV_TOGGLE
    GRID <-- Escucha Clicks / Filtra --> FILTER
    CART_UI <-- Re-renderiza Estado --> CART
    FORM <-- Captura submit --> MODAL
```

---

## 🔮 ¿Qué queda haciendo falta para continuar con el proyecto? (Roadmap Futuro)

Este repositorio corresponde a la **Fase 1 (Frontend Cliente)**. Para convertir **BURZUM BEER** en un sistema empresarial de producción de punta a punta (*End-to-End*), se requiere conectar esta interfaz web con el ecosistema Backend y de Base de Datos:

```mermaid
graph TD
    subgraph ACTUAL [✅ Completado - Repositorio Actual]
        FE[💻 Frontend Web UI HTML5/CSS3/JS]
    end
    
    subgraph PROXIMAS_FASES [🔮 Próximas Fases de Desarrollo]
        API[⚡ Backend API RESTful en Python FastAPI / Flask]
        DB[(🛢️ Base de Datos Relacional PostgreSQL / SQLite)]
        POS[📱 Panel de Administración / POS para Meseros]
        IOT[🍺 Módulo IoT Smart Taps - Burzum Squadron]
    end

    FE -. Peticiones HTTP fetch() .-> API
    API <--> DB
    API <--> POS
    API <--> IOT
```

### 📋 Hoja de Ruta de Integración (Fases Faltantes):

- [x] **Fase 1: Landing Page e Interfaz Web Interactiva (COMPLETADA)**
  - Maquetación responsiva, catálogo, comanda client-side y formulario de reserva.

- [ ] **Fase 2: Conexión con Backend API REST (Python FastAPI / Flask)**
  - Conectar el formulario de reservas mediante `fetch()` / `axios` con los gestores Python (`GestorMesas`).
  - Reemplazar los productos estáticos del JS por un `GET /api/productos` consumido directamente desde la bodega.

- [ ] **Fase 3: Persistencia de Datos y Autenticación**
  - Implementar base de datos **PostgreSQL** para almacenar reservas reales y comisiones de venta.
  - Autenticación JWT para diferenciar entre vista **Cliente** (Web) y vista **Mesero / Cajero** (POS).

- [ ] **Fase 4: Pasarela de Pagos en Línea**
  - Integrar **Stripe** / **MercadoPago API** para permitir el pago anticipado de reservas o el cobro digital de la comanda desde la mesa (mediante código QR en la mesa).

- [ ] **Fase 5: Módulo IoT — Telemetría en Tiempo Real (BURZUM SQUADRON)**
  - Conectar la interfaz web mediante **WebSockets** para mostrar en tiempo real la cantidad de mililitros restantes en los barriles de cerveza directamente en el catálogo.

---

## 🚀 Guía de Instalación y Ejecución Local

No requiere de compiladores ni gestores de paquetes externos, ya que está desarrollado con tecnologías web nativas.

### Pasos:

1. **Clonar el repositorio:** `git clone <https://github.com/Burzum94/burzum-beer_frontend>`
2. **Entrar a la carpeta:** `cd burzum-beer_frontend`
3. **Abrir la aplicación:** Abrir `index.html` en cualquier navegador (Chrome, Firefox, Edge) o utilizar la extensión Live Server de VS Code.

---

<p align="center">
  <sub>Realizado por Gonzalo Lizcano para BURZUM BEER • Frontend Web UI • 2026</sub>
</p>
