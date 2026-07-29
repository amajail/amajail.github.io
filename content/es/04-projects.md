# Contenido — Proyectos

## Título de página
Proyectos

---

### Agent Management Platform
**Cliente: Big Four (confidencial) · CloudX · 2024–2025**
badge: [Destacado]

Plataforma enterprise para gestión de agentes de IA que realizan Retrieval-Augmented Generation (RAG),
consumiendo herramientas MCP y plugins OpenAPI. Construida para escalar en múltiples unidades
de negocio con integración enterprise completa.

Destacados:
- Orquestación de pipelines RAG con MCP y plugins OpenAPI
- Estado de agentes en tiempo real vía SignalR
- Entrega multi-equipo en 5 equipos de 4 países
- Gestión de identidad segura con Microsoft Entra
- Arquitectura event-driven con Azure Service Bus

Stack: React · PostgreSQL · Azure Cosmos DB · AKS · Azure Functions · Service Bus ·
App Configuration · SignalR · Terraform · GitHub Actions · Microsoft Entra

---

### Plataforma de Impuestos Enterprise
**Cliente: Big Four (confidencial) · Cognizant Softvision · 2022–2024**

Plataforma de gestión tributaria a gran escala para una empresa global. Arquitectura de microservicios
con integración completa en Azure, reportes Power BI y hardening de seguridad con SonarQube.

Destacados:
- SAFe PI planning en equipos multiculturales
- Redis para acceso a datos de alta performance
- Calidad de código y seguridad con SonarQube
- Integración con Power BI para reportes ejecutivos

Stack: .NET · REST APIs · Azure Functions · Service Bus · Redis · SQL · Power BI · SonarQube

---

### Plataforma Enterprise Universitaria
**Cliente: UADE · 2009–2020**

Plataforma de larga duración para más de 20.000 usuarios. Evolucionó de un monolito .NET
a un sistema escalable en Azure con CI/CD automatizado, integración de pagos y manejo de alta concurrencia.

Destacados:
- Escalado para alta concurrencia en Azure
- CI/CD automatizado con Jenkins
- Oracle PL/SQL: procedimientos, paquetes y funciones
- Integración con pasarela de pagos

Stack: .NET 4.8 · Oracle (PL/SQL) · Azure · Jenkins · REST APIs

---

## Proyectos personales

Tres aplicaciones hermanas que comparten un design system (`@amajail/ui`) y una capa de
herramientas (`amajail/dev-kit` — un scanner de privacidad y un git guard comunes, para que
una regla escrita una vez se aplique en todas).

Los tres despliegues están detrás de auth de GitHub porque manejan datos financieros reales,
así que llevan una nota de despliegue en lugar de un link en vivo.

---

### my-finances
**Proyecto personal · 2026** · repo: https://github.com/amajail/my-finances.adrimajail.com

Seguimiento de cartera de inversiones para brokers argentinos y estadounidenses. Arquitectura
clean/DDD sobre Azure Functions, con un servidor MCP que permite leer y mantener la cartera de
forma conversacional.

Destacados:
- Servidor MCP con herramientas de lectura y escritura auditadas
- Capa de dominio con entidades y value objects inmutables y validados
- Actualización de precios programada en días hábiles vía timer
- Escala por instrumento para renta fija cotizada cada 100 nominales

Stack: Node · Azure Functions · Azure Table Storage · MCP · Astro · Tailwind v4 · Jest

---

### my-afip
**Proyecto personal · 2025–2026** · repo: https://github.com/amajail/my-afip

Automatización de facturación electrónica ante AFIP. Ingesta órdenes de exchanges de cripto y
emite las facturas correspondientes mediante los web services de AFIP, sin intervención manual.

Destacados:
- Facturación electrónica WSFE con autenticación por certificado
- Corrida semanal desatendida en GitHub Actions
- La ingesta corre localmente: AFIP y el exchange bloquean IPs de nube
- Los errores transitorios ya no consumen un número de orden

Stack: Node · Azure Functions · AFIP WSFE · Astro · Tailwind v4 · GitHub Actions

---

### my-expenses
**Proyecto personal · 2026** · repo y despliegue privados

Analizador de gastos para resúmenes bancarios y de tarjeta argentinos. Convierte PDFs de dos
bancos en un único libro mayor y reporta sobre él, resolviendo las particularidades de los
resúmenes reales.

Destacados:
- Parsers verificados contra resúmenes reales, no muestras sintéticas
- La clave primaria por hash de contenido deduplica las importaciones
- Seguimiento de cuotas que mantiene distintas seis filas mensuales idénticas
- Los pagos de tarjeta se excluyen de los totales para no duplicar compras

Stack: Python · FastAPI · pdfplumber · Azure Table Storage · Astro · Tailwind v4 · Chart.js
