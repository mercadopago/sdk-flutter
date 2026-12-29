# MercadoPagoCheckout para Flutter · Contrato y requisitos

> Feature ID: 004
>
> Phase: v0.2 (candidata)
>
> Status: draft

[Plan y decisiones](plan.md) · [Tareas](tasks.md) · [Validación](validation.md)

Las reglas siguientes describen el comportamiento propuesto. La [misión del SDK](../../../constitution/mission.md) delimita el procesamiento de órdenes en D1. Las decisiones D2 a D5 siguen abiertas. Los nombres definen la API que se quiere revisar y todavía no existen en el paquete publicado.

## Requisitos técnicos

### Contrato del integrador

- [ ] **REQ-001** — Ofrecer `MercadoPagoCheckout` por el punto de entrada público del SDK. Conservar `MercadoPagoSDK.shared.initialize`, `CoreMethods` y las variantes `Success` y `Failure` de `MercadoPagoResult`. Rechazar aperturas sin inicialización, con contexto desmontado o configuración inválida antes de navegar o enviar solicitudes.
- [ ] **REQ-002** — Vincular modalidad, salida y contexto de cancelación por tipos. La operación `show(context)` completa un solo futuro por invocación mientras exista el proceso. Una segunda presentación simultánea en la misma instancia del SDK recibe `busy` sin alterar la primera. Liberar recursos, cerrar la ruta propia y entregar un solo resultado.
- [ ] **REQ-003** — En `CardSave` aceptar exclusiones de marcas y tipos. Devolver solo un token no vacío y metadatos del medio elegible. Nunca pedir una orden, llamar a `/process` ni presentar el resultado como asociación confirmada.
- [ ] **REQ-004** — En `CardTransaction` exigir `orderId` y `clientToken` no vacíos, provenientes del backend. Rechazar importes, credenciales privadas y tarjetas como parámetros del integrador. Aceptar únicamente una orden vigente, habilitada y vinculada por el servicio a ese contexto. La aplicación recibe el estado de la orden sin el token de tarjeta.
- [ ] **REQ-005** — Clasificar el cierre voluntario antes del envío de pago como `CheckoutUserCancelled`. Entregar estados de campos y, en transacción, las pantallas visitadas. No devolver valores, longitudes, BIN, documentos, identificadores de sesión ni mensajes originales.

| Elemento propuesto | Contrato observable |
|---|---|
| Construcción | `MercadoPagoCheckout(MPCheckoutType.cardSave(…))` o `MercadoPagoCheckout(MPCheckoutType.cardTransaction(order))`. `MPOrder` contiene únicamente `orderId` y `clientToken`. Apariencia opcional común mediante `MPCheckoutAppearance` |
| Restricciones | `MPPaymentMethodConfig.card` con `excludedPaymentMethods` y `excludedPaymentTypes` exclusivamente en la fábrica de guardado. Omitir restricciones de cuotas públicas hasta confirmar D3 |
| Presentación | `show(context)` produce `Future<MercadoPagoCheckoutResult<T, C>>`. `T` es la salida de la modalidad y `C` su contexto de cancelación. Una sola vía de entrega evita duplicar efectos entre futuro y callback |
| `CheckoutSuccess<CardSaveData>` | `token: String`, `paymentMethodId: String`, `paymentTypeId: String` e `issuerId: String?`. Token, método y tipo no vacíos. Sin `CardToken` completo. `payer` pendiente de D2 |
| `CheckoutSuccess<CardTransactionData>` | `orderId: String`, `orderStatus: String`, `paymentMethodId: String` y `paymentTypeId: String`. Identificadores obligatorios no vacíos. Conservar el estado recibido |
| `CheckoutUserCancelled<C>` | `CardSaveCancellation.fields` o `CardTransactionCancellation.fields` y `screens`. Solo nombres de campo y estados `empty`, `incomplete`, `unverified`, `valid` o `invalid`. Usar `unverified` cuando falte evidencia. Nunca inferir validez solo por longitud |
| `CheckoutError` | Código estable, etapa y, ante resultado incierto, el `orderId` de entrada. Mensaje localizado por código. Sin excepción, URL, cuerpo remoto ni credencial |

El modelo de resultado sigue las tres variantes de [iOS](https://github.com/mercadopago/sdk-ios/blob/1.3.0/Sources/MercadoPagoCheckout/Public/Model/MercadoPagoCheckoutResult.swift#L51) y [Android](https://github.com/mercadopago/sdk-android/blob/v.1.0.4/checkout/src/main/java/com/mercadopago/sdk/android/checkout/domain/callback/MercadoPagoCheckoutResult.kt#L20). En Dart, `CheckoutSuccess<T>` corresponde a `MercadoPagoCheckoutResult<T, Never>`, `CheckoutUserCancelled<C>` a `MercadoPagoCheckoutResult<Never, C>` y `CheckoutError` a `MercadoPagoCheckoutResult<Never, Never>`. Así, guardar y pagar distinguen tanto sus datos como el contexto de cancelación, sin conversiones manuales.

### Formulario compartido y seguridad de entrada

- [ ] **REQ-006** — Inicializar Card Payment Brick por modalidad. Interpretar los campos requeridos, reglas del pagador, moneda, importe y restricciones aplicables. Ante un dato imprescindible ausente o contradictorio, detener el avance. No inventar montos, documentos, reglas locales ni elegibilidad.
- [ ] **REQ-007** — Usar `CardNumberField`, `ExpirationDateField` y `SecurityCodeField` con `PciFieldState` propios de la ruta. Solo la biblioteca `lib/src/pci/pci.dart` y sus partes pueden leer los valores de tarjeta en el SDK. CVV oculto. Impedir cualquier nuevo acceso a valores completos desde Dart público, importaciones internas, controladores de checkout, canales de plataforma, resultados o cancelaciones.
- [ ] **REQ-008** — Consultar `/card` al recibir un BIN de ocho dígitos. Al cambiar o borrar el BIN, invalidar la consulta anterior, método, emisor, CVV, cuotas y consentimiento. Si el comprador edita el número conservando el mismo BIN, invalidar también el intento, la selección y el consentimiento, y limpiar el CVV. Detectar la edición mediante notificaciones del controlador, sin leer el número. Distinguir la limpieza automática indicada en REQ-010. Aceptar únicamente la última respuesta de la misma sesión y revisión, incluso si vuelve un BIN anterior. Exigir una opción elegible y selección explícita si hay varias. Respetar exclusiones y reglas del emisor.
- [ ] **REQ-009** — Tokenizar solo con `CoreMethods.createTokenForNewCard`, los tres controladores y `BuyerIdentification` con nombre obligatorio y documento opcional según el mercado. Si se solicita documento, exigir tipo y número juntos. Mantener validaciones de longitud, Luhn, vencimiento y CVV de tres o cuatro dígitos según reglas. La consulta auxiliar de metadatos de Core no puede suplir la elegibilidad del BFF.
- [ ] **REQ-010** — Congelar la edición y conservar solo la selección aprobada y la referencia de sesión durante la tokenización. Diferenciar el borrado del BIN producido por el éxito de Core de un cambio del usuario. Descartar resultados tardíos si cambia la sesión, configuración o intento. Nunca combinar token de una tarjeta con parámetros de otra.
- [ ] **REQ-011** — Borrar lógicamente los campos sensibles al tokenizar con éxito, al retirar el formulario y en `inactive`, `paused` o `detached`. Liberar controladores y datos transitorios al salir. Mantener los campos montados en el formulario mientras se eligen cuotas. Al volver del segundo plano antes de procesar, pedir el reingreso y renovar la elegibilidad.
- [ ] **REQ-012** — Ofrecer tema de sistema, claro y oscuro, color principal opcional con contraste legible, textos en español y portugués, etiquetas accesibles, foco en errores y lectura de importe y cuotas. No duplicar los valores de tarjeta en etiquetas personalizadas ni mensajes.

### Procesamiento y estados

- [ ] **REQ-013** — En crédito, ofrecer solo cuotas válidas para la tarjeta y orden actuales. Sin opciones válidas, bloquear el pago y ofrecer corregir la tarjeta o volver a consultar. Con una, mostrarla antes de pagar. Con varias, pedir selección. En débito o prepago, omitir el selector. Mostrar moneda, importe y condiciones financieras antes de «Pagar». Una variación exige nueva confirmación.
- [ ] **REQ-014** — Tras una acción explícita de «Pagar», tokenizar y despachar como máximo un `POST /process` por presentación. Validar antes del envío que sesión, orden y selección sigan vigentes. Desactivar doble toque, reenvío por reconstrucción y reintentos automáticos de ambos POST. El token transaccional solo se usa en ese intento.
- [ ] **REQ-015** — Aceptar como resultado de transacción únicamente una respuesta válida del intento actual con `id` igual al solicitado, `status` no vacío y metadatos de pago coherentes. Mantener el estado informado sin deducir acreditación. El backend verifica la orden, importe, moneda y pertenencia antes de autorizar entrega o reintento.
- [ ] **REQ-016** — Si el pago pudo salir y falta una respuesta confiable, entregar `orderOutcomeUnknown` con el identificador original. La aplicación solicita conciliación al backend. Nunca cerrar ese caso como cancelación, pago rechazado o pago acreditado por inferencia. Tras un reinicio, la referencia de compra del backend permite recuperar el estado.
- [ ] **REQ-017** — Diferenciar fallos corregibles dentro del formulario de errores terminales. Proteger la sesión frente a navegación atrás, gestos, segundo plano, cambio de configuración y respuestas fuera de orden. Invalidar el intento antes de desmontar la ruta y completar exactamente una vez.

| Estado o evento | Transición y efecto esperado |
|---|---|
| Apertura | Validar configuración y reservar la sesión. `notInitialized`, `invalidConfiguration`, `invalidOrder` o `busy` finalizan solo la invocación afectada |
| Inicializando o consultando BIN | Un fallo transitorio permite repetir el GET con la misma configuración vigente. Una respuesta obsoleta se descarta. Una credencial vencida confirmada antes del pago termina con `orderExpired` y exige contexto renovado por el backend. Si el contrato recibido es inválido o el mercado no está habilitado, finalizar con `invalidResponse` o `unsupportedMarket` según corresponda. |
| Editando | Error local, exclusión o ausencia de cuotas válidas mantiene el formulario corregible, sin emitir resultado. En guardado, «Continuar» obtiene el token. En transacción, elegir cuotas nunca dispara el pago |
| Tokenizando | El cierre voluntario invalida el intento y descarta el token tardío. Si falla la validación se puede corregir. Un fallo irreversible termina con `tokenizationFailed`. No volver a enviar el POST automáticamente |
| Antes de despachar | Si la configuración cambia, terminar con `configurationChanged`. Si la ruta desaparece sin acción del usuario, `presentationLost`. Una interrupción temporal invalida los datos de tarjeta y obliga a reingresarlos |
| Procesando | Marcar el intento como enviado antes de ceder el control a la red. Bloquear salida voluntaria y segundo envío. Si la app vuelve y la petición sigue viva, recibir su resultado. Si se pierde la presentación, cambia la configuración o vence el plazo sin resultado verificable, aplicar REQ-016 |
| Respuesta | Una orden válida completa `CheckoutSuccess` con su estado, incluso pendiente. Un rechazo definitivo documentado que garantice que el proceso no comenzó produce `orderRejected`. Tiempo de espera, desconexión, identificador distinto, cuerpo inválido o error ambiguo tras el despacho producen `orderOutcomeUnknown` |
| Finalizado | Limpiar la sesión y descartar toda respuesta posterior. Si el sistema mata el proceso, no se promete un callback ni se restaura la tarjeta. El comercio debe consultar la compra antes de reabrir |

**Ejemplo de interpretación.** `processing / in_process` sigue pendiente. `action_required / waiting_capture` requiere captura. Incluso con `processed` el backend debe verificar el detalle y la orden, porque existen estados como `processed / partially_refunded`. Véase la [tabla oficial de estados](https://www.mercadopago.com.ar/developers/es/docs/checkout-api-orders/payment-management/status/order-status). El bloqueo local de doble envío no garantiza idempotencia entre dispositivos o sesiones.

### Transporte, privacidad y compatibilidad

- [ ] **REQ-018** — Separar el transporte del BFF del cliente de Core. Usar el origen HTTPS oficial, autenticación por operación, parámetros codificados, plazo finito y respuestas sin caché de aplicación. Impedir redirecciones y envío de credenciales a otros destinos. Nunca colocar `clientToken` en la URL ni añadirlo a los endpoints de Core.
- [ ] **REQ-019** — Acordar con el BFF y verificar con ejemplos sanitizados los esquemas de solicitud y respuesta por modalidad, mercado y tipo de tarjeta. Validar los campos obligatorios y rechazar contradicciones. Tolerar campos adicionales sin propagarlos al resultado. No inventar identificadores ni replicar la identidad de un SDK nativo.
- [ ] **REQ-020** — Excluir de registros, analítica, trazas, reportes, representación textual y almacenamiento del checkout los datos de tarjeta, BIN, tokens, claves, documentos, nombre, identificadores de orden, solicitudes y respuestas. Respetar `analyticsEnabled: false` en todo el recorrido, sin encolar ni enviar eventos. Con analítica activa, permitir para eventos nuevos solo modalidad, etapa, resultado y código de error local.
- [ ] **REQ-021** — Conservar DeviceSDK Android y el resultado vacío compatible en iOS. Documentar consentimiento, protección de pantalla y responsabilidades del integrador. Mantener los mínimos de plataforma y la API de la funcionalidad 001.
- [ ] **REQ-022** — Entregar ejemplos por modalidad, guía de recuperación, documentación pública, matriz de paridad verificada y evidencia de las comprobaciones del proyecto antes de publicar. Identificar los países y escenarios validados. Sin habilitación implícita para todos los mercados del SDK.

## Contrato de red propuesto

Base `https://api.mercadopago.com`. Para `/cho-off/v1/`, usar `X-Public-Key` como cabecera HTTP y `product_id` como parámetro de consulta. Para transacción, añadir `Authorization: Bearer <clientToken>` en los dos GET y en el POST de procesamiento. `CardSave` carece de credencial de orden. La política del BFF se mantiene separada de `lib/src/core/api_client.dart`, que agrega `public_key` en la consulta y admite caché para GET.

| Operación | Datos del pedido | Validación mínima |
|---|---|---|
| `GET /cho-off/v1/card_payment_brick/initialization` | `checkout_type=card_save` o `card_transaction`. Solo transacción añade `order_id`. Omitir `screens` si no se solicitaron pantallas adicionales | Configuración utilizable, reglas del formulario y, al pagar, contexto de orden con importe y moneda verificables |
| `GET /cho-off/v1/card_payment_brick/card` | Mismo contexto, `bin` de ocho dígitos y `processing_mode=aggregator`. Exclusiones de guardado con `excluded_payment_methods` y `excluded_payment_types`. Enviar `amount` solo según contrato, derivado de la inicialización | Método y tipo habilitados, reglas de CVV, emisores y opciones de financiación de la selección vigente |
| `POST /v1/card_tokens` | Delegado por completo a Core. Conservar `public_key` en consulta y `X-Product-id` en cabecera. Sin credencial de orden | Token no vacío. Descartar datos adicionales de tarjeta al construir el resultado |
| `POST /cho-off/v1/orders/{orderId}/process` | Identificador como segmento de ruta codificado. Cuerpo con `payment_method_id`, `payment_method_type`, `payment_method_source=new_card`, `token`, `installments` en crédito y `integration_data` según D3. Sin `amount` | `id`, `status` y contrato del intento actual. Comprobar `status_detail`, `payment_processed`, `total_amount` y `total_paid_amount` según obligatoriedad y coherencia. No reconstruir el intento desde el historial |

**Fuentes del contrato observado.** [Inicialización iOS](https://github.com/mercadopago/sdk-ios/blob/1.3.0/Sources/MercadoPagoCheckout/Data/Network/CardFormInitializationEndpoint.swift), [consulta por BIN iOS](https://github.com/mercadopago/sdk-ios/blob/1.3.0/Sources/MercadoPagoCheckout/Data/Network/CardPaymentBrickEndpoint.swift), [formulario Android](https://github.com/mercadopago/sdk-android/blob/v.1.0.4/checkout/src/main/java/com/mercadopago/sdk/android/checkout/data/remote/service/CardFormService.kt), [procesamiento iOS](https://github.com/mercadopago/sdk-ios/blob/1.3.0/Sources/MercadoPagoCheckout/Data/Network/OrderTransactionEndpoint.swift) y [procesamiento Android](https://github.com/mercadopago/sdk-android/blob/v.1.0.4/checkout/src/main/java/com/mercadopago/sdk/android/checkout/data/remote/service/OrderService.kt).

### Puntos concretos para cerrar D3 y D4

| Diferencia o dato por confirmar | Regla candidata y prueba exigida |
|---|---|
| Identidad de producto y telemetría | Confirmar si el ID asignado a Core Flutter cubre checkout. Acordar `integration_data.feature`, `platform`, `app` y `melidata_session_id` con el servicio y Privacidad. iOS usa `cardform` y Android `payment` en el recorrido comparado. Probar también con analítica deshabilitada |
| Guardado sin orden | iOS permite omitir `order_id` y `amount` en `/card`. La firma Android usa cadenas obligatorias. Probar omisión sin insertar valores ficticios y confirmar exclusiones. Validar por separado los límites de cuotas antes de ofrecerlos |
| Cuotas | [iOS](https://github.com/mercadopago/sdk-ios/blob/1.3.0/Sources/MercadoPagoCheckout/Data/Model/OrderTransactionParams.swift#L69) envía entero positivo en crédito y omite cuotas en débito y prepago. [Android](https://github.com/mercadopago/sdk-android/blob/v.1.0.4/checkout/src/main/java/com/mercadopago/sdk/android/checkout/data/remote/request/OrderProcessRequest.kt#L43) puede serializar un entero también en esos casos. Confirmar con muestras para cada tipo |
| Respuesta y recuperación | [iOS](https://github.com/mercadopago/sdk-ios/blob/1.3.0/Sources/MercadoPagoCheckout/Data/Model/OrderTransactionResponse.swift) exige más campos que el [modelo Android](https://github.com/mercadopago/sdk-android/blob/v.1.0.4/checkout/src/main/java/com/mercadopago/sdk/android/checkout/data/remote/response/OrderProcessResponse.kt). Acordar nulabilidad, expiración, rechazo inequívoco, estados asíncronos, garantías de idempotencia y flujo de conciliación. Si hay duda después del envío, aplicar REQ-016 |

## Restricciones y decisiones técnicas

| Decisión | Elección propuesta | Motivo |
|---|---|---|
| Compatibilidad | Dart desde 3.14 y anterior a 4, Flutter desde 3.50, Android API 23 e iOS 15 como mínimos | Mantener la base de instalación actual |
| Dependencias | Arquitectura y transporte `package:http` del proyecto, inyección manual y sesión por ruta | Evitar nuevas dependencias de estado o captura de tarjeta |
| Resultado | Jerarquía sellada específica para checkout con éxito, error y cancelación | Mantener exhaustivos los patrones actuales de `MercadoPagoResult` |
| Importes | Representación decimal exacta conforme al servicio y formato local para mostrarla | Evitar redondeos binarios y discrepancias con la orden |
| Identidad del intento | Vincular cada respuesta a configuración, presentación, revisión de BIN e intento | Invalidar trabajo anterior al cambiar de tarjeta o usar `setNewConfiguration` |
| Etapas de error | `presentation`, `initialization`, `cardLookup`, `tokenization` y `processing` | Permitir recuperación sin interpretar mensajes del servidor |

## Convenciones

Usar `lowerCamelCase` en Dart y mapear las claves HTTP solo en adaptadores. Mantener privados los modelos de transporte. La salida de error es independiente de los mensajes de interfaz. Ningún dato sensible se agrega a `toString`, diagnósticos de widgets o informes de prueba.

## Consideraciones de seguridad

- **CVV.** [PCI SSC, requisito 3.3.1.2](https://www.pcisecuritystandards.org/faqs/are-merchants-allowed-to-request-card-verification-codes-values-from-cardholders/) prohíbe conservarlo después de la autorización incluso cifrado. En ambos recorridos se propone impedir su persistencia en cualquier etapa. La limpieza lógica de referencias en Dart no garantiza sobrescritura física de memoria.
- **Credenciales.** El `access_token` permanece en el backend. El `clientToken` existe en memoria durante la presentación y se usa únicamente para su orden. En guardado, la aplicación debe transmitir el token al backend por un canal autenticado y evitar su persistencia. En transacción, la aplicación nunca recibe ese token de tarjeta.
- **Superficie móvil.** Documentar protección de la ventana sensible en Android con `FLAG_SECURE` y ocultación de la vista al perder actividad en iOS. Definir respuesta ante captura activa con el anfitrión. Evitar prometer bloqueo universal de capturas. Desactivar restauración de entradas sensibles y excluir la ruta de grabaciones de sesión.
- **Privacidad.** Revisar el permiso transitivo `AD_ID` de Android, las declaraciones de datos y el archivo final de iOS. Mantener el canal de huella de dispositivo vacío en iOS hasta disponer de un artefacto autorizado. La revisión del flujo y del alcance PCI DSS de la aplicación corresponde a los responsables de la integración y seguridad.
