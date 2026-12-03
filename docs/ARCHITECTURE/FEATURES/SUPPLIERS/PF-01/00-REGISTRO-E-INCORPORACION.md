# PF-01 — Registro e incorporación de Mishi

**Versión:** consolidación local del diseño PF-01
**Fecha de aprobación del diseño:** 1 de diciembre de 2026
**Estado:** diseño de 19 etapas aprobado. Integración documental local. Implementación y pruebas del flujo completo pendientes.
**Alcance:** Mishi Tienda, Mishi Seller y administración de Mishi.

## 1. Propósito y autoridad

Definir el recorrido desde la creación de una identidad personal hasta la habilitación comercial de un proveedor. Permitir una incorporación sencilla, sin revisión manual general, evitando que un negocio sin las verificaciones necesarias pueda captar compradores o vender públicamente.

Este paquete traslada las decisiones del hilo de diseño PF-01 al repositorio. La aprobación del diseño no es aprobación de su implementación. Las decisiones posteriores expresamente aprobadas prevalecen sobre las anteriores incompatibles. No se reemplazan las reglas propias de otros dominios.

Los acuerdos iniciales se conservan por etapa. Sigue pendiente recuperar las tablas históricas ID→regla de las etapas 01–10. La [tabla de trazabilidad](01-REGLAS-FUNCIONALES.md) identifica las correspondencias reconstruidas.

## 2. Documentos del paquete

| Documento | Responsabilidad |
|---|---|
| [00-REGISTRO-E-INCORPORACION.md](00-REGISTRO-E-INCORPORACION.md) | Alcance, flujo, dependencias y arquitectura funcional. |
| [01-REGLAS-FUNCIONALES.md](01-REGLAS-FUNCIONALES.md) | Reglas aprobadas, precedencia y trazabilidad de las etapas. |
| [02-MATRIZ-DE-ACEPTACION.md](02-MATRIZ-DE-ACEPTACION.md) | 86 escenarios aprobados y metodología de comprobación. |
| [03-DEPENDENCIAS-Y-PENDIENTES.md](03-DEPENDENCIAS-Y-PENDIENTES.md) | Decisiones diferidas, bloqueos y propuesta de entregas. |
| [04-DECISIONES-COMPLEMENTARIAS.md](04-DECISIONES-COMPLEMENTARIAS.md) | Identidad provisional, perfiles y revisión. |
| [05-AJUSTES-MATRIZ-DE-ACEPTACION.md](05-AJUSTES-MATRIZ-DE-ACEPTACION.md) | Ampliación propuesta CPA-87 a CPA-120. |
| [06-PRECISIONES-FINALES-PF-01.md](06-PRECISIONES-FINALES-PF-01.md) | Edad, titularidad, servicios, RUC, privacidad, fondos y subsanación. |
| [07-COBERTURA-Y-RECONCILIACION-CPA.md](07-COBERTURA-Y-RECONCILIACION-CPA.md) | Correspondencia entre escenarios y cobertura adicional. |

## 3. Alcance y límites

Incluye identidad personal, registro, verificación de acceso, ciclo de vida de cuenta, recuperación del registro, privacidad, incorporación comercial, perfil legal, verificación documental, revisión excepcional, constitución del proveedor y tienda inicial, configuración progresiva, habilitación y puntos de integración.

Excluye el diseño completo del inicio de sesión y sesiones (PF-02), la administración posterior del perfil, gestión completa de proveedores/tiendas/colaboradores, publicación por canal, pedidos, pagos, antifraude avanzado, monetización y decisiones técnicas definitivas de persistencia. Estos dominios se integran, no se implementan anticipadamente.

## 4. Actores y responsabilidades

| Actor/contexto | Responsabilidad |
|---|---|
| Usuario Mishi | Identidad personal única, credenciales, medios de contacto, privacidad. |
| Cliente | Operaciones de compra autorizadas en Tienda. |
| Propietario o administrador inicial autorizado | Administrar el proveedor y sus tiendas según las capacidades concedidas. |
| Colaborador | Operar para cada proveedor mediante una relación y permisos independientes. |
| Proveedor | Identidad legal y comercial, configuración empresarial y habilitaciones. |
| Tienda | Identidad comercial, tipo de tienda, configuración, catálogo y publicación. |
| Revisor de incorporación | Examina la documentación de identidad posterior al alta y resuelve incidencias según permisos. |
| Administrador autorizado | Supervisar, gestionar restricciones, asignar revisiones y resolver excepciones. |
| Sistema | Comprobar requisitos, evitar duplicados, constituir recursos, registrar auditoría y aplicar restricciones. |

Una cuenta puede ser cliente, propietario y colaborador de varios proveedores simultáneamente. No se fuerza un tipo global de cuenta excluyente. Los permisos y restricciones se evalúan por contexto. Una cuenta existente en Tienda se reutiliza en Seller y viceversa; el registro comercial se completa en Seller. La autorización efectiva se comprueba en servidor.

## 5. Recorrido ordinario

```mermaid
flowchart TD
 A[Entrada desde Tienda o Seller] --> B{Cuenta Mishi existente?}
 B -- Sí --> C[Autenticarse y reutilizar identidad]
 B -- No --> D[Google, correo o teléfono]
 D --> E[Verificar acceso y completar datos básicos y consentimiento]
 E --> C
 C --> F{Desea incorporarse como proveedor?}
 F -- No --> G[Continuar en contexto autorizado]
 F -- Sí --> H[Crear o recuperar borrador comercial en Seller]
 H --> I[DNI o CE, perfil legal, datos empresariales básicos]
 I --> J[Actividad inicial, rubro y nombre de primera tienda]
 J --> K[Confirmar y comprobar mayoría de edad y requisitos básicos]
 K --> L{Alta pendiente o bloqueada?}
 L -- Sí --> M[Conservar borrador y resolver requisito]
 M --> K
 L -- No --> N[Constituir proveedor y relación administrativa]
 N --> O[Crear primera tienda y configuración básica]
 O --> P[Primer acceso al dashboard privado]
 P --> Q[Preparar tienda, catálogo y condiciones comerciales]
 Q --> R[Completar requisitos de habilitación]
 R --> S{Requisitos satisfechos?}
 S -- No --> Q
 S -- Sí --> T[Habilitación provisional u ordinaria]
 T --> U[Publicación explícita según canal]
 U --> V[Evaluar disponibilidad efectiva y permitir operaciones]
```

### 5.1 Registro de cuenta

Entrada desde portada «Crear cuenta» o login «Regístrate». Google, correo electrónico o número telefónico; SMS o WhatsApp a elección para verificación de teléfono. En V1 se propone autenticación inicial sin contraseña mediante Google/OTP, conforme a las decisiones aprobadas. Se solicitan nombres, apellidos, un método verificado y aceptación obligatoria de condiciones; marketing opcional. No se exige DNI/CE, RUC o información empresarial para una cuenta básica. No se crean proveedor ni tienda automáticamente.

### 5.2 Incorporación comercial

El usuario autenticado inicia o retoma su borrador. Proporciona DNI o Carné de Extranjería para Perú, perfil legal, RUC si corresponde, nombre del negocio, actividad inicial (Productos o Servicios), rubro y nombre de primera tienda. Reutiliza los datos personales existentes. No se solicita elegir modalidad minorista/mayorista en esta fase. Confirma los datos y acepta las condiciones comerciales. Las verificaciones externas autorizadas y gratuitas se aprovechan cuando estén disponibles; una indisponibilidad técnica no equivale a identidad falsa.

Una persona natural sin RUC puede registrar un proveedor propio, no un segundo proveedor propio mientras conserve esa condición. Puede formalizarlo desde el dashboard mediante actualización controlada de su propio RUC, conservando identidad e historial. La creación inicial incorpora una sola empresa y una sola tienda. Empresas adicionales se incorporan desde el dashboard y se verifican independientemente; no hay política económica definitiva aprobada.

### 5.3 Constitución y primer acceso

Antes de constituir al proveedor, el servidor acredita los 18 años del titular o del solicitante que representa a una persona jurídica mediante fecha comprobada o confirmación autorizada de mayoría de edad vinculada al DNI/CE. En el segundo caso basta el resultado y no se exige la fecha. Edad desconocida o menor de 18 mantiene el borrador. Una vez satisfechos los requisitos básicos, el sistema constituye automáticamente el proveedor, su relación administrativa y la primera tienda. Habilita el dashboard privado al disponer de los recursos y permisos correspondientes. Un reintento recupera recursos sin duplicarlos.

Proveedor y tienda comienzan administrativamente activos, tienda privada y habilitación comercial pendiente. No se crean productos, pedidos, colaboradores adicionales ni movimientos financieros ficticios.

### 5.4 Preparación y habilitación

En el dashboard privado se prepara el catálogo, el inventario, los precios y las condiciones comerciales. Para publicar y vender se requieren correo y teléfono verificados, documentación validada, requisitos tributarios y de representación aplicables, condiciones comerciales aceptadas y ausencia de restricciones. La habilitación ordinaria requiere titularidad comprobada.

La primera concesión provisional abre un plazo de 30 días calendario por identidad para publicar explícitamente y vender bajo las condiciones de DC-01. Se permite contraentrega compatible o pago protegido mediante Mishi; se bloquean adelantos directos al proveedor. Sin RUC las ventas reales dependen de la validación jurídica y de un medio de cobro exclusivamente mediante Mishi. El servidor verifica disponibilidad por canal y oferta. Las excepciones por demora de revisión y la subsanación única de cinco días figuran en [las precisiones](06-PRECISIONES-FINALES-PF-01.md#subsanación-de-la-evidencia-documental). Para retirar fondos se requiere saldo disponible, titularidad y cuenta receptora verificadas.

## 6. Relaciones funcionales (no esquema de base de datos)

```mermaid
flowchart TD
 U[Cuenta Mishi] --> C[Contexto cliente]
 U --> O[Relaciones de propietario]
 U --> R[Relaciones de colaborador]
 O --> P1[Proveedor A]
 O --> P2[Proveedor B]
 R --> P3[Otros proveedores autorizados]
 P1 --> T1[Tienda A1]
 P1 --> T2[Tienda A2]
 P2 --> T3[Tienda B1]
 T1 --> X[Productos o servicios]
 X --> V[Variantes / ofertas]
 V --> K[Pedidos y operaciones]
```

Cada tienda tiene un único tipo (`StoreType`) que determina sus funcionalidades; no se modifica por edición ordinaria. Un proveedor puede tener tiendas de distintos tipos. Rubro principal y secundarios describen el negocio, sin restringir automáticamente categorías permitidas. Minorista predeterminada y mayorista voluntaria, configuradas por producto con reglas propias. No se requiere otra tienda para vender al por mayor.

## 7. Estados y capacidades iniciales

| Dimensión | Inicial |
|---|---|
| Cuenta completada y verificada | ACTIVE |
| Incorporación incompleta | DRAFT |
| Proveedor constituido | Administrativamente activo |
| Primera tienda | Administrativamente activa, privada |
| Verificación | Según resultados disponibles |
| Habilitación comercial | No habilitada inicialmente |
| Productos/servicios | Ninguno; producto nuevo inicia DRAFT |
| Producto base: verificación / venta / inventario | DRAFT / COMING_SOON / OUT_OF_STOCK, según documentación vigente de producto base que deberá contrastarse localmente |
| Modalidades por producto | Minorista predeterminada; mayorista deshabilitada inicialmente |
| Reputación / ventas | Sin trayectoria / sin operaciones |

Los nombres de estados son conceptuales salvo contratos existentes comprobados; no se prescribe un enum Prisma nuevo.

| Operación | Cuenta sin proveedor | Proveedor privado | Proveedor con habilitación provisional u ordinaria |
|---|---|---|---|
| Perfil y compras en Tienda | Según permisos | Según permisos | Según permisos |
| Incorporación comercial | Sí | Empresas adicionales según reglas | Empresas adicionales según reglas |
| Dashboard del negocio | No | Sí | Sí |
| Preparación de catálogo e inventario | No | Sí | Sí |
| Previsualización privada | No | Sí | Sí |
| Publicación pública | No | No | Según requisitos del canal |
| Nuevos pedidos | No | No | Según disponibilidad efectiva |
| Cobros y retiros | Sin capacidad de proveedor | Gestión de obligaciones previas según permisos | Cobros según habilitación y perfil; retiro a solicitud según saldo y verificaciones financieras |

## 8. Integración entre dominios

| Dominio | Contrato funcional de integración |
|---|---|
| Autenticación y perfil | Identidad compartida, sesiones/contextos, ciclo de vida y consentimiento. |
| Proveedores | Constitución, formalización, habilitación y restricciones. |
| Tiendas | Primera tienda, tipos, configuración, publicación. |
| Colaboradores | Relaciones, permisos, historial y suspensión independiente. |
| Categorías y atributos | Clasificación y requisitos del dominio, no restringidos automáticamente por rubro. |
| Productos/variantes | Alta DRAFT, ciclo de vida independiente, precios, stock, publicación. |
| Catálogo compartido | Vínculo opcional; no equivale a aprobación ni publicación. |
| Personalización y mayorista | Reglas propias del producto/variante y condiciones de venta. |
| Pedidos | Separar nuevas ventas de obligaciones ya adquiridas; mantener historial y mecanismos autorizados de cumplimiento. |
| Pagos | Cobro/conciliación/reembolso/retiro según sus requisitos, sin cambiar condiciones históricas. |
| Administración | Revisión documental ordinaria y resolución excepcional, restricciones justificadas y auditoría. |
| Monetización | Integración futura, sin definir tarifas ni reglas económicas en PF-01. |

### 8.1 Restricciones y rehabilitación

Aplicar mínimo alcance necesario. Suspender un contexto de cliente no suspende automáticamente Seller; suspender un colaborador afecta su relación correspondiente; restringir una empresa no afecta automáticamente otras empresas. Una suspensión global restringe el acceso personal de la cuenta, sin mutar masivamente los estados propios de sus entidades comerciales. Las decisiones de mayor alcance requieren justificación independiente. Al recuperar una habilitación, reevaluar las demás condiciones y restricciones; no activar ni publicar indiscriminadamente. Pedidos anteriores, devoluciones y reembolsos siguen los procedimientos autorizados correspondientes.

### 8.2 Acontecimientos conceptuales

Cuenta creada/verificada/suspendida; proveedor constituido; primera tienda creada; identidad verificada; perfil legal actualizado; proveedor habilitado/restringido/rehabilitado; tienda publicada; colaborador suspendido. Los dominios interesados deben poder conocerlos de forma consistente. No se exige microservicios, broker de eventos ni un patrón técnico determinado.

## 9. Estado de cierre

Las etapas de diseño 01–19 y sus precisiones se documentan en este directorio. La matriz conserva 86 identificadores originales. Las propuestas de ampliación y su correspondencia se consultan en los anexos 05 y 07. La implementación y la ejecución de las pruebas se evaluarán por entrega.
