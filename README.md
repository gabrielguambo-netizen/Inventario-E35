# Inventario E35

Sistema web de gestión de inventario para la Licorería E35, ubicada en Riobamba, Ecuador.

## Descripción del proyecto

Inventario E35 es una propuesta de plataforma web orientada a digitalizar y automatizar los procesos de inventario de la licorería, facilitando el control de productos, compras, ventas, caja y reportes.

El sistema busca reemplazar los registros manuales, mejorar la organización de la mercadería y optimizar el tiempo del personal del negocio.

## Problemática

Actualmente, la licorería realiza el control de inventario de forma manual, lo que genera dificultades en el registro, la organización y la reposición de productos. Esta situación puede ocasionar desabastecimiento y pérdidas de ventas.

## Objetivos

### Objetivo general

Desarrollar una plataforma que permita el control del inventario de la licorería E35.

### Objetivos específicos

- Facilitar la consulta de productos disponibles y generar alertas de stock mínimo.
- Notificar a los dueños la falta de stock para evitar pérdidas en las ventas semanales.
- Crear un inventario digital que registre las entradas y salidas de productos.

## Módulos del sistema

| Módulo | Funcionalidades |
| --- | --- |
| Administración | Inicio de sesión, gestión de usuarios, roles y permisos. |
| Inventario | Gestión de productos y categorías, consulta de stock, alertas de stock mínimo, registro de compras y bajas de inventario. |
| Ventas | Registro de ventas, métodos de pago y gestión de contactos de clientes y proveedores. |
| Caja | Registro de gastos operativos y cierre de caja diario. |
| Reportes | Generación de reportes de ventas, inventario y compras, con exportación a PDF y XLS. |

## Actores del sistema

| Actor | Responsabilidad |
| --- | --- |
| Administrador | Gestionar productos, compras, bajas, usuarios, gastos, cierres de caja y reportes. |
| Vendedor | Registrar ventas, consultar stock y gestionar clientes, sujeto a la validación de permisos. |
| Proveedor | Entregar mercadería y su factura. |
| Cliente | Solicitar productos, realizar el pago y recibir la factura. |
| SRI | Autorizar facturas electrónicas; integración pendiente de definición. |

## Reglas de negocio

- Los productos no podrán eliminarse permanentemente; únicamente podrán desactivarse.
- La asignación de categorías a los productos será opcional.
- Las bajas por rotura o deterioro deberán contar con una justificación.
- Los gastos de insumos del local no deberán afectar el inventario.
- Las devoluciones y anulaciones estarán sujetas a las reglas de facturación documentadas y a las aclaraciones pendientes.
- Los permisos del vendedor deberán respetar las restricciones del negocio, pendientes de aclaración en determinados procesos.

## Alcance y limitaciones

El alcance inicial se concentra en la gestión operativa de la licorería. No contempla comercio electrónico, integración automática con sistemas de proveedores externos ni elaboración de estados financieros.

## Documentación del proyecto

| Documento | Versión | Contenido |
| --- | --- | --- |
| Project Charter | 0.01 | Contexto, problemática, objetivos y solución propuesta. |
| Documento de elicitación | 0.1 | Entrevistas, necesidades y restricciones del negocio. |
| Documento de requisitos | 0.1 | Requisitos de negocio, funcionales, no funcionales y reglas de negocio. |
| Documento de casos de uso y modelado de procesos | 0.2 | Actores, 11 casos de uso, diagramas UML, 11 diagramas de actividad y trazabilidad. |

## Equipo de trabajo

| Integrante | Rol |
| --- | --- |
| Gabriel Guambo | Scrum Master |
| Naomi Vallejo | Tester / Product Owner |
| Katherine Santamaría | Backend |
| Paula Camacho | Frontend |
| Misael Quishpe | Full Stack |
| Doménica Viscarra | Diseñadora UX/UI |
| Alex Mora | Stakeholder |

**Stakeholder principal:** Caterine Parreño – Administradora del negocio.

## Beneficios esperados

- Mayor control del inventario.
- Reducción de pérdidas de ventas por falta de productos.
- Alertas oportunas de stock mínimo.
- Optimización del tiempo y de los procesos operativos.

---

