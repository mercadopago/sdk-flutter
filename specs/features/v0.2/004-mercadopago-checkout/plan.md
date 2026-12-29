# MercadoPagoCheckout para Flutter · Plan técnico

> Feature ID: 004
>
> Phase: v0.2 (candidata, sin compromiso de entrega)
>
> Status: draft
>
> Branch: feature/004-mercadopago-checkout

[Contrato y requisitos](requirements.md) · [Tareas](tasks.md) · [Validación](validation.md)

## Resumen

**Recomendación para revisión.** Construir un formulario Flutter que comparta los campos PCI y la tokenización de `CoreMethods`. Entregar primero `CardSave`. Reutilizar ese formulario para `CardTransaction` al procesar una orden existente desde el móvil. La aplicación integradora abre el checkout, recibe un solo resultado tipado y nunca necesita leer el número de tarjeta, el vencimiento ni el código de seguridad. Se asume conectividad intermitente y que el sistema operativo puede cerrar la aplicación en cualquier momento.

| Modalidad | El comercio aporta | El SDK entrega | Responsabilidad del backend del comercio |
|---|---|---|---|
| `CardSave` | SDK inicializado y, si aplica, exclusiones de tarjeta | Token de tarjeta nueva, método, tipo y emisor opcional | Asociar el token al cliente y confirmar que la tarjeta quedó guardada |
| `CardTransaction` | `MPOrder(orderId, clientToken)` emitida por el backend | Identificador y estado de la orden, método y tipo | Crear y vincular la orden al comprador y al importe, verificar el resultado y decidir la entrega |

**D1 · Alcance de procesamiento.** La [misión del SDK](../../../constitution/mission.md) permite que `CardTransaction` procese exclusivamente una orden creada por el backend del comercio, con el `clientToken` de esa orden. El SDK puede enviar como máximo una solicitud a `/process` por presentación, tras la confirmación del comprador. El backend conserva las credenciales privadas y verifica el estado antes de entregar la compra. `CardSave` y `CoreMethods` siguen entregando el token al integrador. Esta especificación describe una funcionalidad planificada.

## Contexto y evidencia

Base de comparación de Flutter en `v0.1.1` (`d19f645`), iOS en `1.3.0` y Android en `v.1.0.4`. Las rutas locales citadas como código parten de la raíz de `sdk-flutter`. Los contratos observados en versiones concretas sirven para diseñar pruebas y requieren validación del equipo del servicio móvil (BFF) antes de usarlos en producción.

| Tema | Evidencia | Propuesta para Flutter |
|---|---|---|
| Punto de partida | La rama `feature/001-mercadopago-flutter-sdk` tenía [formulario](https://github.com/mercadopago/sdk-flutter/blob/449d61084f28b1f8b38d1f7d4e2061766d20490c/lib/src/checkout/screens/card_form_screen.dart#L68) y [controlador](https://github.com/mercadopago/sdk-flutter/blob/449d61084f28b1f8b38d1f7d4e2061766d20490c/lib/src/checkout/checkout_controller.dart#L223) con lectura de valores sensibles y un contrato de orden distinto | Recuperar la experiencia y los nombres. Rehacer la orquestación sobre la biblioteca PCI vigente |
| API por modalidad | [iOS](https://github.com/mercadopago/sdk-ios/blob/1.3.0/Sources/MercadoPagoCheckout/Public/MercadoPagoCheckout%2BBuilder.swift#L93) y [Android](https://github.com/mercadopago/sdk-android/blob/v.1.0.4/checkout/src/main/java/com/mercadopago/sdk/android/checkout/core/extensions/MercadoPagoCheckoutExtensions.kt#L96) acotan las restricciones a `CardSave`. La [guía de personalización](https://www.mercadopago.com.ar/developers/es/docs/checkout-api-orders/additional-settings/mobile/behavior-customizations) también muestra un uso transaccional | Dar prioridad a la API compilable de ambos SDK. Restringir exclusiones a `CardSave` y resolver la discrepancia antes de ampliarlas |
| Datos de salida | [iOS](https://github.com/mercadopago/sdk-ios/blob/1.3.0/Sources/MercadoPagoCheckout/Public/Model/MPPaymentData.swift#L47) y [Android](https://github.com/mercadopago/sdk-android/blob/v.1.0.4/checkout/src/main/java/com/mercadopago/sdk/android/checkout/domain/model/MPPaymentData.kt#L18) admiten `payer` opcional en `CardSave`. Solo iOS añade `payer` e `installment` a `CardTransaction` | Mantener los campos comunes de pago. Omitir inicialmente el documento del pagador en ambas salidas para reducir la circulación de datos personales. Es una decisión de privacidad independiente de la prohibición de retener el CVV. Esta diferencia en `CardSave` requiere aprobación |
| Una cuota de crédito | [iOS](https://github.com/mercadopago/sdk-ios/blob/1.3.0/Sources/MercadoPagoCheckout/Presentation/Bricks/CardForm/CardFormBrick.swift#L254) puede saltar el selector. [Android](https://github.com/mercadopago/sdk-android/blob/v.1.0.4/checkout/src/main/java/com/mercadopago/sdk/android/checkout/presentation/navigation/form/CheckoutFormDestination.kt#L107) lo abre para crédito | Mostrar la cuota única en el formulario y requerir «Pagar». Con varias, exigir selección explícita |
| Confirmación y estado | Los dos constructores nativos ofrecen pantallas opcionales para transacciones | Mantener el flujo básico con importe visible y acción de pago explícita. Diferir pantallas adicionales y su configuración de vendedor (`sellerInfo`) |
| Frontera con el comercio | Las guías de [integración móvil](https://www.mercadopago.com.ar/developers/es/docs/checkout-api-orders/payment-integration/mobile/cards) y [guardado](https://www.mercadopago.com.ar/developers/es/docs/checkout-api-orders/additional-settings/mobile/behavior-customizations) separan la creación de la orden y la asociación de tarjeta del trabajo del SDK | Las credenciales privadas y la confirmación comercial quedan en el servidor |

## Alcance

### Incluido

- Formulario de tarjeta nueva en Android e iOS con apariencia clara, oscura o del sistema, textos en español y portugués y errores accesibles. Lanzamiento por país sujeto a disponibilidad del servicio.
- Selección de método y emisor según elegibilidad, restricciones de guardado, cuotas de crédito en transacción y gestión de cancelación, errores y resultado incierto.
- Contratos de red verificables, ejemplo de integración por modalidad, pruebas de paridad y protección de datos.

### Fuera de alcance

- `Payment` con selector general de medios de pago, tarjetas guardadas, ESC, billeteras, QR, suscripciones, Apple Pay, web y escritorio.
- Crear órdenes, asociar tarjetas, capturar, reembolsar, operar con credenciales privadas o implementar el backend del comercio. Tampoco se incluyen nuevos flujos de autenticación adicional, `ReviewAndConfirm` o `StatusScreen`.
- Modo `gateway` para este checkout y cambios en el modo de procesamiento de `CoreMethods`. Si un mercado exige un paso adicional no soportado, se excluye de la habilitación inicial.

## Enfoque

### Grupo 1 · Contratos y arquitectura

Mantener una fachada tipada exportada desde `lib/mercadopago_sdk_flutter.dart`, una sesión por presentación en el módulo propuesto `lib/src/checkout/`, contratos en dominio y adaptadores HTTP en datos. La sesión gobierna navegación y estado transitorio. Los adaptadores traducen respuestas a modelos estrictos. Se conserva la inyección manual de dependencias. La API pública, la semántica del resultado y el tratamiento de reintentos son las decisiones más costosas de cambiar después de publicar.

**Criterios de éxito.** Una aplicación que hoy usa `CoreMethods` debe seguir compilando. En guardado debe obtener un token con cero solicitudes de pago. En transacción debe confirmar las condiciones antes del único envío permitido y poder recuperar una orden cuya respuesta se perdió. Las pruebas deben demostrar que ninguna de las dos modalidades expone los valores de los campos PCI.

| Alternativa | Ventaja | Coste que determina la recomendación |
|---|---|---|
| Formulario Flutter sobre el núcleo actual, recomendado | Un modelo de seguridad y pruebas para ambas plataformas | Hay que mantener la paridad del contrato móvil y verificarla en cada actualización nativa |
| Incorporar la rama histórica completa | Recupera pantallas disponibles | Reintroduce lecturas directas de tarjeta y obliga a rehacer la gestión de orden, errores y concurrencia |
| Presentar los checkouts nativos por canales de plataforma | Sigue la interfaz propia de cada SDK | Añade dependencias, dos ciclos de presentación y revisiones de privacidad por plataforma. El canal solo podría transportar metadatos autorizados |

### Grupo 2 · CardSave como primera entrega autónoma

Validar el contexto de `card_save`, construir el formulario, resolver la tarjeta por BIN y tokenizar mediante `lib/src/pci/` y `CoreMethods`. Entregar el token al integrador una sola vez. Verificar que se pueda completar el flujo sin datos de orden ni solicitudes a `/process`. La interfaz debe distinguir «token obtenido» de «tarjeta guardada».

### Grupo 3 · CardTransaction sobre una orden existente

Añadir contexto de orden a inicialización y detección, opciones de financiación, confirmación explícita y procesamiento. Si se pierde la respuesta después del envío, el backend debe consultar la orden antes de permitir otro intento. Esta situación es el principal riesgo operativo en móvil. La integración debe poder recuperarse incluso si el proceso de la aplicación termina.

### Grupo 4 · Entrega y compatibilidad

Validar cada modalidad por separado. Publicar ejemplos, guía de migración desde formularios propios, límites de seguridad y matriz de mercados validados. Mantener intactas las firmas, los resultados y el procesamiento de tarjeta propios de la funcionalidad 001.

## Dependencias

- Funcionalidad 001, `AGENTS.md`, `pubspec.yaml` y `specs/constitution/tech-stack.md`. El [roadmap](../../../constitution/roadmap.md) reserva 002 y 003. La asignación de la funcionalidad 004 a v0.2 sigue pendiente.
- Contrato autorizado de Card Payment Brick y Orders, credenciales de prueba por mercado y backend de prueba capaz de asociar un token y conciliar una orden.
- Revisión de privacidad y seguridad para los datos del pagador, el dispositivo y la observabilidad. El SDK reduce la exposición y cada integración debe evaluar su alcance PCI DSS.

## Decisiones pendientes

| ID | Decisión para revisión | Recomendación | Bloquea |
|---|---|---|---|
| D2 | ¿Se admite omitir `payer` en la respuesta de guardado y limitar las exclusiones a `CardSave`? | Sí, documentar la diferencia y validar si algún integrador necesita el documento | Firma final de `CardSave` |
| D3 | ¿Qué contrato soporta el BFF para Flutter? | Validar los parámetros, credenciales, esquemas y mercados señalados en [requisitos](requirements.md) con casos de referencia por modalidad | Cada modalidad afectada |
| D4 | ¿Cómo se resuelven una cuota, crédito sin opciones y el envío de cuotas en débito y prepago? | Cuota única visible, bloquear crédito sin oferta y omitir cuotas en débito y prepago sujeto al BFF | `CardTransaction` |
| D5 | ¿Se reserva 004 en v0.2 y se permite entregar las modalidades por separado? | Separar las entregas y confirmar la fase al revisar el roadmap | Planificación y aceptación formal |

El estado seguirá en `draft` hasta resolver las decisiones aplicables y recibir aceptación explícita. La excepción D1 queda delimitada en la misión. La fase de entrega se decidirá por separado.
