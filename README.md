# SIGLAPTA — Sistema Web de Inspección y Verificación de Automotores

SIGLAPTA es una aplicación web desarrollada para digitalizar el registro y seguimiento de inspecciones de automotores. El sistema sustituye formatos físicos por formularios digitales, permite consultar el historial de inspecciones y generar reportes en PDF.

**Proyecto realizado durante la residencia profesional** en Sistemas de Apoyo Técnico al Transporte S.A. de C.V.  
**Periodo:** enero de 2025 – enero de 2026  
**Participación:** desarrollo Full Stack.

## Problema y objetivo

El proceso de inspección se apoyaba en formatos físicos. SIGLAPTA se planteó para centralizar la captura de información, aplicar validaciones durante el llenado, conservar un historial consultable y facilitar la generación de reportes.

## Funcionalidades principales

### Perfil técnico
- Inicio de sesión.
- Selección de la línea de inspección.
- Captura de información mediante formularios digitales.
- Validación de campos obligatorios.
- Consulta del historial de inspecciones.
- Generación de reportes en PDF.

### Perfil administrador
- Administración de usuarios.
- Activación y suspensión de cuentas.
- Administración de registros.
- Importación y exportación del historial.

## Tecnologías y herramientas

| Área | Tecnologías |
|---|---|
| Backend | Node.js, Express.js |
| Interfaz web | HTML, CSS, JavaScript |
| API | Servicios REST y datos JSON |
| Reportes | jsPDF, html2canvas |
| Ejecución de procesos | PM2 y scripts de Windows |
| Control de versiones | Git y GitHub |

> **Nota sobre los datos:** la arquitectura documentada del proyecto utiliza archivos JSON (usuarios.json e historial.json) para almacenar información. No se presenta SQL Server ni MongoDB como base de datos de esta aplicación.

## Arquitectura general

La aplicación está organizada de forma modular, con una separación entre interfaz web, lógica del servidor y servicios de la API.

```mermaid
flowchart TD
    U[Usuario técnico / Administrador] --> UI[Interfaz web HTML, CSS y JavaScript]
    UI --> API[API REST]
    API --> BE[Backend Node.js y Express]
    BE --> USERS[(usuarios.json)]
    BE --> HISTORY[(historial.json)]
    BE --> PDF[Generación de reportes]
    PDF --> TOOLS[jsPDF y html2canvas]
    BE --> PM[Gestión de procesos con PM2]
```

## Mi participación

Durante el proyecto participé en actividades de desarrollo Full Stack, principalmente en:

- Desarrollo de funcionalidades del backend con Node.js y Express.
- Implementación y consumo de endpoints para operaciones de inspección e historial.
- Colaboración en la interfaz web utilizada para la captura de información.
- Implementación de validaciones para campos requeridos.
- Generación de documentos PDF mediante jsPDF y html2canvas.
- Apoyo en la ejecución y administración de procesos con PM2 y scripts de Windows.
- Uso de Git para el control de versiones y colaboración bajo prácticas ágiles.

## Recorrido de demostración

El siguiente flujo sirve como guía para presentar las funciones principales del sistema:

1. **Acceso:** iniciar sesión con una cuenta autorizada.
2. **Selección:** entrar al módulo de inspección y seleccionar la línea correspondiente.
3. **Captura:** completar las secciones del formulario digital.
4. **Validación:** comprobar el comportamiento de los campos obligatorios.
5. **Historial:** guardar la inspección y consultar los registros disponibles.
6. **Reporte:** generar el documento PDF de la inspección.
7. **Administración:** mostrar la gestión de usuarios y las opciones de importación/exportación del historial.

No se publican credenciales de acceso. Actualmente no se proporciona una URL de demostración en línea; la evidencia visual y el recorrido documentado están disponibles en el estudio del proyecto enlazado abajo.

## Evidencia y documentación

- [Ver el caso de estudio, capturas de pantalla y documentación técnica en Notion](https://app.notion.com/p/e34d6c796358431c8907ed1c7bcd6e74)
- [Consultar el código fuente empaquetado (SATT_SR.zip)](./SATT_SR.zip)

El caso de estudio incluye capturas de la pantalla de acceso, menú principal, formularios, validaciones, historial y generación de reportes, además del documento técnico del proyecto.

## Ejecución local

El repositorio conserva el código fuente dentro de SATT_SR.zip. Los comandos exactos de instalación y ejecución no se especifican aquí porque es necesario validar primero la estructura interna del paquete, sus dependencias y su configuración. Así se evita publicar instrucciones que no correspondan al proyecto real.

## Alcance y resultados

SIGLAPTA permitió llevar a un entorno digital los flujos documentados de captura de inspecciones, validación de datos, consulta de historial y generación de reportes. No se incluyen porcentajes de mejora de tiempo, productividad o reducción de errores porque no se cuenta con métricas verificadas para respaldarlos.

---

**Autor:** Ricardo Andrade  
**Repositorio:** [RikaAndrade/sattsr](https://github.com/RikaAndrade/sattsr)
