# PF-01 — Ajustes y ampliación de la matriz de aceptación

**Estado:** los 86 criterios originales están en [la matriz](02-MATRIZ-DE-ACEPTACION.md). CPA-87–120 conservan su condición de 34 escenarios propuestos para aprobación de cobertura; ejecución pendiente. Se usan datos sintéticos o autorizados. Los escenarios que dependan de servicios o decisiones de lanzamiento se registran como bloqueados cuando corresponda.

## A. Ajustes ya incorporados en la matriz original

| ID original | Precisión del resultado esperado |
|---|---|
| CPA-28 | Sin RUC puede completar alta válida y preparar negocio; venta real condicionada a validación legal y modelo de cobro centralizado. |
| CPA-32 | Formalización conserva también historial financiero y liquidaciones; no habilita cobro directo automáticamente. |
| CPA-39 | Fuente oficial gratuita autorizada prioritaria; validación mediante servicio autorizado es requisito de provisionalidad. |
| CPA-40 | Documento validado no acredita titularidad; puede dar acceso a provisionalidad de 30 días si cumple requisitos restantes. |
| CPA-41 | Falla técnica no rechaza ni concede provisionalidad; preservar verificación previa vigente compatible. |
| CPA-45 | Alta ordinaria automática, sin excluir revisión posterior de documento/selfie en V1. |
| CPA-46 | Subsanar según reglas, sin reiniciar plazo provisional; no extenderlo mediante carga inválida. |
| CPA-67 | Preparación privada siempre que el alta sea válida; si cumple condiciones de provisionalidad, puede publicar/vender con restricciones. |
| CPA-68 | Sin habilitación provisional válida ni ordinaria, se rechaza publicación. |
| CPA-69 | Distinguir habilitación provisional y ordinaria; ambas dependen de condiciones aplicables; ordinaria exige titularidad comprobada. |
| CPA-70 | Cualquiera de las habilitaciones no publica automáticamente tiendas/productos. |
| CPA-71–73 | Incluye vencimiento y rehabilitación por TIT; mantener estados propios, evaluar restricciones restantes. |
| CPA-74 | Incluye cobro exclusivo mediante Mishi para sin RUC, prohibición de adelanto directo provisional y requisitos de retiro. |
| CPA-75 | Mantener gestión autorizada de obligaciones y fondos legítimos; no confiscar automáticamente. |
| CPA-76 | No propagar indiscriminadamente; si varias tiendas/empresas dependen de la misma identidad pendiente, el vencimiento sí restringe sus ventas. |

## B. Nuevos escenarios propuestos

| ID | Escenario | Resultado esperado | Reglas |
|---|---|---|---|
| CPA-87 | Documento declarado, sin validación autorizada | Solo borrador si la edad es desconocida; si la mayoría de edad ya está acreditada y el alta es válida, preparación privada; no provisionalidad ni ventas. | TIT-02,04,19 |
| CPA-88 | Validación satisfactoria y demás requisitos cumplidos | Provisionalidad desde primera concesión, 30 días calendario; publicación no automática. | TIT-04,05,07; HCO-10 |
| CPA-89 | Servicio oficial caído | No conceder provisionalidad nueva ni rechazar automáticamente; conservar preparación autorizada y verificaciones vigentes compatibles. | TIT-19; RVS-04,05 |
| CPA-90 | Presenta ambas caras y selfie completas durante plazo | Caso de revisión; envío no equivale a aprobación. | TIT-23–26,33 |
| CPA-91 | Acredita identidad y titularidad por mecanismo oficial suficiente | Evaluar habilitación ordinaria sin evidencias redundantes. | TIT-18,35 |
| CPA-92 | Revisor comprueba evidencia suficiente de identidad y titularidad | Evaluar habilitación ordinaria según requisitos restantes. | TIT-12,26,34 |
| CPA-93 | Evidencia visual genera dudas razonables | Solicitar evidencia adicional; no aprobar automáticamente. | TIT-33,34; RVS-11 |
| CPA-94 | Vence el plazo aplicable sin entrega ni subsanación vigente | Restringir exposición y ventas nuevas en tiendas dependientes. Conservar dashboard y gestión de pedidos anteriores. | TIT-05,09,10,14 |
| CPA-95 | Presentación válida día 28, revisión posterior al vencimiento | Mantener provisionalidad por demora de Mishi, salvo restricciones justificadas. | TIT-15; RVS-13 |
| CPA-96 | Carga vacía, ajena o con una fotografía requerida ausente al vencimiento | No considerar entrega válida ni extender indefinidamente; restringir ventas. | TIT-09; RVS-13,14 |
| CPA-97 | Proveedor crea otra tienda o empresa durante plazo | No reiniciar reloj de identidad; verificar requisitos particulares de nueva empresa. | TIT-13,14,22 |
| CPA-98 | Vence plazo para identidad que administra tres tiendas dependientes | Restricción comercial en las tres; otros contextos independientes no afectados automáticamente. | TIT-09,14; RVS-16 |
| CPA-99 | Presenta documentación después del vencimiento | Puede subsanar; recuperar habilitación solo tras verificación suficiente y reevaluación. | TIT-11,12; RVS-23 |
| CPA-100 | Provisional intenta cobrar adelanto directamente | Operación rechazada en servidor. | TIT-30; RVS-27 |
| CPA-101 | Provisional aparece en tienda pública | No mostrar distintivo de identidad plenamente verificada. | TIT-21 |
| CPA-102 | Sin RUC intenta configurar cobro directo | Rechazado aun si dispone de habilitación comercial; cobro exclusivo vía Mishi. | PFL-04,05 |
| CPA-103 | Sin RUC intenta vender en producción sin validación jurídica del modelo | Bloquear habilitación real; no confundir prueba sintética con venta autorizada. | PFL-03,17 |
| CPA-104 | Natural con RUC no correspondiente a identidad | No habilitar ventas bajo RUC ajeno; corregir o resolver conflicto según evidencia. | PFL-14; RVS-06 |
| CPA-105 | Jurídica con RUC válido pero representación pendiente | No actuar públicamente en nombre de empresa ni acceder a datos ajenos. | PFL-15; RVS-05,06 |
| CPA-106 | Pago confirmado, producto pendiente de entrega | Fondos no disponibles para retiro. | PFL-19–21,29 |
| CPA-107 | Entrega confirmada, pago pendiente | No generar saldo disponible hasta confirmar pago y demás condiciones. | PFL-20,21 |
| CPA-108 | Producto recibido o servicio cumplido, pago confirmado y sin otras retenciones | Generar importe elegible disponible una sola vez. | PFL-07,19–21,28 |
| CPA-109 | Incidencia sobre importe de pedido | Retener importe afectado según reglas; no bloquear indiscriminadamente otros importes. | PFL-22; RVS-16 |
| CPA-110 | Retiro parcial/total con saldo suficiente e identidad y cuenta comprobadas | Registrar solicitud y reservar importe; no exigir cierre semanal. | PFL-06,08,23,25 |
| CPA-111 | Solicitudes concurrentes exceden saldo | No sobregirar ni duplicar transferencia; validar en servidor. | PFL-24–26; RVS-27 |
| CPA-112 | Transferencia falla definitivamente y se concilia | Recuperar importe disponible salvo restricción; conservar historial. | PFL-27,28 |
| CPA-113 | Cuenta receptora de tercero no autorizado | Bloquear retiro afectado, no alterar saldos arbitrariamente. | PFL-08,16; RVS-17 |
| CPA-114 | Vendedor sin RUC se formaliza como misma persona | Conservar proveedor e historial financiero; evaluar nuevos medios de cobro. | PFL-11,12,14 |
| CPA-115 | Error simple de formato o archivo | Usuario corrige sin requerir revisor. | RVS-02,03 |
| CPA-116 | DNI asociado a otra cuenta o RUC a otro proveedor | Impedir constitución duplicada y resolver conflicto, sin acceso ajeno automático. | RVS-06,07 |
| CPA-117 | Indicios justificados de fraude después del alta | Derivar a seguridad y aplicar medidas proporcionales auditadas; conservar obligaciones existentes. | RVS-15,16,19,24,28 |
| CPA-118 | Revisor intenta cambiar saldo o identidad arbitrariamente | Rechazar por falta de atribuciones; auditar operaciones sensibles. | RVS-17,18,27 |
| CPA-119 | Dos revisores resuelven simultáneamente la misma versión | No generar resoluciones contradictorias; conservar trazabilidad. | RVS-19,26 |
| CPA-120 | Usuario sin permiso consulta fotografías o selfie | Rechazar acceso; documentos privados y conservación conforme a política. | TIT-17,31,32; RVS-20,27 |

CPA-87–93 corresponden a la propuesta actual de provisionalidad. La propuesta histórica de siete escenarios de titularidad fue sustituida antes de incorporarse a la matriz original.
