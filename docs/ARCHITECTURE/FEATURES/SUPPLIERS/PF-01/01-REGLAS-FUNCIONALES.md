# PF-01 — Reglas funcionales consolidadas

**Estado:** diseño aprobado, con trazabilidad histórica parcial en las etapas 01–10.

## 1. Precedencia y registro de trazabilidad

Las reglas de las 19 etapas se leen con [DC-01 a DC-03](04-DECISIONES-COMPLEMENTARIAS.md) y [las precisiones finales](06-PRECISIONES-FINALES-PF-01.md). En referencias cruzadas, «etapa 09 / LEG» identifica perfil legal y «lanzamiento / LEG» identifica las dependencias del anexo 06.

| Etapa | Identificadores originales | Disponibilidad en este paquete |
|---|---|---|
| 01 Identidad y arquitectura de cuentas | IDN-01–30 | Resumen por grupo; tabla individual pendiente de cotejo |
| 02 Métodos de registro | MET-01–18 | Resumen por grupo; tabla individual pendiente de cotejo |
| 03 Datos y formulario | DAT-01–18 | Resumen por grupo; tabla individual pendiente de cotejo |
| 04 Verificación de cuenta | VER-01–22 | Resumen por grupo; parámetros recuperados |
| 05 Ciclo de vida | CVC-01–40 | Resumen por grupo |
| 06 Recuperación | REC-01–28 | Resumen por grupo; plazos recuperados |
| 07 Consentimiento y privacidad | PRV-01–25 | Resumen por grupo |
| 08 Inicio de incorporación | INC-01–31 | Resumen por grupo |
| 09 Perfil legal | LEG-01–31 | Resumen por grupo |
| 10 Información personal y empresarial | INF-01–23 | Correspondencia reconstruida a partir de resumen previo; cotejar texto original |
| 11 Verificación | VNB-01–40 | Reglas recuperadas por ID; 31–40 complementarias |
| 12 Revisión excepcional | REV-01–34 | Reglas recuperadas por ID y ajustadas por precedencia |
| 13 Constitución | CST-01–24 | Reglas recuperadas por ID |
| 14 Primera tienda | TND-01–37 | Reglas recuperadas por ID y precisiones |
| 15 Configuración inicial | CFI-01–24 | Reglas recuperadas por ID |
| 16 Habilitación | HCO-01–24 | Reglas recuperadas por ID |
| 17 Integración | IPR-01–33 | Reglas recuperadas por ID |
| 18 Matriz | MAC-01–18 | Reglas recuperadas por ID; CPA-01–86 en documento 02 |
| 19 Consolidación | CON-01–16 | Reglas recuperadas por ID |

**Límite de fuente:** los resúmenes históricos recuperados no incluyen la totalidad de los enunciados exactos de IDN, MET, DAT, VER, CVC, REC, PRV, INC y LEG. No se asignan IDs individuales por conjetura. Codex deberá recuperar las tablas originales si están disponibles en el repositorio o en fuentes entregadas por el usuario; si no, registrar el faltante de trazabilidad y no afirmar equivalencia literal completa.

### 1.1 Resoluciones de precedencia

| Tema anterior | Regla vigente |
|---|---|
| Revisión manual general | El alta válida es automática. Después del alta se revisan evidencias ordinarias y los conflictos se derivan a revisión excepcional. |
| Requisitos completos de empresa/verificación antes del alta | INF/VNB se aplican progresivamente; pedir solo requisitos esenciales de alta y diferir lo demás. DNI/CE obligatorio en alta de proveedor. |
| Aprobación administrativa previa a crear proveedor | CST: alta automática después de validaciones básicas. Una aprobación excepcional puede resolver un conflicto bloqueante; no es una aprobación general obligatoria. |
| Acceso al dashboard tras resolución manual | Acceso tras constitución válida, recursos iniciales y permisos, aunque la habilitación comercial esté pendiente. |
| Modalidades de toda la tienda | TND-31–37: minorista por defecto y mayorista voluntaria por producto. |
| Rubro como restricción de categorías | TND-27–30: descriptivo; múltiples categorías permitidas. |
| Cobros de empresas/tiendas adicionales | Política económica diferida; no definir tarifa, gratuidad, exenciones ni obligación concreta. |
| Cuenta única como tipo excluyente o colaborador impedido de tener negocio | Los contextos son compatibles; un colaborador puede registrar su propio negocio sin perder otras relaciones. |

## 2. Etapas 01–09 — reglas recuperadas por grupo

### 01 — Identidad y arquitectura de cuentas (IDN-01–30)

- Una identidad personal centralizada para Tienda y Seller. El origen del registro puede servir a analítica, no para separar identidades.
- Cliente, propietario y colaborador son contextos compatibles, no un único tipo de cuenta excluyente. Una persona puede colaborar con varios proveedores y registrar su propio negocio. No se mezclan permisos ni información.
- Cuenta, perfiles, relaciones y entidades comerciales tienen ciclos de vida independientes. Aplicar restricciones del mínimo alcance necesario, con restricciones globales justificadas de seguridad cuando corresponda. Conservar estados propios e historial, calcular condiciones efectivas.
- Credenciales y métodos de acceso centralizados. Comprobar permisos y contexto persistidos en servidor; auditoría. La creación de cuenta no constituye negocio ni tienda.
- Estructura conceptual de usuario, perfil cliente, proveedor y relaciones de propietario/colaborador; no prescribe modelos ni enums finales.

### 02 — Métodos de registro (MET-01–18)

- V1 admite Google, correo electrónico y número telefónico. Para teléfono el usuario elige SMS o WhatsApp.
- Los métodos pueden vincularse a una identidad existente previa comprobación segura de control. No fusionar cuentas solo por coincidencia de correo o datos declarados. Evitar duplicación y secuestro de cuenta.
- Aplicar controles de abuso, verificación y recuperación; el servicio tecnológico definitivo queda pendiente. No imponer otro método no aprobado.

### 03 — Datos y formulario (DAT-01–18)

- Nombres y apellidos; un método de acceso verificado, correo cuando se usa correo y teléfono cuando se usa teléfono; reutilizar datos de Google y permitir confirmarlos. Foto opcional.
- No pedir DNI/CE, dirección o información empresarial en el registro básico. Términos obligatorios; marketing opcional. Datos progresivos según contexto.
- Para habilitación comercial del proveedor se requerirán correo y teléfono verificados y comprobación de identidad legal, además de condiciones aplicables; no son todos requisitos del registro básico.

### 04 — Verificación de cuenta (VER-01–22)

- V1 sin contraseña para el registro: Google, OTP por correo o OTP por teléfono (SMS/WhatsApp a elección). Separar prueba de control del medio, vinculación de métodos e identidad legal.
- Parámetros iniciales configurables aprobados: OTP numérico de 6 dígitos, vigencia 5 minutos, máximo 5 intentos incorrectos por ciclo, intervalo de reenvío de 60 segundos y máximo 5 envíos por hora por destinatario, junto a controles de abuso.
- Código de un solo uso; generar uno nuevo invalida el anterior. Reenviar no reinicia los controles de abuso. Un error de código no suspende automáticamente toda la cuenta.
- Validar unicidad y concurrencia; evitar exposición de códigos en registros y auditoría. No considerar un medio declarado como verificado.

### 05 — Ciclo de vida (CVC-01–40)

- Cuenta completada y verificada: ACTIVE. Estados conceptuales adicionales: INACTIVE (voluntaria), SUSPENDED (plataforma), CLOSURE_PENDING y CLOSED. El cierre evalúa obligaciones, conserva historial conforme a políticas y no equivale a borrado indiscriminado.
- La desactivación voluntaria se gestiona en perfil de usuario. La suspensión de colaborador se gestiona mediante panel administrativo autorizado; el proveedor administra accesos de sus colaboradores según permisos.
- Restringir sesiones y operaciones según alcance; no modificar automáticamente estados de perfiles, empresas o relaciones ajenas. Reactivación controlada.
- Reincorporar colaborador con la misma identidad, recuperar su historial, no reinstaurar privilegios anteriores automáticamente. Tras una terminación, nuevo período de relación; acceso al historial sujeto a autorización. Gestión completa en dominio independiente.

### 06 — Recuperación (REC-01–28)

- Registro temporal no verificado: 24 horas configurables. Borrador de incorporación comercial: 90 días renovables y configurables. No crear registros solo por abrir la pantalla.
- Guardado híbrido (automático y manual cuando corresponda); recuperar borrador autenticado entre dispositivos; evitar duplicados y conservar la cuenta ya constituida si abandona la incorporación.
- La identidad básica puede completarse entre Tienda y Seller tras comprobar control del método; cuenta existente se reutiliza. Formularios, borradores y procesos específicos de cada aplicación conservan sus responsabilidades. La incorporación comercial se completa en Seller; no crear proveedor por guardar un borrador.

### 07 — Consentimiento y privacidad (PRV-01–25)

- Aceptación de condiciones obligatorias e información de privacidad según contexto; marketing opcional, granular por app, finalidad y canal, deshabilitado por defecto.
- Revocación desde perfil; registrar versión, fecha y trazabilidad. Comunicaciones operativas y de seguridad necesarias independientes de marketing.
- Minimización, aislamiento por proveedor, acceso a datos sensibles según permisos y finalidad; conservación justificada y revisión legal posterior. No exponer documentación personal al público ni a colaboradores ordinarios.

### 08 — Inicio de incorporación (INC-01–31)

- Inicio voluntario autenticado con cuenta activa y al menos un método verificado; crear/recuperar DRAFT. Reutilizar cuenta Tienda o Seller. Correo y teléfono verificados y comprobación legal corresponden a habilitación, no a la mera creación del borrador.
- Una sola empresa durante la incorporación inicial. Empresas adicionales desde dashboard con incorporación independiente, reutilización personal compatible, estados, permisos e información financiera separados. Evitar duplicar la misma entidad legal. Cambiar entre empresas autorizadas sin exigir otra cuenta.
- Crear otra tienda no equivale a crear otro proveedor. Suspensión de un contexto no impide otro salvo restricción aplicable. La política de cobro para empresas adicionales queda diferida, según corrección posterior.

### 09 — Perfil legal (LEG-01–31)

- Perfiles: persona natural sin RUC, persona natural con RUC, persona jurídica. Permitir registrar sin RUC, sin prejuzgar autorización tributaria de venta.
- Persona natural sin RUC: máximo un proveedor propio mientras conserve ese perfil. Puede ser cliente o colaborador de otros. Las empresas adicionales independientes requieren cumplir sus requisitos, incluida representación y verificación correspondiente.
- Formalización desde dashboard mediante solicitud controlada de RUC de la misma persona natural: verificar correspondencia, validez y unicidad; conservar identificador, tiendas, historial y operaciones. No aplicar retroactivamente cambios a operaciones anteriores. Mientras esté pendiente o rechazada, conservar perfil vigente salvo restricciones justificadas; corregir/reintentar.
- Cambio a otra identidad jurídica o transferencia de titularidad requiere procedimiento específico; no es edición ordinaria ni formalización automática. No duplicar proveedor por RUC ni conceder acceso por conocerlo. Política de cobros fuera del alcance.

## 3. Etapa 10 — Información personal y empresarial (INF-01–23)

Correspondencia reconstruida del resumen histórico; verificar enunciados exactos antes de dar por cerrada la trazabilidad.

| ID | Regla consolidada |
|---|---|
| INF-01 | Separar información personal y empresarial. |
| INF-02 | Reutilizar la cuenta existente. |
| INF-03 | Evitar duplicación de datos. |
| INF-04 | Solicitar información adicional necesaria, progresivamente. |
| INF-05 | Adaptar formulario al perfil legal. |
| INF-06 | Adaptar requisitos al país. |
| INF-07 | Separar contactos personales y comerciales. |
| INF-08 | Permitir reutilizar contactos cuando corresponda. |
| INF-09 | Cambios personales no modifican automáticamente contactos comerciales independientes. |
| INF-10 | Diferenciar direcciones personal, comercial y fiscal. |
| INF-11 | Seleccionar una actividad inicial. |
| INF-12 | La actividad determina el tipo de la primera tienda. |
| INF-13 | Actividad no equivale a modalidades mayorista/minorista. |
| INF-14 | Empresas adicionales reutilizan verificaciones personales compatibles. |
| INF-15 | Información empresarial independiente por proveedor. |
| INF-16 | Permitir borrador incompleto. |
| INF-17 | Validar integralmente requisitos obligatorios de envío. |
| INF-18 | Reevaluar verificaciones dependientes al editar. |
| INF-19 | Proteger datos sensibles mediante permisos y privacidad. |
| INF-20 | No solicitar anticipadamente datos de procesos posteriores. |
| INF-21 | Proteger identificadores legales aprobados de edición ordinaria. |
| INF-22 | Registrar auditoría. |
| INF-23 | Comprobar en servidor. |

**Precisión posterior:** en Perú, alta comercial solicita DNI/CE, nombres reutilizados, perfil legal, RUC cuando corresponda, nombre del negocio, actividad inicial, rubro, nombre de primera tienda y condiciones comerciales. Otros datos —domicilios, nacionalidad, nacimiento, documentación y representación adicional, contactos comerciales— se recaban cuando resulten necesarios según perfil y verificación; no imponerlos todos como bloqueo inicial. Correo y teléfono verificados antes de habilitación comercial, no necesariamente para constituir el proveedor. No pedir logo, datos financieros, envío ni colaboradores como requisito de alta.

## 4. Etapa 11 — Verificación de identidad y negocio

Las verificaciones de cuenta, documento, edad, titularidad, tributación y representación son independientes. Estados conceptuales: NOT_REQUIRED, PENDING, IN_PROGRESS, UNDER_REVIEW, OBSERVED, VERIFIED, REJECTED, EXPIRED, INVALIDATED. Un fallo externo conserva el borrador si la edad sigue sin comprobar y permite evaluar preparación privada si la edad ya está acreditada. Vigencias específicas pendientes.

| ID | Regla vigente |
|---|---|
| VNB-01 | Diferenciar la verificación de cuenta, personal, empresarial, tributaria y de representación. |
| VNB-02 | Cada verificación tendrá su propio estado e historial. |
| VNB-03 | Requisitos según perfil legal y país de operación. |
| VNB-04 | Distinguir requisitos no aplicables de verificaciones rechazadas. |
| VNB-05 | Verificar identidad no concede automáticamente permisos comerciales. |
| VNB-06 | Verificar empresa no implica por sí sola habilitación operativa. |
| VNB-07 | Modelo híbrido automático y manual. |
| VNB-08 | Diferentes mecanismos de comprobación de identidad. |
| VNB-09 | Fuentes autorizadas y evidencias compatibles. |
| VNB-10 | Documentación sensible únicamente cuando sea necesaria. |
| VNB-11 | Casos ambiguos a revisión manual. |
| VNB-12 | Falla técnica no constituye rechazo definitivo. |
| VNB-13 | Evitar duplicaciones de identidad personal y empresarial. |
| VNB-14 | Comprobar representación cuando corresponda. |
| VNB-15 | Reutilizar verificaciones personales vigentes y compatibles. |
| VNB-16 | Verificar independientemente cada empresa adicional. |
| VNB-17 | Verificar nuevo RUC desde dashboard en formalización. |
| VNB-18 | Formalización no crea otro proveedor. |
| VNB-19 | Conservar perfil vigente mientras se evalúa actualización. |
| VNB-20 | Invalidación selectiva de verificaciones afectadas. |
| VNB-21 | Políticas de vigencia y reverificación. |
| VNB-22 | Proteger documentos y evidencias. |
| VNB-23 | Restringir acceso según permisos y finalidad. |
| VNB-24 | Trazabilidad de resultados, evidencias y responsables. |
| VNB-25 | Corregir información observada y solicitar nuevas comprobaciones. |
| VNB-26 | Rechazo empresarial no suspende automáticamente otros contextos. |
| VNB-27 | Proteger identificadores legales aprobados. |
| VNB-28 | Coincidencia de identidad no concede acceso automáticamente. |
| VNB-29 | Comprobar requisitos vigentes del trámite antes de resolver; no exigir todas las verificaciones comerciales para constituir proveedor. |
| VNB-30 | Independencia de proveedores tecnológicos. |
| VNB-31 | DNI o Carné de Extranjería obligatorio en registro de proveedor en Perú. |
| VNB-32 | No exigir esos documentos para registro básico de cuenta. |
| VNB-33 | Priorizar fuentes oficiales y autorizadas. |
| VNB-34 | Priorizar servicios gratuitos compatibles. |
| VNB-35 | Distinguir documento declarado, validado y titularidad comprobada. |
| VNB-36 | Evitar duplicación de identidad mediante documentos. |
| VNB-37 | Reutilizar identidad verificada en empresas adicionales. |
| VNB-38 | No mostrar públicamente números de documentos personales. |
| VNB-39 | Ambas caras del documento y selfie para revisión manual posterior al alta, salvo evidencia autorizada equivalente. Biometría automatizada futura. |
| VNB-40 | Verificación pendiente no impide preparar negocio, pero puede restringir exposición y operaciones. |

## 5. Etapa 12 — Revisión y resolución excepcional

**Cambio aprobado:** el alta ordinaria no espera aprobación administrativa general. Conservar revisión, observaciones, subsanación, versionado, notificaciones y resolución para incidencias que lo requieran. Estados conceptuales de solicitud: DRAFT, SUBMITTED, UNDER_REVIEW, OBSERVED, APPROVED, REJECTED, CANCELLED, EXPIRED. No se obliga a recorrer una revisión manual ni se impone persistir todos los estados en el alta automática. El estado de una solicitud no es el de cuenta, proveedor o verificación.

En el flujo excepcional, conservar versión enviada; limitar edición durante revisión y habilitar las secciones observadas y dependencias para subsanar. Reenviar crea versión nueva; la evidencia no afectada se reutiliza. Resolver con motivo, responsable y versión, evitar decisiones simultáneas contradictorias. Rechazo no es observación: termina la solicitud; reconsideración o nueva solicitud según motivo y políticas. Cancelación de trámites pendientes según condiciones; expiración según política. Enviar notificaciones de recepción, observación, subsanación, resolución y vencimiento cuando proceda. El seguimiento de un trámite bloqueante no concede acceso a un proveedor aún no constituido; si ya existe, una verificación pendiente no impide preparar el negocio salvo restricción justificada.

| ID | Regla consolidada |
|---|---|
| REV-01 | Confirmación explícita del solicitante. |
| REV-02 | Validar requisitos obligatorios de envío. |
| REV-03 | Evitar duplicados por reintentos o concurrencia. |
| REV-04 | Ciclo de vida independiente de solicitud cuando corresponda. |
| REV-05 | Conservar versión presentada. |
| REV-06 | Restringir edición ordinaria después del envío en revisión excepcional. |
| REV-07 | Cancelar solicitudes pendientes según condiciones aplicables. |
| REV-08 | Alta válida automática, verificación documental posterior al alta y revisión excepcional de conflictos. |
| REV-09 | **Sustituida:** revisión manual predeterminada deja de aplicar; alta automática válida. |
| REV-10 | Reglas explícitas para resoluciones automáticas; no aprobación manual general del alta. |
| REV-11 | Cola para la revisión documental posterior al alta y para los casos excepcionales. |
| REV-12 | Asignación y reasignación a revisores autorizados. |
| REV-13 | Separar permisos de revisión, aprobación y administración. |
| REV-14 | Evitar resoluciones contradictorias sobre misma versión. |
| REV-15 | Falla técnica no constituye rechazo definitivo. |
| REV-16 | Diferenciar observación y rechazo. |
| REV-17 | Observación identifica requisito y motivo. |
| REV-18 | Subsanar misma solicitud. |
| REV-19 | Editar secciones afectadas y dependencias. |
| REV-20 | Conservar versiones anteriores. |
| REV-21 | Reutilizar verificaciones válidas. |
| REV-22 | Reevaluar información modificada. |
| REV-23 | Para defectos corregibles en la entrega documental provisional rige la [subsanación única de cinco días](06-PRECISIONES-FINALES-PF-01.md#subsanación-de-la-evidencia-documental). |
| REV-24 | Resoluciones justificadas y auditables. |
| REV-25 | Reconsideración o nueva incorporación según motivo/políticas. |
| REV-26 | Rechazo no suspende automáticamente cuenta ni otros proveedores. |
| REV-27 | Resolución favorable de una excepción bloqueante permite continuar la constitución si corresponde; alta ordinaria automática. |
| REV-28 | Aprobación no concede todas las capacidades comerciales. |
| REV-29 | Seguimiento de trámites sin conceder acceso operativo a proveedor no constituido. |
| REV-30 | Notificar acontecimientos relevantes. |
| REV-31 | Proteger información y documentación. |
| REV-32 | Historial de asignaciones, revisiones y resoluciones. |
| REV-33 | Revalidar condiciones del trámite antes de resolver/constituir. |
| REV-34 | Evitar constitución duplicada por repetición de operación o resolución. |

## 6. Etapa 13 — Constitución del proveedor

| ID | Regla vigente |
|---|---|
| CST-01 | Constitución automática tras alta válida con mayoría de edad comprobada por el servidor. |
| CST-02 | Sin aprobación administrativa general. |
| CST-03 | Identidad del proveedor independiente de cuenta Mishi. |
| CST-04 | Reutilizar identidad personal existente. |
| CST-05 | Establecer relación administrativa inicial con usuario. |
| CST-06 | Permisos iniciales respetan capacidades autorizadas. |
| CST-07 | Proveedor comienza administrativamente activo. |
| CST-08 | Estado activo no implica habilitación comercial automática. |
| CST-09 | Conservar resultados de verificaciones disponibles. |
| CST-10 | Generar configuraciones iniciales necesarias. |
| CST-11 | No crear productos ni colaboradores ficticios. |
| CST-12 | Primera tienda según actividad comercial inicial. |
| CST-13 | Evitar proveedores duplicados. |
| CST-14 | Respetar límite de un proveedor propio para personas naturales sin RUC. |
| CST-15 | Empresas adicionales desde dashboard. |
| CST-16 | Constitución no afecta otros perfiles ni relaciones. |
| CST-17 | Conservar historial de incorporación. |
| CST-18 | Errores técnicos no generan registros inconsistentes. |
| CST-19 | Recuperar constitución interrumpida. |
| CST-20 | Repetición no genera proveedores duplicados. |
| CST-21 | Habilitación comercial independiente. |
| CST-22 | Sin acceso público al negocio antes de requisitos aplicables. |
| CST-23 | Formalización de misma persona natural conserva identidad del proveedor. |
| CST-24 | Comprobar restricciones en servidor. |

Si falla asignación de permisos o configuración obligatoria, no considerar completada la constitución. Si falla creación de tienda, recuperar sin duplicar proveedor. Coincidencia RUC/documento no concede acceso. El usuario puede recuperar el estado al volver a ingresar.

## 7. Etapa 14 — Primera tienda

| ID | Regla vigente |
|---|---|
| TND-01 | Incorporación inicial crea una única tienda. |
| TND-02 | Primera tienda se crea automáticamente durante incorporación. |
| TND-03 | Solicitar nombre antes de confirmar registro. |
| TND-04 | Actividad inicial determina tipo de tienda. |
| TND-05 | Rubro independiente del tipo. |
| TND-06 | Cada tienda pertenece a un único proveedor. |
| TND-07 | Proveedor puede administrar múltiples tiendas. |
| TND-08 | Cada tienda tiene un único StoreType. |
| TND-09 | Tipo no modificable mediante edición ordinaria. |
| TND-10 | Identificador interno único. |
| TND-11 | Nombre comercial independiente del identificador. |
| TND-12 | Generar automáticamente slug único. |
| TND-13 | Reutilizar información legal del proveedor. |
| TND-14 | Tienda puede tener información comercial propia. |
| TND-15 | Configuraciones no esenciales se completan posteriormente. |
| TND-16 | No crear productos ni servicios ficticios. |
| TND-17 | Tienda inicialmente administrativamente activa. |
| TND-18 | Tienda inicialmente sin exposición pública. |
| TND-19 | Habilitación comercial independiente del estado administrativo. |
| TND-20 | Exposición pública exige condiciones correspondientes. |
| TND-21 | Previsualización privada antes de publicación. |
| TND-22 | Minorista y mayorista independientes de StoreType; se configuran por producto, no como modalidad general de tienda (precisión posterior). |
| TND-23 | Tiendas adicionales desde dashboard. |
| TND-24 | Crear tienda no requiere otro proveedor. |
| TND-25 | Errores y reintentos no generan tiendas iniciales duplicadas. |
| TND-26 | Restricciones de habilitación se comprueban en servidor. |
| TND-27 | Rubro descriptivo y de clasificación. |
| TND-28 | Una tienda puede comercializar productos de múltiples categorías. |
| TND-29 | Rubro no restringe automáticamente categorías disponibles. |
| TND-30 | Rubros secundarios desde dashboard. |
| TND-31 | Modalidades minorista/mayorista se configuran por producto. |
| TND-32 | Minorista habilitada por defecto al crear producto. |
| TND-33 | Mayorista voluntaria. |
| TND-34 | Cada modalidad tiene configuraciones y reglas propias. |
| TND-35 | Ambas modalidades pueden coexistir en un producto. |
| TND-36 | No solicitar modalidad de venta en incorporación inicial. |
| TND-37 | Configuración mayorista respeta decisiones aprobadas de su dominio. |

Se permiten nombres comerciales coincidentes sujetos a reglas de identidad y slugs únicos. No se usa nombre visible como identificador interno. Continuidad de URLs tras cambios se define en gestión de tiendas. Rubros secundarios no son requisito para cada categoría nueva. La tienda hereda identidad legal y verificaciones compatibles del proveedor; contactos/direcciones comerciales pueden ser propios; identidad visual, nombre y tipo propios. No confundir actividad inicial con autorización para cualquier producto regulado.

## 8. Etapa 15 — Configuración comercial inicial

| ID | Regla vigente |
|---|---|
| CFI-01 | Acceso a dashboard sin completar toda configuración comercial. |
| CFI-02 | Generar valores predeterminados cuando corresponda. |
| CFI-03 | Configuración progresiva. |
| CFI-04 | Guía de configuración inicial en dashboard. |
| CFI-05 | Guía ocultable y recuperable. |
| CFI-06 | Progreso según condiciones reales del negocio. |
| CFI-07 | Diferenciar configuraciones obligatorias y opcionales. |
| CFI-08 | Cada configuración pertenece a su dominio responsable. |
| CFI-09 | Permitir herencia cuando corresponda. |
| CFI-10 | Permitir personalizaciones según reglas del dominio. |
| CFI-11 | Personalización no evade restricciones superiores. |
| CFI-12 | Cada tienda administra configuraciones independientes. |
| CFI-13 | Dashboard adaptado a tipo de tienda. |
| CFI-14 | Modalidades por producto. |
| CFI-15 | Minorista predeterminada, mayorista voluntaria. |
| CFI-16 | No crear productos, servicios, pedidos ni movimientos financieros ficticios. |
| CFI-17 | Guardar configuración incompleta si dominio lo admite. |
| CFI-18 | No habilitar operaciones que incumplan requisitos. |
| CFI-19 | Cambios reevaluarán dependencias. |
| CFI-20 | No modificar retroactivamente condiciones históricas. |
| CFI-21 | Configuraciones sensibles con permisos específicos. |
| CFI-22 | Restricciones validadas en servidor. |
| CFI-23 | Monetización independiente. |
| CFI-24 | Configuración inicial no publica tienda automáticamente. |

Valores regionales iniciales: PEN para Perú, zona horaria según país, idioma según preferencias; configurables según futuras reglas. Guía sugerida: negocio y tienda creados, identidad, personalización, primer producto, pagos, entrega, publicación. Los controles representan progreso real, no casillas manuales que habiliten operaciones. Logo y portada opcionales. No se requieren pagos ni entregas configurados para preparar catálogo. Herencia por proveedor/tienda/producto/variante solo cuando cada dominio la autorice; no duplicar políticas ni evadir restricciones. Las condiciones de pago y entrega definitivas se mantienen en sus dominios. Los ejemplos de servicios, agenda y reservas no constituyen compromisos de implementación inmediata.

## 9. Etapa 16 — Habilitación comercial y acceso operativo

| ID | Regla vigente |
|---|---|
| HCO-01 | Acceso administrativo independiente de habilitación comercial. |
| HCO-02 | Preparar negocio antes de habilitar ventas. |
| HCO-03 | Exposición pública exige requisitos correspondientes. |
| HCO-04 | Titularidad comprobada para habilitación ordinaria. DC-01 permite habilitación provisional limitada tras validación documental y cumplimiento de los demás requisitos. |
| HCO-05 | Requisitos adicionales según perfil legal y actividad. |
| HCO-06 | Priorizar verificaciones oficiales, autorizadas y gratuitas. |
| HCO-07 | Revisión excepcional de conflictos y revisión documental ordinaria posterior al alta en V1. |
| HCO-08 | Habilitación automática cuando reglas lo permitan. |
| HCO-09 | Consultar requisitos pendientes. |
| HCO-10 | Habilitación no publica automáticamente tiendas/productos. |
| HCO-11 | Publicación independiente del estado administrativo. |
| HCO-12 | Disponibilidad comercial independiente de publicación. |
| HCO-13 | Disponibilidad efectiva evalúa condiciones de entidades relacionadas. |
| HCO-14 | Catálogo compartido no concede habilitación comercial. |
| HCO-15 | Restricción comercial no modifica automáticamente estados dependientes. |
| HCO-16 | Restricciones pueden impedir nuevas ventas. |
| HCO-17 | Operaciones pendientes conservan mecanismos de gestión según reglas. |
| HCO-18 | Rehabilitación respeta condiciones y restricciones restantes. |
| HCO-19 | Restricciones no se propagan injustificadamente a otras empresas/perfiles. |
| HCO-20 | Comprobación en servidor. |
| HCO-21 | Habilitaciones y restricciones auditables. |
| HCO-22 | Pagos y retiros con requisitos propios. |
| HCO-23 | Antifraude avanzado en dominios correspondientes. |
| HCO-24 | Cobros y monetización fuera del alcance. |

La habilitación ordinaria y la provisional exigen cuenta autorizada, correo y teléfono verificados, requisitos legales, tributarios y de representación aplicables y aceptación de condiciones. La primera requiere titularidad comprobada y la segunda se rige por TIT. Publicación y compra dependen además de tienda, canal y oferta. Una restricción conserva estados propios, inventario y obligaciones previas. Retiros y liquidación siguen PFL y VSR.

## 10. Etapa 17 — Integración entre procesos

| ID | Regla vigente |
|---|---|
| IPR-01 | Responsabilidades diferenciadas por dominio. |
| IPR-02 | Respetar reglas aprobadas de dependencias. |
| IPR-03 | Identidad personal compartida entre contextos autorizados. |
| IPR-04 | Información y operaciones independientes por proveedor. |
| IPR-05 | Tiendas pertenecen al proveedor correspondiente. |
| IPR-06 | Comprobar contexto autorizado en servidor. |
| IPR-07 | Incorporación no sustituye reglas de otros dominios. |
| IPR-08 | Estado propio distinto de disponibilidad efectiva. |
| IPR-09 | Evaluar dependencias antes de autorizar operaciones. |
| IPR-10 | Evitar modificaciones masivas innecesarias de estados. |
| IPR-11 | Restricciones del mínimo alcance necesario. |
| IPR-12 | Restricciones de mayor alcance cuando justificadas. |
| IPR-13 | Reevaluar condiciones al recuperar habilitación. |
| IPR-14 | Conservar restricciones independientes en rehabilitación. |
| IPR-15 | Trazabilidad de causas que impiden una operación. |
| IPR-16 | Conservar creación y ciclo de vida de productos aprobados. |
| IPR-17 | Habilitación del proveedor no activa automáticamente productos. |
| IPR-18 | Activación del producto no implica publicación automática. |
| IPR-19 | Publicación no garantiza compra efectiva. |
| IPR-20 | Catálogo compartido no sustituye habilitación comercial. |
| IPR-21 | Modalidades conservan configuraciones por producto. |
| IPR-22 | Diferenciar nuevas ventas de obligaciones existentes. |
| IPR-23 | Preservar condiciones históricas de pedidos y pagos. |
| IPR-24 | Reutilizar verificaciones vigentes compatibles. |
| IPR-25 | Formalización del mismo titular conserva identidad del proveedor. |
| IPR-26 | Incorporación de otras empresas independiente. |
| IPR-27 | Tiendas adicionales no constituyen otro proveedor. |
| IPR-28 | Gestión de colaboradores como proceso independiente. |
| IPR-29 | Acontecimientos relevantes disponibles a procesos interesados. |
| IPR-30 | Evitar duplicar reglas entre módulos. |
| IPR-31 | Codex determina contratos y mecanismos técnicos de integración. |
| IPR-32 | Decisiones técnicas no modifican reglas aprobadas sin autorización. |
| IPR-33 | Monetización se integra cuando se defina su dominio. |

La activación de producto, catálogo compartido, publicación, modalidades y pedidos respetarán sus propias decisiones vigentes. No se exige un bus de eventos ni microservicios. Ver documento maestro para dependencias y alcances de restricciones.

## 11. Etapa 18 — Matriz de aceptación general

| ID | Regla vigente |
|---|---|
| MAC-01 | Cada proceso funcional tiene criterios verificables. |
| MAC-02 | Criterios relacionados con decisiones aprobadas. |
| MAC-03 | Datos sintéticos o autorizados. |
| MAC-04 | Comprobar operaciones permitidas y restringidas. |
| MAC-05 | Comprobar aislamiento entre proveedores y contextos. |
| MAC-06 | Comprobar integraciones. |
| MAC-07 | Comprobar errores, concurrencia, recuperación y duplicados. |
| MAC-08 | Verificar restricciones en servidor, no solo interfaz. |
| MAC-09 | Registrar resultados y evidencias. |
| MAC-10 | Prueba bloqueada no es aprobada. |
| MAC-11 | Exclusiones justificadas. |
| MAC-12 | Codex puede ampliar matriz. |
| MAC-13 | Codex determina herramientas y mecanismos de prueba. |
| MAC-14 | No modificar criterios aprobados sin autorización. |
| MAC-15 | Pruebas de regresión en dominios afectados. |
| MAC-16 | No declarar entrega completada si incumple criterios obligatorios de su alcance. |
| MAC-17 | Distinguir aprobación de diseño de aprobación de implementación. |
| MAC-18 | Trazabilidad decisiones, implementación y evidencias. |

Ver los 86 escenarios en `02-MATRIZ-DE-ACEPTACION.md`.

## 12. Etapa 19 — Consolidación final

| ID | Regla vigente |
|---|---|
| CON-01 | PF-01 referencia funcional de registro e incorporación. |
| CON-02 | Consolidar decisiones aprobadas. |
| CON-03 | Decisiones posteriores aprobadas prevalecen sobre anteriores incompatibles. |
| CON-04 | Eliminar contradicciones documentales sin alterar reglas vigentes. |
| CON-05 | Trazabilidad mediante identificadores originales. |
| CON-06 | Separar reglas funcionales de decisiones técnicas. |
| CON-07 | Evitar duplicación documental innecesaria. |
| CON-08 | Conservar 86 criterios de aceptación aprobados. |
| CON-09 | Documentar dependencias y pendientes. |
| CON-10 | No implementar anticipadamente otros dominios. |
| CON-11 | Adaptar documentación a estructura real del repositorio. |
| CON-12 | Codex tiene libertad de diseño e implementación técnica cuando sea autorizada. |
| CON-13 | Modificaciones funcionales requieren autorización. |
| CON-14 | Entregas integradas con plan de trabajo existente. |
| CON-15 | Distinguir cierre de diseño, documentación e implementación. |
| CON-16 | Metodología de referencia para futuros procesos. |

## 13. Condición de cierre de este documento

Los rangos de las etapas 01–10 conservan la limitación de trazabilidad indicada en la sección 1. Las reglas TIT, PFL, RVS, EDAD, SVF, RUC, PRI y VSR se conservan con su numeración original en los anexos enlazados.
