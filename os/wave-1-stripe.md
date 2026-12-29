# Wave 1 — Pulso Stripe a MRR

Estado: la detección quedó en código el 13-10-2026. El envío sigue detenido. Fecha: 2026-10-13.

Flujo: bloqueos de cobro y recuperación de checkouts Premium de Salvazion.

Por qué este y no otro. Es el único producto con ingreso recurrente nativo, US$49 al mes o US$468 al año, según `Salvazion/docs/billing-premium.md`. El 11-10 ya había checkouts abiertos, así que el problema medido era la conversión, no la ausencia de demanda. Las reglas son claras. Es medible, reversible y de baja exposición regulatoria. Kaenz y Mapucoin se arreglan antes de empujarlos. Investor, token y narrativa quedan subordinados al MRR. Stripe es la fuente de verdad del dinero.

Human Owner: Cristian Cortés Fernández, CEO y CAIO. Contrapeso: Beatriz Isler. Cola humana con SLA de 24 h.

## Qué ya corre

El webhook de Premium escribe un `checkout_pulse` en `product_events` cuando una sesión se paga, vence o el cobro falla. El tablero de fundadores muestra esos tres conteos de 7 días. El rastro no guarda correo ni el enlace de recuperación. Nadie envía el correo de recuperación: eso sigue siendo decisión humana.

Kaenz y Mapucoin cierran la reserva cuando Stripe avisa que el checkout venció, y no tocan una reserva pagada. Mapucoin, si Connect no está listo, deja el cargo en la plataforma (`payout_mode=platform`). No gira un pago manual.

## Por qué el agente sigue apagado

Los Cuatro Pilares están bajo 3, salvo la cola humana, que no tiene SLA. La regla del marco: ninguna clase nueva de agente hasta que Trusted Evals, Searchable Logs, Granular Rollback y Human Review Queue estén en 3 o más. GOVERN tiene que existir al menos en modo solo alerta, con kill switch probado.

Preguntas 5, 6, 7 y 8 del diagnóstico de borde, aplicadas a este flujo aunque el modo sea Direct:

| # | Pregunta | Color | Por qué |
| --- | --- | --- | --- |
| 5 | Fuga | Rojo | El envelope no está escrito. El permiso no se impone fuera del modelo. |
| 6 | Identidad de la carga | Rojo | No hay credencial corta, revocable y por acción. |
| 7 | Reversibilidad | Rojo | Lo enviado no se deshace. No hay rollback granular del mensaje ni del cargo. |
| 8 | Responsabilidad humana | Ámbar | El dueño está nombrado. Falta el proceso escrito de supervisión antes del arranque. |

Un rojo en 5, 6, 7 u 8 detiene el build. Hay tres rojos. El build está detenido.

## Manifiesto de datos

Borrador. Paso 3 incompleto hasta que cada fila tenga dueño de dato confirmado por un fundador. Si no se puede decir para qué hace falta el campo, el flujo no lo recibe. No hay fork de Stripe ni de Supabase.

| Fuente | Para qué | Lee o escribe | Sensibilidad | Retención en memoria del agente | Dueño del dato |
| --- | --- | --- | --- | --- | --- |
| Stripe Checkout Session | Ver sesiones abiertas o vencidas y cuadrarlas | Lee | Cobro. Sin datos espirituales ni de salud | Solo el id, el estado, el monto y la marca de tiempo, ligados al correlation ID | Por confirmar. Propuesto: Cristian |
| Stripe Subscription y Invoice | Saber si el Premium quedó pagado | Lee | Cobro | Id, estado, monto. Sin copiar el customer completo | Por confirmar. Propuesto: Cristian |
| Stripe Customer email | Contactar solo a quien ya pasó por Checkout | Lee | Contacto | El email dura lo que dura el borrador. No se usa para entrenar | Por confirmar. Propuesto: Cristian |
| Evento de bloqueo (dominio, Stripe, Workspace) | Alertar en menos de 1 h | Lee | Operación | 30 días en el log de la empresa | Por confirmar. Propuesto: Cristian |
| Borrador de contacto | Cola humana | Escribe un borrador. No envía | Contacto | Hasta que el humano resuelve. Después queda el correlation ID, no el cuerpo, salvo que el humano lo archive | Cristian, como revisor |

Acceso y entrenamiento son contratos distintos. Este flujo no autoriza a ningún proveedor a entrenar con sesiones de Checkout, correos ni logs.

Seis Preguntas, todavía abiertas para cada objeto de la tabla: qué es, quién lo afirma, cómo se puede usar, en qué términos legales, qué pasa si está mal, y cómo se disputa. Sin esas seis respuestas firmadas, el manifiesto no cierra el Paso 3.

## Corrida en paralelo

14 días en sombra, al lado del scoreboard manual. No reemplaza el scoreboard el día 1.

Alimentos de arranque en frío:

1. Replay de las sesiones de Checkout que Stripe todavía conserve.
2. Sombra: el agente propone y el humano sigue decidiendo.
3. Cada corrección humana se guarda. Es el dato de entrenamiento de más valor, y es de la empresa.
4. Casos de borde sintéticos: checkout vencido, dominio caído, email sin consentimiento, intento de WhatsApp, texto que llame inversión al token.

La prueba de que el flujo es real: la tasa de override humano baja semana a semana. La semana 1 es la base. Si no baja, es automatización con una caja de chat.

## Criterios de éxito, definidos antes de arrancar

Se miden cuando el build deje de estar detenido.

1. El 100% de las sesiones de Checkout abiertas o vencidas se detectan en menos de 24 h, con correlation ID, y cuadran con Stripe.
2. Cada bloqueo que corta el cobro se alerta en menos de 1 h.
3. El 100% de los borradores pasa el linter: cero WhatsApp, cero llamadas, cero links envueltos, cero duplicados. Solo se contacta a quien tenga consentimiento capturado en Stripe Checkout.
4. El 100% de los borradores se resuelve en la cola humana en 24 h o menos.
5. La tasa de override baja semana a semana.
6. El primer pago Premium queda atribuido con su correlation ID.

Si los seis se cumplen, se depreca el scoreboard manual de ese flujo. No se abre un segundo flujo en la misma ola.

## Spec que falta antes del encendido

Ocho propiedades, sin agente hasta llenarlas: Purpose, Autonomy Tier, Permission Envelope, Memory Boundary, Escalation Rules, Eval Suite, Telemetry con correlation ID, Reusability Scope. El Autonomy Tier de esta ola es recomendar con contexto. No ejecuta el envío ni el cargo. El humano sigue siendo la llamada final. Cada corrida emite un decision trace aunque el humano decida: qué leyó, qué regla aplicó, qué excepción invocó, quién aprobó, qué se escribió de vuelta.
