# MercadoPagoCheckout para Flutter · Tareas propuestas

> Feature ID: 004
>
> Phase: v0.2 (candidata)
>
> Status: draft
>
> Source: [requisitos](requirements.md) y [plan](plan.md)

## Cómo leer la lista

Esta secuencia describe trabajo futuro. Todas las tareas permanecen abiertas. `[P]` indica trabajo independiente una vez resueltas las dependencias. Cada entrega debe poder probarse con sus propios datos de referencia.

## Fase 1 · Decisiones y base compartida

- [ ] **TASK-001** — Resolver y registrar D2 a D5 por modalidad dentro del alcance definido en D1. Delimitar mercados iniciales, modelo de resultado, exclusiones y alcance autorizado. Obtener ejemplos sanitizados de inicialización, BIN y errores del BFF para guardado. Dejar explícitos los puntos de transacción pendientes. (REQ-001, REQ-003, REQ-004, REQ-006, REQ-019, REQ-022)
- [ ] **TASK-002** — Después de la aprobación correspondiente, establecer la línea base de verificación del proyecto. Diseñar los tipos públicos de guardado y resultados sellados de checkout. Probar compatibilidad con programas existentes de Core. (REQ-001, REQ-002, REQ-003, REQ-005, REQ-021)
- [ ] **TASK-003** [P] — Preparar el adaptador HTTP y modelos internos de inicialización y detección para guardado. Aislar autenticación, tiempos de espera, codificación, caché y traducción de errores. Probar parámetros reales contra los ejemplos acordados. (REQ-006, REQ-008, REQ-017, REQ-018, REQ-019, REQ-020)
- [ ] **TASK-004** [P] — Diseñar la sesión de presentación, reserva exclusiva, revisión de selección, invalidación de intentos y finalización única. Probar cancelación, gestos, desmontaje, cambio de configuración y segundo plano. (REQ-002, REQ-005, REQ-010, REQ-011, REQ-017)

## Fase 2 · CardSave

- [ ] **TASK-005** — Integrar los campos PCI en la ruta Flutter, resolver método y emisor, aplicar exclusiones, documento por mercado y reglas de CVV. Implementar apariencia, foco, errores accesibles y localización. (REQ-005, REQ-006, REQ-007, REQ-008, REQ-011, REQ-012)
- [ ] **TASK-006** — Conectar el envío con `CoreMethods`. Inmovilizar selección, descartar tokens tardíos y producir el resultado mínimo de guardado una sola vez. Probar que jamás se procesa una orden. (REQ-003, REQ-007, REQ-009, REQ-010, REQ-011, REQ-017)
- [ ] **TASK-007** — Revisar la superficie pública e interna, diagnósticos y telemetría. Validar privacidad nativa y documentar la integración de guardado, incluyendo el traspaso del token al backend. Actualizar las exclusiones históricas de `.pubignore` para incluir únicamente los archivos nuevos de la modalidad disponible y verificar el contenido del paquete. Completar la [validación](validation.md) aplicable antes de la primera entrega. (REQ-001, REQ-003, REQ-007, REQ-020, REQ-021, REQ-022)

## Fase 3 · CardTransaction

- [ ] **TASK-008** — Dentro de los límites de D1, incorporar `MPOrder`, la modalidad y sus tipos de salida. Cerrar D3 y D4 para transacción con contratos de orden, cuotas y recuperación por mercado. Verificar qué respuestas garantizan que una operación no se inició. (REQ-002, REQ-004, REQ-005, REQ-013, REQ-015, REQ-016, REQ-019)
- [ ] **TASK-009** — Añadir el contexto autenticado a ambos GET, el importe y las opciones de financiación. Revalidar condiciones ante cambios y requerir acción explícita de pago. (REQ-004, REQ-006, REQ-008, REQ-010, REQ-012, REQ-013, REQ-018)
- [ ] **TASK-010** — Integrar un único envío de procesamiento por presentación, el mapeo del intento actual y el manejo de pérdida de respuesta, expiración y cierre forzado. Comprobar que el token de pago queda dentro del SDK. (REQ-004, REQ-009, REQ-010, REQ-011, REQ-014, REQ-015, REQ-016, REQ-017, REQ-018, REQ-019, REQ-020)
- [ ] **TASK-011** — Ampliar el ejemplo, la documentación pública y el registro de cambios. Ensayar conciliación con el backend de prueba, cotejar ambas modalidades con los SDK de referencia y completar la validación móvil y de privacidad. (REQ-001, REQ-003, REQ-004, REQ-014, REQ-015, REQ-016, REQ-020, REQ-021, REQ-022)

## Dependencias

| Tarea | Requiere |
|---|---|
| TASK-002 | TASK-001, decisiones aplicables a guardado resueltas y autorización posterior para implementar |
| TASK-003 y TASK-004 | TASK-002 |
| TASK-005 | TASK-003 y TASK-004 |
| TASK-006 | TASK-005 |
| TASK-007 | TASK-006 |
| TASK-008 | TASK-007 y autorización para implementar la modalidad de transacción |
| TASK-009 | TASK-008 y contrato transaccional confirmado |
| TASK-010 | TASK-009 |
| TASK-011 | TASK-010 |

## Criterio de cierre

- [ ] Cada requisito incluido tiene tarea, validación y evidencia asociada.
- [ ] Si se entrega únicamente guardado, no exponer API de transacción incompleta ni declarar validada la fase 3.
- [ ] Las diferencias respecto a los SDK de referencia están registradas y aprobadas. Cualquier ampliación de alcance vuelve a revisión.
