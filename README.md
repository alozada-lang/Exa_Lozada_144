# 🛡️ Shield Lozada: Cybersecurity Awareness Platform

### *Arquitectura de Software para el Fortalecimiento de la Postura de Seguridad Informática*

## 📝 Descripción General
**Shield Lozada** es una plataforma educativa integral (EdTech) diseñada bajo el paradigma **MVC (Modelo-Vista-Controlador)**. Su objetivo principal es mitigar los riesgos asociados a la ingeniería social y vulnerabilidades web mediante un ecosistema de aprendizaje interactivo. La plataforma implementa mecanismos de control de acceso, persistencia de datos relacional y un motor de filtrado de seguridad perimetral a nivel de aplicación.

---

## 🚀 Especificaciones Técnicas (Stack Tecnológico)

* **Backend:** Java Enterprise Edition (Java EE) utilizando Servlets para el control de flujo.
* **Frontend:** Arquitectura responsiva basada en **HTML5, CSS3 y JavaScript**, potenciada con el framework **Bootstrap 5.3** para una interfaz de usuario (UI) ergonómica.
* **Capa de Datos:** Persistencia gestionada mediante **MySQL** con el patrón de diseño **DAO (Data Access Object)** para desacoplar la lógica de negocio del acceso a datos.
* **Seguridad:**
    * **WAF (Web Application Firewall):** Filtro personalizado (`WafFilter`) para la detección y neutralización de ataques de inyección (SQLi y XSS) en tiempo real.
    * **Password Strength Meter:** Algoritmo heurístico en JavaScript para validar la entropía de las credenciales de usuario.
* **Networking:** Implementación de túneles seguros mediante **ngrok** para la exposición de servicios locales a redes externas.

---

## 🛠️ Funcionalidades Implementadas

### 1. Sistema de Gestión de Usuarios (Auth)
Implementa una lógica de autenticación segura con persistencia en base de datos, validando la integridad de las sesiones mediante el objeto `HttpSession`.

### 2. Motor de Progreso de Aprendizaje
Sistema dinámico que calcula el coeficiente de avance del usuario. Utiliza variables de estado para renderizar módulos educativos de forma secuencial, garantizando que el usuario complete las validaciones (quizzes) antes de avanzar.

### 3. Módulo de Feedback y Buzón de Críticas
Un endpoint seguro que permite la comunicación bidireccional entre el usuario y el sistema, procesando datos de texto mediante métodos `POST` protegidos contra scripts maliciosos.

### 4. Seguridad Perimetral (Filtros)
Uso de un interceptor de peticiones que analiza cada `HttpServletRequest` en busca de patrones sospechosos, asegurando la sanitización de entradas antes de llegar a la capa del controlador.

---

## 📊 Gestión del Proyecto (DevOps)
Para la planificación y seguimiento del ciclo de vida del desarrollo (SDLC), se utilizó **Jira Software**:
- **Metodología:** Ágil (Kanban).
- **Trazabilidad:** Integración de tickets de Jira con ramas de GitHub.
- **Control de Calidad:** Gestión de Backlog y reporte de bugs de seguridad.

---

## 📂 Estructura del Proyecto
* `controlador/`: Orquestador de la lógica de negocio y redireccionamiento.
* `modelo/`: Definición de entidades de datos y lógica de persistencia (DAO).
* `config/`: Parámetros de conexión a la base de datos (JDBC).
* `web/`: Recursos de vista (JSP), estilos (CSS) y lógica de cliente (JS).

---
**Desarrollado como proyecto de ciberseguridad avanzada.**
