# MercadoPagoCheckout para Flutter · Validación propuesta

> Feature ID: 004
>
> Phase: v0.2 (candidata)
>
> Status: draft

[Plan y decisiones](plan.md) · [Contrato](requirements.md) · [Tareas](tasks.md)

**Estado de la evidencia.** Los casos siguientes están pendientes de implementación y ejecución. Usar respuestas sintéticas o sanitizadas, reloj controlado y dobles de transporte. En pruebas integradas, usar exclusivamente el entorno y los datos de prueba autorizados. Registrar resultados, versiones y conteos sin valores sensibles.

## Pruebas automatizadas

### Funcionalidad compartida y guardado

- [ ] **VAL-001** — Compilar un consumidor del paquete con los casos previos `Success` y `Failure`. Comprobar la inferencia de tipos de cada modalidad disponible y que una configuración de guardado no se pueda aplicar por error a una transacción. Sin inicialización o con contexto desmontado, verificar cero rutas y cero solicitudes. (REQ-001, REQ-002, REQ-021)
- [ ] **VAL-002** — Simular dos aperturas simultáneas, dos cierres y finalización tardía. Esperar una sola ruta activa, `busy` en la segunda llamada, un único resultado por invocación y nueva apertura posible tras cerrar. (REQ-002, REQ-017)
- [ ] **VAL-003** — Para guardar, cotejar ambos GET y la tokenización. Verificar exclusiones, ausencia de credenciales de orden, método y tipo no vacíos, emisor opcional, resultado sin documento ni tarjeta completa, una tokenización y cero solicitudes de procesamiento. Un token vacío nunca genera éxito. (REQ-003, REQ-006, REQ-009, REQ-018, REQ-019)
- [ ] **VAL-004** — Ampliar `test/pci/pci_public_surface_test.dart` con inspección de miembros y pruebas negativas de compilación desde el paquete y desde `src/`. Detectar accesos a PAN, vencimiento o CVV y comprobar que no atraviesan el controlador, el resultado, los canales ni los errores. (REQ-005, REQ-007, REQ-020)
- [ ] **VAL-005** — Simular ediciones del número que conservan BIN y longitud, cambios de BIN A–B–A, borrado a menos de ocho dígitos, consultas desordenadas, tarjeta excluida, varios métodos o emisores y reglas CVV distintas. Comprobar que se invalidan CVV, selección, consentimiento e intento previo sin exponer el número. Solo la revisión vigente habilita el envío. Una caída de la consulta auxiliar de Core no habilita un medio bloqueado. (REQ-006, REQ-008, REQ-009, REQ-010)
- [ ] **VAL-006** — Probar longitud y Luhn inválidos, vencimiento pasado, CVV de tres y cuatro dígitos y documento incompleto. Comprobar que Core recibe controladores. Simular `onBinChanged(null)` por limpieza al tokenizar y verificar que se usa la selección ya confirmada. Ante edición real, cierre o reconfiguración, descartar el intento tardío. (REQ-007, REQ-009, REQ-010, REQ-011, REQ-017)
- [ ] **VAL-007** — Ejercitar atrás, gesto, cancelación durante tokenización, retirada del formulario, `inactive`, `paused` y `detached`. Verificar limpieza, liberación, reingreso y cancelación sin valores. Una interrupción del sistema no equivale por sí sola a voluntad del usuario. (REQ-002, REQ-005, REQ-011, REQ-017)
- [ ] **VAL-008** — Inyectar respuestas con datos marcadores en campos y errores. Comprobar que no aparecen en excepciones, diagnósticos, trazas, persistencia ni analítica. Con analítica desactivada, comprobar cero eventos encolados y enviados. Con ella activa, inspeccionar la lista de campos permitidos, incluidos fallos. (REQ-007, REQ-018, REQ-020)
- [ ] **VAL-009** — Para cada operación del BFF, comparar método, ruta, parámetros y cabeceras con el caso acordado. Simular redirección, plazo vencido, respuesta malformada, cambios de cuenta y dos sesiones sucesivas. Verificar que no hay reutilización de respuestas, redirección de credenciales ni alteración de Core. (REQ-006, REQ-017, REQ-018, REQ-019)

### Transacción

- [ ] **VAL-010** — Orden o token vacíos deben detener la apertura. Una configuración remota inválida o un mercado sin habilitar debe cerrar con el código específico de la etapa. Verificar que ambos GET incluyen orden y credencial correctas, y que una credencial vencida confirmada o un importe ausente impiden pagar. Cotejar los casos autorizados sin filtrar el token al consumidor. (REQ-004, REQ-006, REQ-018, REQ-019)
- [ ] **VAL-011** — Crédito con cero, una y varias ofertas, opciones inválidas, débito y prepago. Comprobar importe, moneda, coste y selección según D4. Cambiar de tarjeta invalida la selección. Ninguna opción, por sí misma, debe iniciar un POST. Al cancelar, verificar el orden de pantallas visitadas. (REQ-005, REQ-008, REQ-012, REQ-013, REQ-014)
- [ ] **VAL-012** — Intercalar doble toque, reconstrucción de interfaz y retroceso con la tokenización. Antes del despacho, una cancelación válida deja cero procesos. En un recorrido válido y confirmado, verificar exactamente un POST de pago y ningún reenvío ante error. Inspeccionar el cuerpo, la ausencia de `amount` y las cuotas por tipo. (REQ-004, REQ-010, REQ-014, REQ-017, REQ-018, REQ-019)
- [ ] **VAL-013** — Probar orden procesada, pendiente, con acción requerida y con rechazo explícito. Mantener los estados válidos. Verificar que ni una respuesta HTTP exitosa ni el nombre `CheckoutSuccess` disparan entrega comercial. Contrastar el intento actual frente a historial contradictorio. (REQ-004, REQ-015, REQ-019)
- [ ] **VAL-014** — Tras el despacho simular pérdida de red, 5xx ambiguo, respuesta vacía, identificador distinto, estado ausente, desmontaje, reconfiguración y respuesta tardía. Esperar `orderOutcomeUnknown` con el identificador de entrada, cero reintentos y ninguna cancelación espuria. (REQ-002, REQ-014, REQ-015, REQ-016, REQ-017)

## Verificación manual

- [ ] **VAL-015** — En iOS y Android, recorrer los flujos disponibles en español y portugués con textos ampliados, teclado, lector de pantalla y temas de sistema, claro y oscuro con color personalizado. Verificar lectura del importe y cuotas, foco, contraste, CVV oculto y ausencia de datos de tarjeta en mensajes y vistas recientes. (REQ-007, REQ-011, REQ-012, REQ-013, REQ-021)
- [ ] **VAL-016** — Con el backend de prueba, guardar una tarjeta y verificar la asociación por separado. Para transacción, crear la orden en servidor, interrumpir la respuesta después del envío y reiniciar la app. Recuperar y consultar la misma compra sin nuevo cargo. Verificar importe y pertenencia. Un estado pendiente debe seguir pendiente. (REQ-003, REQ-004, REQ-014, REQ-015, REQ-016, REQ-022)
- [ ] **VAL-017** — Repetir la matriz inferior con iOS 1.3.0, Android v.1.0.4 y Flutter en cada mercado candidato. Registrar versión, caso, comportamiento observado y decisión que justifica cualquier diferencia. Dejar sin habilitar mercados sin evidencia suficiente. (REQ-003, REQ-004, REQ-005, REQ-013, REQ-019, REQ-022)
- [ ] **VAL-018** — Revisar el manifiesto Android fusionado y `AD_ID`, el informe de privacidad y archivo final iOS, el canal iOS vacío, protecciones de pantalla y exclusión de grabación de sesiones. Revisar el tratamiento de datos de integración con analítica desactivada. (REQ-007, REQ-020, REQ-021, REQ-022)

| Caso de paridad | Qué comparar | Decisión si diverge |
|---|---|---|
| Guardado con y sin restricciones | Selección admitida, token y forma del resultado | D2 y D3 |
| Crédito y cuotas | Cero, una y varias ofertas, coste visible y solicitud de proceso | D3 y D4 |
| Débito y prepago | Ausencia de selector y serialización de cuotas | D4 |
| Cancelación e interrupción | Estados de campos, pantallas y ausencia de datos de tarjeta | Preservar la frontera PCI |
| Orden pendiente o respuesta perdida | Resultado, número de envíos y conciliación posterior | D1 y D3 |

## Cobertura y comprobaciones del proyecto

- [ ] **VAL-019** — Ejecutar `./tool/verify.sh` antes de implementar y nuevamente para cada entrega. Comprobar formato, análisis de paquete y ejemplo, pruebas con cobertura, validación del paquete publicable, pruebas Android y compilaciones de producción Android e iOS en entornos preparados. Al implementar cada modalidad, comprobar que el archivo publicable contiene sus fuentes y que el ejemplo puede resolver los imports desde el paquete distribuido. `--without-native` solo sirve para iterar. (REQ-001, REQ-021, REQ-022)
- [ ] **VAL-020** — Confirmar al menos 80 % de líneas independientemente en `domain`, `core_methods` y `pci`. Reportar `checkout` aparte con objetivo propuesto del 80 %. El umbral nuevo no forma parte del control actual. Revisar expresamente los casos de PCI y procesamiento incierto aun cuando se alcance la cobertura. (REQ-007, REQ-014, REQ-016, REQ-022)

## Alineación y revisión final

- [ ] Cada requisito entregado tiene tarea, prueba y evidencia. Toda diferencia aprobada queda vinculada a su decisión.
- [ ] El paquete mantiene el único punto público de entrada, las firmas anteriores y el ejemplo funcional. La guía explica credenciales, tokens, estados, recuperación y limitaciones PCI.
- [ ] Se han revisado documentación de API, README, ejemplo y registro de cambios. No hay credenciales, datos reales ni respuestas sensibles en archivos o informes.
- [ ] Si se revisa solo `CardSave`, ejecutar los casos compartidos y de guardado. En pruebas mixtas documentar qué parte queda pendiente hasta `CardTransaction`.
