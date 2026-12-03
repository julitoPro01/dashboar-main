# PF-01 — Dependencias, pendientes y continuidad

**Estado:** diseño documentado; ejecución pendiente según dependencias.
**Regla:** no decidir unilateralmente requisitos de negocio diferidos, ni implementar o migrar en esta entrega.

## 1. Dependencias abiertas

| Tema | Situación / condición | Efecto sobre PF-01 |
|---|---|---|
| Servicio definitivo de autenticación | Evaluación técnica pendiente; mantener Google, correo y teléfono. | Implementación real de métodos, seguridad y recuperación. |
| SMS y WhatsApp | Proveedor tecnológico y contratación pendientes. | Verificación telefónica real; se podrán preparar pruebas controladas sin declarar servicio real operativo. |
| RENIEC y Migraciones | Verificar disponibilidad oficial, autorización de uso comercial, modalidad de acceso, tarifas y límites. Priorizar servicios gratuitos autorizados. | Validación documental; no asumir que consulta pública autoriza automatización. |
| Titularidad y edad | Aplicar el procedimiento V1 y las dos vías de acreditar edad del anexo 06. | Acreditar edad antes del alta, validar documento para provisionalidad y comprobar titularidad para habilitación ordinaria o retiros. |
| RUC y representación | RUC-01–26 fijan evidencia admisible y tratamiento según resultado; pendiente la frecuencia de revalidación y la disponibilidad de fuentes reales. | Condiciona actuación empresarial y ventas según perfil. |
| Requisitos legales y tributarios para vender | Validar Perú y cada país de operación antes de habilitar ventas reales; especialmente la situación sin RUC. | No interpretar el registro sin RUC como autorización de venta. |
| Privacidad y conservación | Revisión legal de términos, bases de tratamiento, políticas de retención y derechos. | Protección documental y operaciones reales. No retener documentación indefinidamente sin justificación. |
| Revisión y subsanación | Subsanación documental provisional aprobada: 5 días por expediente en las condiciones del anexo 06. Plazos operativos de revisión por Mishi pendientes. | Preservar provisionalidad durante revisiones de entregas válidas y oportunas. |
| Publicación por canales | Dominio propio, pendiente de integración. | No confundir activación administrativa, publicación ni compra efectiva. |
| Catálogo compartido | Diseño F12 aprobado en su propio ámbito; verificar estado local. | No asumir implementado; vínculo opcional no habilita comercialmente. |
| Venta mayorista, personalización y servicios | Aplicar las decisiones específicas existentes; servicios con funcionalidades aún por definir. | No implementar anticipadamente ni sustituir contratos vigentes. |
| Pedidos, pagos y protección del comprador | Dominios específicos; evaluar riesgos de adelantos directos en proveedores nuevos. | Requisitos de venta/cobro/retiro y obligaciones históricas. |
| Antifraude avanzado y reputación | Pendiente de dominio específico. | Sin garantías de honestidad por identidad verificada. No aprobar controles avanzados por implicación. |
| Empresas y tiendas adicionales | Incorporación/gestión posterior definida a nivel general. Políticas de cobro, condiciones y tarifas pendientes. | No implementar monetización ni asumir gratuidad o pago obligatorio. |
| Suscripciones, comisiones y servicios de Mishi | Dominio de monetización pendiente para esta entrega. | No incorporar reglas económicas nuevas. |
| Colaboradores | Gestión, invitaciones, permisos detallados y desvinculación en proceso independiente. | Conservar la arquitectura de identidad y relaciones aprobada. |
| Transferencia de titularidad / cambio de persona jurídica | Procedimiento independiente pendiente. | No tratar como edición ordinaria ni como formalización de la misma persona natural. |
| Autenticación posterior al registro | PF-02: login, sesiones, recuperación, selección de contextos. | No implementar anticipadamente desde PF-01. |
| Referencias documentales iniciales | No se dispone de todas las tablas textuales ID→regla de etapas 01–10. | Verificar correspondencia exacta antes de cerrar trazabilidad; no inventarla. |

Los [requisitos de lanzamiento](06-PRECISIONES-FINALES-PF-01.md#requisitos-pendientes-de-lanzamiento) comprenden viabilidad tributaria, comprobantes, contratos, fondos de terceros, solución de pagos, registros y formalización de Mishi. Los servicios indicados en SVF son candidatos. La retención ordinaria de evidencias dura 30 días tras la resolución definitiva; los 90 días adicionales para copias residuales requieren validación. Las simulaciones solo acreditan comportamiento en pruebas.

## 2. Propuesta de entregas futuras (no autorización de implementación)

| Entrega | Alcance |
|---|---|
| E01 | Identidad centralizada y arquitectura de cuentas. |
| E02 | Registro, métodos de acceso y verificación. |
| E03 | Ciclo de vida, recuperación y consentimiento. |
| E04 | Incorporación comercial y perfiles legales. |
| E05 | Verificación de identidad y resolución excepcional. |
| E06 | Constitución del proveedor y primera tienda. |
| E07 | Primer acceso y configuración comercial. |
| E08 | Habilitación comercial e integración. |
| E09 | Pruebas de aceptación, seguridad y regresión. |

Esta división es orientativa y debe contrastarse con el plan de trabajo real. No crear automáticamente una nueva fase ni renumerar las existentes. F12 es el catálogo compartido en el plan previo; PF-01 es una numeración de diseño funcional, no su sustitución. Los escenarios dependientes de funcionalidades futuras permanecerán pendientes o bloqueados con causa explícita.

## 3. Fuentes locales relacionadas

- [Plan de trabajo](../../../PLAN-DE-TRABAJO.md)
- [Alta y modalidades](../../../COMMERCE/ALTA-PROVEEDOR-Y-MODALIDADES-DE-VENTA.md)
- [Diseño de registro](../../../../DESIGN/SELLER_PORTAL/REGISTER.md)

## 4. Continuidad funcional propuesta

| Proceso | Tema |
|---|---|
| PF-01 | Registro e incorporación — diseño aprobado |
| PF-02 | Autenticación y acceso — siguiente diseño |
| PF-03 | Perfil y seguridad del usuario |
| PF-04 | Gestión de proveedores |
| PF-05 | Gestión de tiendas |
| PF-06 | Gestión de colaboradores y permisos |
| PF-07 | Gestión de categorías y atributos |
| PF-08 | Gestión de productos base |
| PF-09 | Gestión de variantes e inventario |
| PF-10 | Integración del catálogo compartido |
| PF-11 | Personalización de productos |
| PF-12 | Modalidades de venta |
| PF-13 | Publicación y disponibilidad comercial |
| PF-14 | Carrito y proceso de compra |
| PF-15 | Pedidos y cumplimiento |
| PF-16 | Pagos y operaciones financieras |
| PF-17 | Monetización de Mishi |

Secuencia preliminar de análisis, ampliable con costos/rentabilidad, compras, abastecimiento, fabricación, POS, servicios y otros dominios. No significa que los dominios previamente diseñados o implementados se reinicien desde cero.
