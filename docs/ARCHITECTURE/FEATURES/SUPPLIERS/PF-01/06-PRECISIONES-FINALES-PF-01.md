# PF-01 — Precisiones finales de incorporación

**Estado:** decisiones aprobadas para el diseño de PF-01. Este anexo complementa [DC-01 a DC-03](04-DECISIONES-COMPLEMENTARIAS.md). Los requisitos de lanzamiento conservan su estado pendiente.

## EDAD — Reglas consolidadas

La edad se exige al constituir el proveedor, incluyendo el solicitante que representa una persona jurídica. El día de cumplir 18 años es elegible. Si no se puede comprobar la edad, conservar el borrador y no constituir proveedor ni primera tienda. La antigua posibilidad de alta privada con identidad declarada sigue siendo válida solo si la mayoría de edad ya está comprobada y se satisfacen otros requisitos de alta. Una caída de la consulta documental no es rechazo definitivo. Si también impide comprobar edad, esperar en el borrador; si edad está acreditada por otra evidencia admitida, evaluar alta privada según reglas existentes. No aplicar por extensión a clientes ni colaboradores. No usar el plazo de 30 días para omitir edad. El servidor admite también una confirmación autorizada de «18 años cumplidos» vinculada al documento del solicitante. Esta confirmación es suficiente sin conocer ni volver a pedir su fecha de nacimiento.

| ID | Regla |
|---|---|
| EDAD-01 | Exigir 18 años cumplidos para constituirse como proveedor. |
| EDAD-02 | Solicitar la fecha de nacimiento si falta evidencia de edad. Una confirmación autorizada de mayoría de edad vinculada al DNI/CE satisface el requisito por sí sola. |
| EDAD-03 | Priorizar comprobación mediante fuentes oficiales autorizadas. |
| EDAD-04 | Si se recibe fecha de nacimiento comprobada, calcular la edad en la fecha de evaluación. Si se recibe confirmación de mayoría de edad, registrar el resultado y el método. Evitar almacenar una edad fija. |
| EDAD-05 | Comprobar mayoría de edad antes de constituir proveedor. |
| EDAD-06 | La habilitación provisional no permite omitir mayoría de edad. |
| EDAD-07 | Permitir retomar incorporación al cumplir mayoría de edad. |
| EDAD-08 | No suspender automáticamente cuenta personal por edad mínima comercial. |
| EDAD-09 | Validar requisito desde servidor. |
| EDAD-10 | No contemplar excepciones para proveedores menores en V1. |

## TIT — Reglas consolidadas

En V1, revisión visual de ambas caras del documento y selfie: legibilidad, integridad, vigencia cuando corresponda, coincidencia de número, nombres y, cuando esté disponible y comprobada, fecha de nacimiento con los datos validados, coherencia aparente y ausencia de indicios evidentes de manipulación. Una selfie estática no garantiza presencia ni titularidad. Solicitar nueva imagen si es deficiente, evidencia adicional (incluida selfie sosteniendo documento o videollamada excepcional) si existe duda razonable, y revisión especializada ante posible fraude. No exigir evidencia redundante cuando mecanismo autorizado suficiente acredita titularidad. Estados conceptuales: pendiente, en revisión, observada, aprobada, rechazada, invalidada; vencimiento provisional independiente. El reloj de identidad dura 30 días desde primera habilitación provisional, no desde alta, sin reinicio por subsanación ni otras tiendas/empresas. Evidencia válida oportuna protege frente a demoras de Mishi; carga inválida no protege.

| ID | Regla |
|---|---|
| TIT-36 | Diferenciar validez documental, mayoría de edad y titularidad. |
| TIT-37 | Solicitar fotografías frontal y posterior del documento y selfie para revisión manual. |
| TIT-38 | Comprobar legibilidad e integridad de evidencias. |
| TIT-39 | Contrastar datos con resultados de validación autorizada. |
| TIT-40 | Evaluar coherencia visual de evidencias. |
| TIT-41 | No considerar fotografía estática prueba biométrica concluyente. |
| TIT-42 | Solicitar evidencia adicional solo por causa justificada. |
| TIT-43 | No exigir videollamada ni fotografía sosteniendo documento de manera generalizada. |
| TIT-44 | Permitir subsanar evidencias deficientes. |
| TIT-45 | Derivar posibles manipulaciones o suplantaciones a revisión especializada. |
| TIT-46 | Admitir mecanismos externos autorizados que acrediten suficientemente titularidad. |
| TIT-47 | Evitar evidencias redundantes cuando titularidad ya esté acreditada. |
| TIT-48 | Registrar método utilizado para acreditar titularidad. |
| TIT-49 | Mantener trazabilidad de resoluciones y fundamentos. |
| TIT-50 | Permitir invalidar verificación aceptada por causa justificada. |
| TIT-51 | Mantener habilitación provisional de 30 días previamente aprobada. |
| TIT-52 | Mantener independiente selección del servicio tecnológico. |
| TIT-53 | Restringir acceso a evidencias a personal expresamente autorizado. |

### Subsanación de la evidencia documental

Se concede un único plazo de 5 días calendario por expediente si el proveedor presentó a tiempo ambas caras del documento y la selfie y la entrega contiene un defecto corregible. El revisor comunica en el dashboard el archivo afectado, el motivo y la fecha límite y envía un aviso al contacto verificado. Rige el vencimiento posterior entre los 30 días originales y los 5 días desde la comunicación. Durante la subsanación y mientras Mishi revisa la corrección recibida a tiempo, se conserva la habilitación provisional salvo restricción justificada. Si el defecto persiste tras la revisión y ya venció el plazo aplicable, o vence sin corrección, se restringen exposición y pedidos nuevos. Una carga vacía, ajena o con una foto requerida ausente al vencimiento original no genera el plazo. Los indicios de fraude se derivan de inmediato. Se conservan el dashboard y las obligaciones previas; una presentación tardía exige verificación suficiente y reevaluación para rehabilitarse. Las cargas sucesivas no reinician el reloj.

## SVF — Reglas consolidadas

Candidatos, no contrataciones: RENIEC para DNI; Migraciones para CE; Google Identity Services; Resend para correo; WhatsApp Cloud API; Twilio u opción más económica para SMS. Confirmar autorización comercial, cobertura de edad/documentos, requisitos de acceso, costos y límites antes de uso real. No automatizar consultas públicas sin autorización. Revisión manual de titularidad V1; biometría futura. Una falla no concede provisionalidad ni invalida por sí sola una verificación vigente. No incluir tarifas históricas como cotizaciones actuales.

| ID | Regla |
|---|---|
| SVF-01 | Priorizar fuentes oficiales autorizadas. |
| SVF-02 | Evaluar RENIEC como fuente principal para DNI. |
| SVF-03 | Evaluar Migraciones como fuente principal para CE. |
| SVF-04 | Exigir capacidad suficiente para comprobar mayoría de edad. |
| SVF-05 | Mantener Google como método de autenticación. |
| SVF-06 | Mantener autenticación por correo electrónico. |
| SVF-07 | Mantener códigos mediante SMS y WhatsApp. |
| SVF-08 | Utilizar adaptadores intercambiables. |
| SVF-09 | Evitar dependencias directas entre servicios externos y reglas comerciales. |
| SVF-10 | Reutilizar verificaciones válidas de una misma identidad. |
| SVF-11 | Evitar consultas y cobros duplicados. |
| SVF-12 | Controlar frecuencia, reintentos y abuso de servicios. |
| SVF-13 | Registrar resultados, consumo y costos. |
| SVF-14 | Permitir configurar límites presupuestarios. |
| SVF-15 | Utilizar simuladores para desarrollo y pruebas. |
| SVF-16 | No considerar falla técnica verificación satisfactoria. |
| SVF-17 | No contratar ni activar servicios de pago sin autorización. |
| SVF-18 | Confirmar requisitos de acceso, cobertura y tarifas antes de integrar servicios reales. |

## RUC — Reglas consolidadas

Persona natural: identidad comprobada y correspondencia del RUC por fuente autorizada; Ficha RUC certificada complementaria si hace falta. Persona jurídica: validar existencia, RUC y facultades vigentes del solicitante; datos de representantes SUNAT son indicio inicial, no sustituyen acreditar poderes suficientes. Vigencia de poder SUNARP u otro instrumento válido cuando corresponda; verificar autenticidad y alcance. RUC activo compatible permite continuar; inexistente se corrige; ajeno o duplicado bloquea incorporación afectada; suspendido o dado de baja restringe nuevas ventas; no habido requiere regularización/evaluación, no presumir prohibición legal universal. Ante falla externa conservar verificación vigente compatible; validación inicial queda pendiente. Representación pendiente no permite actuar públicamente ni acceder a empresa existente. Cambio de representante conserva proveedor, tiendas, historial, revoca permisos sin fundamento y no transfiere fondos a cuenta personal. Formalización natural conserva identidad; nueva sociedad es otra persona jurídica y eventual transferencia exige procedimiento propio. Frecuencia de revalidación pendiente.

| ID | Regla |
|---|---|
| RUC-01 | Validar RUC mediante fuentes autorizadas. |
| RUC-02 | Comprobar correspondencia entre persona natural y RUC. |
| RUC-03 | Evitar documentos redundantes cuando consulta sea suficiente. |
| RUC-04 | Admitir Ficha RUC certificada como evidencia complementaria. |
| RUC-05 | Diferenciar identidad personal, tributaria y jurídica. |
| RUC-06 | Comprobar facultades de representación empresarial. |
| RUC-07 | Admitir vigencia de poder como evidencia de representación. |
| RUC-08 | Verificar autenticidad de evidencias presentadas. |
| RUC-09 | Impedir proveedores duplicados para un mismo RUC. |
| RUC-10 | No conceder acceso empresarial únicamente por conocer RUC. |
| RUC-11 | Diferenciar representación legal y permisos internos. |
| RUC-12 | No extender 30 días provisionales a requisitos tributarios o de representación obligatorios. |
| RUC-13 | Restringir nuevas ventas ante estados tributarios incompatibles con operación. |
| RUC-14 | Permitir subsanar observaciones tributarias. |
| RUC-15 | No invalidar verificaciones vigentes únicamente por fallas externas. |
| RUC-16 | Permitir actualizar representante legal. |
| RUC-17 | Revocar permisos que perdieron fundamento de autorización. |
| RUC-18 | Conservar proveedor e historial ante cambios de representación. |
| RUC-19 | Permitir formalizar persona natural desde dashboard. |
| RUC-20 | Conservar identificador del proveedor durante formalización como persona natural. |
| RUC-21 | Diferenciar formalización personal de constitución de nueva persona jurídica. |
| RUC-22 | No modificar retroactivamente identidad legal de operaciones históricas. |
| RUC-23 | Permitir revalidaciones periódicas y extraordinarias. |
| RUC-24 | Registrar evidencias, resultados y fechas de verificación. |
| RUC-25 | Mantener independientes restricciones administrativas, comerciales y financieras. |
| RUC-26 | Validar requisitos y permisos desde servidor. |

## PRI — Reglas consolidadas

Finalidad: comprobación de identidad y prevención de suplantación, con información previa y base jurídica aplicable. Fotos y evidencias durante trámite y 30 días posteriores a resolución definitiva (aprobada o rechazada); eliminar versiones sustituidas innecesarias y evidencias de borrador cerrado. Excepción justificada por fraude, obligación o requerimiento: motivo, responsable y próxima revisión, no indefinida. Copias residuales: máximo propuesto de 90 días adicionales, sujeto a validación técnica/legal; impedir acceso ordinario y evitar reintroducir datos eliminados al restaurar (detalle técnico a evaluar). Mantener registro mínimo de resultado, método, fecha, responsable y eliminación, según finalidad y plazo legal aplicable, no perpetuamente por defecto. Acceso del titular a sus evidencias conservadas y personal expresamente autorizado; administrador general no tiene acceso por defecto. Archivos privados, cifrados, acceso temporal y auditado; separar de imágenes comerciales. No usar para entrenamiento de IA/publicidad por finalidad original. Definir aviso, derechos, incidentes, bancos de datos y requisitos biométricos antes de producción. Los plazos son política Mishi, no plazos legales afirmados.

| ID | Regla |
|---|---|
| PRI-01 | Limitar recopilación de datos personales a los necesarios. |
| PRI-02 | Informar previamente sobre finalidad del tratamiento. |
| PRI-03 | Utilizar evidencias de identidad exclusivamente para finalidades autorizadas. |
| PRI-04 | Separar archivos confidenciales de comerciales. |
| PRI-05 | Impedir acceso público a evidencias. |
| PRI-06 | Restringir acceso mediante permisos específicos. |
| PRI-07 | Registrar accesos a documentación confidencial. |
| PRI-08 | Proteger archivos mediante cifrado y controles de seguridad. |
| PRI-09 | Utilizar mecanismos de acceso temporal autorizado. |
| PRI-10 | Conservar fotografías durante procedimiento de verificación. |
| PRI-11 | Establecer 30 días de conservación ordinaria después de resolución definitiva. |
| PRI-12 | Automatizar eliminación de evidencias vencidas. |
| PRI-13 | Conservar resultado de verificación independientemente de fotografías. |
| PRI-14 | No invalidar verificación por eliminación programada de evidencias. |
| PRI-15 | Eliminar versiones sustituidas cuando dejen de ser necesarias. |
| PRI-16 | Eliminar evidencias de incorporaciones abandonadas al cerrar borrador. |
| PRI-17 | Admitir conservación excepcional por causas legales o de seguridad justificadas. |
| PRI-18 | Revisar periódicamente excepciones de conservación. |
| PRI-19 | Aplicar políticas de expiración a copias de seguridad. |
| PRI-20 | Permitir ejercicio de derechos sobre datos personales. |
| PRI-21 | Impedir reutilización no autorizada de evidencias para entrenamiento de IA. |
| PRI-22 | Registrar eliminación efectiva sin conservar contenido. |
| PRI-23 | Establecer políticas de respuesta ante incidentes de seguridad. |
| PRI-24 | Considerar obligaciones de inscripción de bancos de datos personales. |
| PRI-25 | Evaluar requisitos adicionales antes de incorporar biometría automatizada. |
| PRI-26 | Validar legalmente política de conservación antes del lanzamiento. |

## VSR — Reglas consolidadas

Alta y preparación privada sin RUC permitidas; ventas reales requieren validación jurídica y solución de pagos apta. Mantener cobro exclusivamente por Mishi, incluso durante provisionalidad; prohibir cobros directos. Custodia efectiva mediante solución regulatoriamente compatible, no asumir una cuenta ordinaria propia ni billetera de propósito general. Liberación exige pago confirmado, recepción del producto o cumplimiento del servicio confirmado y ausencia de retención aplicable; retiro parcial/total por solicitud sobre saldo disponible, sin cierre semanal obligatorio. Reservar importe y prevenir duplicados; fallas definitivas conciliadas restituyen saldo salvo restricción. Verificar titularidad de cuenta receptora y requisitos financieros. Mantener separados fondos propios y ajenos, obligaciones históricas y estados. No fijar comisiones, mínimos, plazos de transferencia, reglas de entrega automática, contracargos o pasarela aquí.

| ID | Regla |
|---|---|
| VSR-01 | Mantener incorporación de personas naturales sin RUC. |
| VSR-02 | Permitir preparación privada de sus negocios. |
| VSR-03 | Condicionar ventas reales sin RUC a viabilidad legal del modelo. |
| VSR-04 | Mantener cobros centralizados mediante Mishi para proveedores sin RUC. |
| VSR-05 | Separar administración funcional de custodia efectiva de fondos. |
| VSR-06 | Utilizar solución de pagos que cumpla requisitos regulatorios aplicables. |
| VSR-07 | Separar fondos de proveedores de ingresos propios de Mishi. |
| VSR-08 | No considerar intermediación financiera sustituto de obligaciones tributarias. |
| VSR-09 | Mantener independientes capacidades administrativas, comerciales y financieras. |
| VSR-10 | Permitir desarrollo y pruebas mediante simuladores. |
| VSR-11 | Impedir activación en producción sin resolver requisitos legales correspondientes. |
| VSR-12 | Trasladar reglas financieras detalladas a su propio dominio funcional. |
| VSR-13 | Conservar PFL-01 a PFL-30 previamente aprobadas. |
| VSR-14 | No exigir nueva incorporación al formalizarse como persona natural con RUC. |

## Requisitos pendientes de lanzamiento

Las referencias de esta tabla se citan como **lanzamiento / LEG-01–08**. El grupo **etapa 09 / LEG-01–31** pertenece al perfil legal en [las reglas funcionales](01-REGLAS-FUNCIONALES.md).

| ID | Requisito |
|---|---|
| LEG-01 | Determinar responsabilidades tributarias de Mishi como intermediario. |
| LEG-02 | Determinar supuestos legalmente admisibles de ventas sin RUC. |
| LEG-03 | Definir responsabilidades de emisión de comprobantes. |
| LEG-04 | Validar condiciones contractuales con proveedores. |
| LEG-05 | Evaluar regulación de administración de fondos de terceros. |
| LEG-06 | Seleccionar solución de pagos compatible. |
| LEG-07 | Determinar obligaciones de información y registro financiero. |
| LEG-08 | Formalizar actividad económica de Mishi. |

Otros pendientes: servicios reales y autorización; política jurídica de datos, retención y biometría; tiempos de revisión administrativa distintos del plazo aprobado de subsanación; frecuencia de revalidación; cambio a sociedad distinta; edad clientes/colaboradores; detalles financieros. No autoriza contratación ni producción. No imponer tarifas por tiendas/empresas adicionales.
