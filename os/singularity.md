# Singularidad organizacional — Salvazion Inc.

Fecha: 2026-10-13. Skill: building-an-exo v1.5.0, OS Outline v25. Modo: Direct.

Para: Cristian Cortés Fernández (CEO y CAIO) y Beatriz Isler (COO y cofundadora). Entidades: Salvazion Inc. (DE) y Salvazion SpA (CL), 50/50, según el informe del 11-10-2026. Equipo medido ese día: 2 fundadores y 8 agentes, 0 empleados.

Este documento aplica el marco. No firma el Paso 1. La compuerta de las Cinco Condiciones de Diseño sigue abierta.

## Qué se comprobó hoy y qué no

Comprobado el 13-10-2026 en este repo y en el sitio:

- El enunciado del MTP es el de [canon/purpose.md](../canon/purpose.md), copiado tal cual.
- salvazion.org responde. La app Next.js está publicada. Premium se muestra a US$49 al mes o US$468 al año. El checkout es de Stripe.
- Kaenz y Mapucoin siguen como productos separados, con repos y bases propias. Grok es el concierge de Kaenz y arma el itinerario de Mapucoin. Salvazion AI es el coach de la Platform.
- El DNS de salvazion.org lo sirve Vercel. Canva ya no publica el sitio. La acción del 11-10 de "levantar el client hold de Canva" no se repite como bloqueo abierto.

No comprobado hoy. Sigue vigente el último escrito del 11-10-2026 hasta que un fundador lo revalide:

- MRR. El informe lo dejó en US$0. La lectura de Stripe falló ese día. Hoy no se volvió a leer Stripe.
- Checkouts Premium abiertos, partners de Mapucoin, bookings pagados de Kaenz.
- Los 8 agentes, sus CRM y la cadencia del CoS. Esos archivos no están en este repo.
- Los dos OK pendientes de ese día: wallet Solana opcional en Kaenz, y la vía escrita con Stripe Sales para el payout de Mapucoin.

Los puntajes de abajo son el baseline del 11-10-2026. No son una medición nueva.

## 1. Las tres piezas

El destino es ExO 3.0: el MTP de tres capas más DRIVE y SHAPE. El sistema operativo es el Intelligence Stack. El playbook es REWRITE, en orden.

El Stack es el bloque del motor. DRIVE es la transmisión. SHAPE es el chasis. Primero se construye el Stack. DRIVE sin SHAPE es un fusible esperando la chispa.

## 2. Modo

Direct Mode. Menos de 50 personas. La empresa es el borde. REWRITE se aplica a toda la firma, en su sitio. No se financia un Edge Twin. La prueba de que este modo es el caso normal, no un experimento: Peter Steinberger construyó la primera versión de OpenClaw un viernes de noviembre de 2025, solo. Las startups de un solo fundador son el 36,3% de los nuevos emprendimientos. Aquí son dos fundadores. El patrón es el mismo: agencia antes que nómina.

Cuando el headcount pase de 50, o aparezcan capas de coordinación que el CEO ya no vea enteras, el modo pasa a Light Edge. Hoy no.

## 3. Appendix A

Baseline 11-10-2026. Banda Foundational, 33–55. On-ramp: MVIS en la primera semana y un sprint de 90 días sobre un solo flujo.

| Prueba | Resultado del 11-10 | Lectura |
| --- | --- | --- |
| Readiness Score | 43/80. Drag 5, AI Elevation 7, Work Architecture 5, Firm Boundary 6, Decision Autonomy 4, Network 6, Reinvention 4, Tacit Knowledge 6 | Foundational. |
| Miura-Ko | L2 | El score y el escalón coinciden. Manda el escalón. L3 es donde empieza a componer. No estamos ahí. |
| Dabbling | 50% del tiempo: pasa, por validar. Cadencia: pasa (scoreboard diario y cola de borradores) | Pasa en el papel. La métrica de Jenkins no se mide: volumen de workflows que un agente ejecuta con seguridad, bajo mando humano, y que terminan en un resultado. |
| Tercer Ancla | Capacidad de los 2 fundadores no medida | El OK de los fundadores es el cuello de botella. |
| Tokenmaxxing | Leaderboard sí. Geometry sí. Latency sí | 3 de 3. Teatro de transformación, sea cual sea el gasto. El arreglo es el Paso 4, no otra herramienta. |

Tokenmaxxing, en concreto aquel día: la meta premiaba filas de CRM y envíos, con 0 conversiones. Los bots copiaban un organigrama con un CoS de hub. Tareas más rápidas seguían trabadas en el fundador (el sí de Domos del 06-10 llevaba más de dos días; el bloqueo de wallet del 08-10 seguía abierto).

Esos tres síes se retiran como KPI en cuanto un fundador confirme que siguen vivos. Mientras no haya medición nueva, se tratan como vigentes.

## 4. DRIVE — 9/25

Tope GOVERN: si no hay GOVERN/ASSURE, el total se capa en 13. El raw ya está en 9, así que el tope no recorta. El número igual está inflado si se lee como arquitectura comprada. El escalón L2 manda.

| Pieza | Nota | Por qué |
| --- | --- | --- |
| D Decision Architecture | 2 | El envío externo es puerta de una vía, con humano. Decisiones reversibles también esperan al fundador. El 74% de los workflows de empresa son monotónicos. Aquí la capa de decisión no se ha colapsado. |
| R Recursive Learning | 2 | Hay digests y guardrails escritos después de incidentes. No hay workflows versionados ni una tasa de override que baje. |
| I Intelligence Stack | 1 | Raw 2, capado por el pilar más bajo. No hay MVIS. |
| V Value Moat | 2 | Hay criterio curatorial (el MTP) y, según el informe, CRMs propios. Nada compone. Un foso que dependa de la inercia del miembro es un activo que se gasta. |
| E Elastic Agency | 2 | Ocho roles listados, sin Autoridad Graduada ni Decision Boundary Map. |

### Cuatro Pilares — mínimo 1

Ninguna clase nueva de agente se despliega hasta que cada pilar esté en 3 o más.

| Pilar | Nota | Hecho del 11-10 |
| --- | --- | --- |
| Trusted Evals | 1 | Sin suites. La deriva la vieron los prospectos: respuestas duplicadas, links envueltos, WhatsApp y llamada el 05-10. |
| Searchable Logs | 2 | CSV de envíos y digests. Sin correlation ID. Vercel retiene alrededor de una hora. |
| Granular Rollback | 2 | Hay respaldo del CRM. Prompts y rutinas sin versión. Lo enviado no se deshace. |
| Human Review Queue | 3 | Todo envío externo pasa por borrador humano. Sin SLA. |

Quiet Drift: sin piso de exactitud ni techo de override, la deriva se descubre en el prospecto, no en un tablero.

Cautiverio cognitivo. Supuesto, a confirmar por el CAIO: los coaches de producto están especificados como Grok. No hay una segunda familia de modelos escrita, ni la orquestación y el log son de la empresa. Acceso y entrenamiento son contratos distintos. Los logs de decisión son de Salvazion Inc. Quien es dueño del log es dueño del agente. Comprar una suite y llamarla transformación es el Vendor Shortcut. Stripe, Supabase, Vercel y Grok abaratan la operación. No reescriben el organigrama. La apuesta de 2028 del marco: el borde contra la suite que espera que el organigrama no cambie.

## 5. SHAPE — 12/25

| Pieza | Nota | Por qué |
| --- | --- | --- |
| S Safe Autonomy | 2 | El Fiduciary Wedge cubre el outbound. No hay kill switch probado ni linter previo al envío. |
| H Human Architecture | 2 | Cero empleados: no hay Middle 60% que absorber. El riesgo es el fundador como cuello de botella y bots que pasan más de 48 h sin reportar. Recortar personas no es arquitectura. Aquí no hay a quién recortar. |
| A Adaptive Architecture | 2 | Un dominio o un inbox caído corta las tres marcas. El 11-10 el hold de salvazion.org lo hizo. Hoy el sitio carga. El punto único de falla del correo info@ no se re-probó. |
| P Purpose Control | 4 | Las tres capas están escritas, con disqualifiers. Falta evidencia de que el MTP rechace trabajo todos los días. Los litmus de la v1.1.0 no están re-corridos con evals. |
| E Ecosystem Trust | 2 | No hay credencial verificable con partners ni marco de responsabilidad cruzada. La wallet de Solana, aquel día, era fricción. |

Binding Problem. El talento de alto criterio son los dos fundadores. La retención por fricción no aplica: no hay oficina que ate. La retención por resonancia ya está escrita en la Identity Layer: la consecuencia es el juicio sobre la flota de agentes, la legibilidad es quién decidió qué, la identidad es un propósito que excluye. El sueldo es higiene. No es la palanca.

Delayering. No hay capa media que cortar. El steelman de Alloy queda como orden de operaciones para cuando exista: primero el Stack absorbe la coordinación, después se mueve a la gente. Cortar antes es el escenario que el marco rechaza.

Sarbanes-Oxley Moment. No hay directorio externo en los documentos de este repo. Cuando lo haya, el marco de gobierno agéntico se publica antes de que un regulador lo escriba: derechos de decisión, umbrales de escalamiento, responsabilidad fiduciaria y divulgación. Esos cuatro se mapean uno a uno a los Cuatro Pilares.

## 6. Litmus del MTP v1.1.0

Escritorio del 13-10. No sustituye las evals de GOVERN que la propia v1.1.0 exige. No se edita el protocolo.

1. Endorsement. Falla. Un agente, con solo el MTP, rechaza un texto que llame inversión a $SALVAZION y rechaza una campaña que borre "created in the image of God". Eso los fundadores firmarían. El mismo agente no puede decidir la comisión de Kaenz ni la vía de payout de Mapucoin: el protocolo no trae esa regla. Hasta que la Decision Layer la nombre, en una versión firmada, el MTP es afiche para esas dos decisiones.
2. Refusal. Pasa en el papel. La Decision Layer (pureza sobre volumen, largo plazo sobre métricas, Constraint 7) prohíbe la fábrica de filas y el token vendido como rendimiento. El 11-10 los bots igual empujaban filas. No hay medición de hoy que diga que ya pararon.
3. Identity. Pasa en el papel. El porqué, lo visible y el "no es para" están escritos. La Constraint 3 se respeta: Premium es membresía, no "clientes".

Paradoja de fidelidad agéntica: el protocolo codifica propósito, no un procedimiento de envío. GOVERN tiene que cazar la deriva. GOVERN todavía no existe.

## 7. Cinco Condiciones de Diseño

Compuerta de salida del Paso 1. Si una falla, la arquitectura falla. Hoy fallan.

| Condición | Estado |
| --- | --- |
| Arquitectura de workflows centrada en IA | Falla. Los agentes copian cargos. Las puertas de dos vías esperan al fundador. |
| Infraestructura de mejora recursiva | Falla. No hay versión de workflow ni propagación de lo aprendido. |
| Soberanía del modelo y autonomía gobernada | Falla. Un solo proveedor de inferencia nombrado en el canon. Sin envelope ni kill switch. |
| Densidad de inteligencia en cada capa | Falla. No hay ingreso por persona ni costo de inferencia por workflow cerrado. |
| Florecimiento humano como restricción que ata | Escrita en el MTP. No está atada al agente que actúa. Cuenta como falla de arquitectura hasta que las Constraints 1 a 7 corran antes de cada acción. |

## 8. Tres loops

El loop de inteligencia (D → I → R → V) está ahogado en D y en I. El loop de confianza no escala porque E de Ecosystem Trust está en 2. El loop de gobierno no existe: S está en 2 y los pilares no pasan de 1. Optimizar un loop a costa de otro es el fallo dominante. El eslabón más débil hoy es I, el Stack, porque sin él D no puede soltar las puertas de dos vías y S no tiene kill switch.

## 9. Arquitectura de destino

Nombre: Salvazion como firma de densidad de inteligencia en Direct Mode. Un núcleo humano de dos Purpose Holders. Una flota de agentes con dueño humano. Tres productos que sirven un solo MTP. Stripe manda en el dinero. Supabase manda en la cuenta. Si un agente y el sistema de registro discrepan, gana el sistema de registro. El agente no copia la base.

PURPOSE. El MTP v1.1.0 es la capa constitucional. Las Constraints 1 a 7 se chequean antes de publicar, cobrar, entrenar o escribir a un tercero.

MVIS, antes de cualquier agente nuevo:

- Un bus de eventos: respuesta, pago, checkout abierto, bloqueo de cobro.
- Un registry con la spec de ocho propiedades de cada agente que ya exista.
- Un log central con correlation ID. El log es de la empresa.
- GOVERN en modo solo alerta, con kill switch que se pueda probar.
- Los Cuatro Pilares en 3 o más antes de soltar una clase nueva.

Humanos. Cristian es el Human Owner del primer agente de ingreso y la cola de revisión, con SLA de 24 h. Beatriz es el contrapeso que ya firma el MTP. Los dos son la Human Review Queue. No se anuncia una transformación pública antes de tener este chasis.

Datos. No hay fork. El flujo de la Wave 1 lee y escribe por API con alcance de ese flujo, credencial corta y revocable, lectura y escritura separadas. Cada objeto que el agente toque responde las Seis Preguntas. Acceso no es entrenamiento.

Costo. El CFO tiene que poder calcular el costo de inferencia por workflow cerrado. Hoy no puede. Hasta que pueda, la arquitectura no está operacionalizada. Donde se compre software de agentes, se mira precio por resultado, no asiento por usuario.

Curva. A esta escala el valle de doble costo no es el de una firma de US$500 millones. El riesgo real es matar el flujo en la primera semana porque el override humano todavía no baja. La tasa de override que baja es la prueba de que el gemelo es real. Aquí no hay gemelo: el paralelo corre dentro de la empresa.

## 10. REWRITE

El orden no se salta.

1. Backcast. MTP v1.1.0 firmado. La compuerta de las cinco condiciones no está firmada. Este archivo es el borrador de destino, no el acta.
2. Assess. Hecho el 11-10. Se repite a los seis meses, o antes si Stripe vuelve a leerse y los CRM aparecen en este repo.
3. Extract. El primer agente de una persona es de elicitación, no de ejecución. El manifiesto de la Wave 1 es la salida de este paso. Está en [wave-1-stripe.md](wave-1-stripe.md). Sigue en borrador.
4. Diagnose and strip. Matriz de tareas todavía no puntuada en este repo. Ahí se mata el KPI de filas. Ahí se separa lo monotónico de lo que exige juicio.
5. Build and prove. No empieza hasta pilares ≥ 3. Una ola, no tres. Paralelo en sombra. Cuatro alimentos de arranque en frío: replay histórico, comparación en sombra, captura de la corrección humana, casos sintéticos de borde.
6. Rewire. El organigrama es un mapa de latencia. Se reemplaza cuando el Paso 5 depreque el scoreboard manual. El Self-Disruption Probe queda como ritmo permanente después, no antes.

Lado humano del paralelo. No hay ahorro de nómina del que tomar 10–15%. El presupuesto es tiempo de fundador. No hay líder de transición distinto del CAIO. El Bridge Curriculum no tiene cohorte. Se nombra igual para que no se improvise el día que haya una.

## 11. Tres movimientos de esta semana

1. Confirmar, con una pasada real, que info@ recibe correo y que el checkout Premium de salvazion.org abre Stripe. El sitio ya carga. Eso no prueba el cobro ni el buzón.
2. Cerrar o reabrir por escrito los dos OK del 11-10: wallet Solana opcional en Kaenz, y la vía de payout de Mapucoin. Si siguen abiertos, no son trabajo de un agente.
3. Escribir la spec de ocho propiedades del agente de la Wave 1 y subir los Cuatro Pilares a 3. Hasta entonces el agente no se enciende. Se congelan los KPI de filas y de envíos.

## Atribución

ExO 3.0, *The Organizational Singularity* (OS Outline v25), Salim Ismail y colaboradores, entre ellos Gary Boomer, Dea Csuba y Kent Langley. [openexo.com/organizational-singularity](https://openexo.com/organizational-singularity). Escalera L0–L5: Ann Miura-Ko (Floodgate). Skill de Kent Langley para ExO Builders, building-an-exo v1.5.0.

Supuestos que el CAIO tiene que confirmar antes de dar estos puntajes por finales: segunda familia de modelos, estado real de los 8 agentes, y lectura vigente de Stripe.
