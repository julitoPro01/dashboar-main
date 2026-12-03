# PF-01 — Matriz general de aceptación

**Aprobada:** 1 de diciembre de 2026 · etapa 18.
**Cobertura:** 86 escenarios, 9 grupos; estado inicial PENDING para todos. No se han ejecutado pruebas de PF-01 en esta entrega. Los escenarios son los aprobados en el hilo, con su resultado esperado; los ajustes de redacción no cambian las reglas de negocio.

## 1. Datos de prueba

Juan: usuario nuevo. María: cliente existente de Tienda. Carlos: colaborador de múltiples proveedores. Ana: propietaria de múltiples empresas. Revisor y administrador autorizados. Negocios ficticios: Luna Moda (persona natural sin RUC), Tecnología Sol (persona natural con RUC), Grupo Andino S.A.C. y Comercial Norte S.A.C. (personas jurídicas). Usar identidades y registros sintéticos o de entornos autorizados.

## 2. Escenarios aprobados

### A — Identidad y registro de usuario (etapas 01–03)

| ID | Escenario | Resultado esperado |
|---|---|---|
| CPA-01 | Juan se registra mediante Google. | Se crea una identidad Mishi única. |
| CPA-02 | Juan se registra mediante correo electrónico. | Puede completar el registro mediante su verificación. |
| CPA-03 | Juan se registra mediante teléfono. | Puede elegir recibir el código por SMS o WhatsApp. |
| CPA-04 | María ingresa a Seller con su cuenta de Tienda. | Reutiliza su identidad sin crear otra cuenta. |
| CPA-05 | Usuario registrado en Seller ingresa a Tienda. | Utiliza la misma identidad personal. |
| CPA-06 | Usuario vincula otro método de acceso. | Conserva su identidad después de comprobar el control del nuevo método. |
| CPA-07 | Carlos colabora con diferentes proveedores. | Utiliza una sola cuenta con relaciones independientes. |
| CPA-08 | Usuario completa únicamente el registro personal. | No se crea automáticamente un proveedor ni una tienda. |

### B — Verificación y ciclo de vida (etapas 04–05)

| ID | Escenario | Resultado esperado |
|---|---|---|
| CPA-09 | Usuario introduce un código válido. | Se completa la verificación correspondiente. |
| CPA-10 | Usuario introduce un código vencido. | El código es rechazado. |
| CPA-11 | Usuario reutiliza un código consumido. | La operación es rechazada. |
| CPA-12 | Usuario supera los intentos permitidos. | Se aplican los controles de seguridad correspondientes. |
| CPA-13 | Usuario solicita otro código. | Se invalida el código anterior sin eliminar los controles de abuso. |
| CPA-14 | Usuario desactiva voluntariamente su cuenta. | Se restringe su acceso conforme al procedimiento aprobado. |
| CPA-15 | Se suspende únicamente el perfil de cliente. | Los demás contextos no se suspenden automáticamente. |
| CPA-16 | Se suspende a Carlos como colaborador de un proveedor. | Conserva sus demás relaciones autorizadas. |
| CPA-17 | Carlos es reincorporado como colaborador. | Se conserva su historial y se evalúan sus nuevos permisos. |
| CPA-18 | Mishi suspende globalmente una cuenta por seguridad. | Se restringe el acceso personal a los contextos afectados. |

### C — Recuperación, consentimiento y privacidad (etapas 06–07)

| ID | Escenario | Resultado esperado |
|---|---|---|
| CPA-19 | Usuario abandona un registro incompleto. | Puede recuperarlo mientras permanezca vigente. |
| CPA-20 | Usuario abandona la incorporación comercial después de crear su cuenta. | Conserva su cuenta Mishi. |
| CPA-21 | Usuario continúa su incorporación desde otro dispositivo. | Recupera su borrador después de autenticarse. |
| CPA-22 | Usuario deja vencer su borrador. | Se aplica la política de vencimiento correspondiente. |
| CPA-23 | Usuario no acepta los términos obligatorios. | No completa el registro correspondiente. |
| CPA-24 | Usuario rechaza las comunicaciones publicitarias. | Puede continuar con el registro. |
| CPA-25 | Usuario revoca su consentimiento publicitario. | Se actualizan sus preferencias sin impedir comunicaciones operativas necesarias. |
| CPA-26 | Usuario no autorizado intenta consultar documentos personales. | Se rechaza el acceso. |

### D — Incorporación comercial y perfil legal (etapas 08–10)

| ID | Escenario | Resultado esperado |
|---|---|---|
| CPA-27 | María inicia su incorporación desde una cuenta existente. | Se reutilizan sus datos personales compatibles. |
| CPA-28 | Usuario selecciona persona natural sin RUC. | Puede completar el alta y preparar el negocio. Las ventas reales exigen validar el modelo legal y el cobro centralizado mediante Mishi. |
| CPA-29 | Usuario selecciona persona natural con RUC. | Se solicitan los datos tributarios correspondientes. |
| CPA-30 | Usuario selecciona persona jurídica. | Se solicitan los datos empresariales y de representación aplicables. |
| CPA-31 | Persona sin RUC intenta registrar otro proveedor propio. | Se impide la incorporación adicional. |
| CPA-32 | Persona sin RUC formaliza su negocio. | Conserva proveedor, tiendas e historial comercial y financiero. Se evalúan por separado los nuevos medios de cobro. |
| CPA-33 | Ana registra una empresa adicional. | Se realiza una incorporación independiente desde su dashboard. |
| CPA-34 | Ana intenta registrar una empresa ya existente. | No se genera un proveedor duplicado ni se concede acceso automáticamente. |
| CPA-35 | Usuario cambia sus datos personales de contacto. | No se modifican automáticamente los contactos comerciales independientes. |
| CPA-36 | Usuario selecciona una actividad comercial inicial. | Se determina el tipo de su primera tienda. |

Las condiciones económicas de empresas adicionales quedan fuera del alcance.

### E — Verificación y resolución excepcional (etapas 11–12)

| ID | Escenario | Resultado esperado |
|---|---|---|
| CPA-37 | Usuario registra únicamente una cuenta Mishi. | No se exige DNI ni Carné de Extranjería. |
| CPA-38 | Usuario inicia su registro como proveedor. | Se exige DNI o CE y el servidor comprueba la mayoría de edad antes de constituir proveedor y primera tienda. |
| CPA-39 | Existe una fuente oficial, autorizada y gratuita. | Se prioriza la fuente oficial gratuita autorizada. La concesión provisional requiere una validación documental satisfactoria. |
| CPA-40 | El documento coincide con un registro oficial. | Se registra la coincidencia documental. Con los demás requisitos cumplidos permite evaluar la provisionalidad de 30 días; la titularidad sigue pendiente. |
| CPA-41 | El servicio externo no está disponible. | Se mantienen los resultados vigentes compatibles sin conceder una nueva provisionalidad. Si la edad sigue sin comprobar, se conserva el borrador. |
| CPA-42 | Se detecta un conflicto de identidad. | Se impide la operación afectada y se deriva a resolución excepcional. |
| CPA-43 | Usuario ya tiene identidad verificada y vigente. | Se reutiliza la verificación compatible. |
| CPA-44 | Usuario modifica información previamente verificada. | Se reevaluan únicamente las verificaciones afectadas. |
| CPA-45 | Usuario completa un registro válido sin incidencias. | Se completa el alta sin esperar revisión administrativa general. Corresponde la revisión documental posterior o su equivalente autorizado. |
| CPA-46 | Se detecta una inconsistencia corregible durante una revisión excepcional. | Se permite corregir la sección observada. Para documentación provisional entregada completa a tiempo se aplica el único plazo de 5 días sin reiniciar los 30 días. |

### F — Constitución y primera tienda (etapas 13–14)

| ID | Escenario | Resultado esperado |
|---|---|---|
| CPA-47 | Usuario confirma un registro comercial válido. | Con mayoría de edad comprobada en servidor y requisitos básicos satisfechos, se constituye automáticamente el proveedor. |
| CPA-48 | Usuario confirma dos veces su registro. | Se crea un único proveedor y una única tienda inicial. |
| CPA-49 | Ocurre un error durante la constitución. | El proceso permanece recuperable, sin registros inconsistentes. |
| CPA-50 | Usuario selecciona la actividad Productos. | Se crea una tienda de productos. |
| CPA-51 | Usuario selecciona la actividad Servicios. | Se crea una tienda de servicios. |
| CPA-52 | Dos tiendas utilizan el mismo nombre comercial. | Conservan identificadores y URLs únicos. |
| CPA-53 | Proveedor intenta modificar ordinariamente el tipo de tienda. | La operación es rechazada. |
| CPA-54 | Proveedor crea otra tienda. | No se constituye otro proveedor. |
| CPA-55 | Tienda de ropa registra productos tecnológicos. | El rubro inicial no impide utilizar otras categorías permitidas. |
| CPA-56 | Proveedor recién constituido accede al dashboard. | Encuentra su primera tienda sin productos ni operaciones ficticias. |

### G — Configuración comercial inicial (etapa 15)

| ID | Escenario | Resultado esperado |
|---|---|---|
| CPA-57 | Proveedor ingresa por primera vez al dashboard. | Encuentra su guía de configuración inicial. |
| CPA-58 | Proveedor oculta la guía. | Puede continuar utilizando las funcionalidades autorizadas. |
| CPA-59 | Proveedor todavía no configura métodos de pago. | Puede preparar su catálogo. |
| CPA-60 | Proveedor no tiene logotipo ni portada. | Puede continuar administrando su tienda. |
| CPA-61 | Proveedor administra múltiples tiendas. | Puede establecer configuraciones independientes. |
| CPA-62 | Proveedor registra un producto nuevo. | La modalidad minorista está habilitada por defecto. |
| CPA-63 | Proveedor habilita la modalidad mayorista. | Dispone de sus propias configuraciones comerciales. |
| CPA-64 | Producto utiliza una política heredada. | Aplica la configuración superior correspondiente. |
| CPA-65 | Producto intenta evadir una restricción superior mediante una personalización. | La operación es rechazada. |
| CPA-66 | Proveedor modifica una política comercial. | No altera retroactivamente las condiciones de operaciones históricas. |

### H — Habilitación comercial (etapa 16)

| ID | Escenario | Resultado esperado |
|---|---|---|
| CPA-67 | Proveedor tiene verificaciones comerciales pendientes. | Puede preparar su negocio en privado. Solo con provisionalidad vigente y requisitos aplicables satisfechos puede publicar y vender con restricciones. |
| CPA-68 | Proveedor no habilitado intenta publicar su tienda. | El servidor rechaza la publicación si carece de habilitación ordinaria o provisional válida. |
| CPA-69 | Proveedor cumple todos los requisitos aplicables. | Puede obtener la habilitación aplicable. La ordinaria exige titularidad comprobada; la provisional requiere validación documental y los controles de DC-01. |
| CPA-70 | Proveedor obtiene la habilitación comercial. | Tanto con habilitación provisional como ordinaria, publicar la tienda o producto requiere una acción explícita según canal. |
| CPA-71 | Proveedor pierde su habilitación comercial. | Ante pérdida o vencimiento se restringen las operaciones afectadas, preservando la gestión de obligaciones anteriores. |
| CPA-72 | Proveedor restringido conserva productos activos. | Conserva los estados administrativos propios de los productos y se restringe su disponibilidad comercial efectiva. |
| CPA-73 | Proveedor recupera su habilitación. | Se reevalúan los demás requisitos antes de admitir nuevas ventas. |
| CPA-74 | Proveedor intenta recibir pagos sin cumplir requisitos financieros. | Se rechaza el cobro incompatible. Sin RUC solo se contempla cobro mediante Mishi; durante provisionalidad se bloquea todo adelanto directo. Los retiros tienen requisitos propios. |
| CPA-75 | Proveedor restringido tiene pedidos pendientes. | Conserva acceso autorizado para cumplir pedidos y gestionar sus fondos legítimos según las restricciones financieras vigentes. |
| CPA-76 | Una empresa de Ana recibe una restricción comercial. | Una restricción de empresa afecta solo a esa empresa. Si vence la provisionalidad de una identidad, se restringen las tiendas que dependan de esa identidad. |

### I — Integración (etapa 17)

| ID | Escenario | Resultado esperado |
|---|---|---|
| CPA-77 | Proveedor recién incorporado registra un producto base. | El producto comienza en DRAFT. |
| CPA-78 | Proveedor activa administrativamente un producto. | La activación no implica publicación automática. |
| CPA-79 | Producto está activo, pero su tienda no está publicada. | No se ofrece públicamente cuando depende de esa tienda. |
| CPA-80 | Producto publicado tiene una variante inactiva. | La variante no está disponible para comprar. |
| CPA-81 | Variante con inventario controlado agota su stock. | No admite nuevas compras cuando las reglas de inventario lo impidan. |
| CPA-82 | Proveedor vincula un producto al catálogo compartido. | La vinculación no concede autorización comercial. |
| CPA-83 | Usuario cambia entre empresas autorizadas. | Se mantiene el aislamiento de información y operaciones. |
| CPA-84 | Colaborador intenta acceder a otro proveedor sin autorización. | El servidor rechaza el acceso. |
| CPA-85 | Se recupera una habilitación superior, pero permanece una restricción inferior. | La operación continúa restringida. |
| CPA-86 | Usuario intenta evadir una restricción desde una petición directa al servidor. | El servidor rechaza la operación. |

## 3. Resumen de cobertura

| Grupo | Escenarios | Pendientes iniciales |
|---|---:|---:|
| A | 8 | 8 |
| B | 10 | 10 |
| C | 8 | 8 |
| D | 10 | 10 |
| E | 10 | 10 |
| F | 10 | 10 |
| G | 10 | 10 |
| H | 10 | 10 |
| I | 10 | 10 |
| **Total** | **86** | **86** |

## 4. Método y evidencia

| Estado de prueba | Significado |
|---|---|
| PENDING | Pendiente de comprobación. |
| PASS | Resultado esperado demostrado. |
| FAIL | Resultado real incumple regla. |
| BLOCKED | Dependencia impide ejecución; no equivale a PASS. |
| NOT_APPLICABLE | No corresponde a alcance concreto, con justificación. No elimina criterio del proyecto. |

Para cada escenario, Codex registrará identificador, decisiones relacionadas, archivos/contratos implementados, condiciones iniciales, resultado esperado y obtenido, evidencia reproducible (automatizada, registros o comprobación manual), estado y observaciones. Se comprobarán permisos y restricciones en servidor, concurrencia, transacciones, recuperación, seguridad y regresión. Se podrán ampliar pruebas sin alterar los 86 escenarios originales ni sus resultados sin autorización. Las dependencias futuras se documentarán como PENDING o BLOCKED, no se resolverán simulando un PASS real. Una entrega no se cierra si incumple criterios obligatorios de su alcance.

Plantilla de seguimiento (sin resultados de ejecución):

| ID | Decisiones | Entrega | Evidencia | Estado | Observaciones |
|---|---|---|---|---|---|
| CPA-xx | IDs originales comprobados | Exx | Ruta de prueba / informe | PENDING | Dependencias o resultado |

Las reglas MAC-01–18 se encuentran en `01-REGLAS-FUNCIONALES.md`. Las dependencias abiertas se mantienen en `03-DEPENDENCIAS-Y-PENDIENTES.md`.

### Variantes aprobadas para edad y subsanación

| CPA de referencia | Caso | Resultado esperado |
|---|---|---|
| 38, 47 | Cumple 18 años hoy; una fuente autorizada aporta fecha comprobada o confirma «18 años cumplidos» para su DNI/CE. | Elegible por edad en ambas vías. El indicador basta aunque la fuente omita la fecha. |
| 38, 47 | El titular o representante aún tiene 17 años. | Conservar cuenta y borrador; puede retomar al cumplir 18. |
| 41, 47 | La fuente devuelve solo nombres o falla y ninguna otra prueba admitida acredita la edad. | Conservar borrador sin constituir proveedor ni primera tienda. |
| 47, 86 | Petición directa de alta o habilitación con edad únicamente declarada. | El servidor bloquea la operación; no comienza el plazo provisional. |
| 46, 71 | Ambas caras y selfie el día 29; observación del reverso borroso el día 32; corrección el día 35. | Se conserva provisionalidad durante la espera y revisión. La fecha límite se calcula desde la observación; cualquier restricción por riesgo requiere fundamento independiente. |
| 46, 71 | Observación temprana con más de cinco días hasta el vencimiento original. | Rige el vencimiento original. Otra carga no concede un segundo plazo. |
| 46, 71 | Falta una foto requerida al vencer el plazo original, o vence la subsanación sin corrección suficiente. | Pausar exposición y ventas nuevas; conservar dashboard y gestión de pedidos aceptados. |

La [ampliación propuesta](05-AJUSTES-MATRIZ-DE-ACEPTACION.md) y la [reconciliación](07-COBERTURA-Y-RECONCILIACION-CPA.md) conservan sus estados independientes de la ejecución.
