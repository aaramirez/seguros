---
titulo: "Servicio al asegurado: atención, reclamos y retención"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 09 de 16"
url: https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Servicio al asegurado: atención, reclamos y retención

*Lunes 12 de junio de 2028: Florencia necesita un certificado de su seguro de auto. Cuatro días después descubre que le cobraron dos veces la misma cuota. Este capítulo sigue lo que pasa entre la venta y el siniestro: la app, el teléfono de 24 horas, las quejas y la renovación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html.

Lunes 12 de junio de 2028, 08:15. Farmacias Ejemplo le pide a Florencia Achával un certificado de su seguro, porque a veces usa su auto para visitar sucursales. Abre la app de Seguros Ejemplo, toca «Documentos» y, antes de terminar el café, tiene un PDF con su póliza `AU-2028-104733`, la vigencia y las coberturas. El martes por la noche cambia la cuenta de Banco Ejemplo de la que se cobra la cuota. El viernes 16 mira el extracto y ve **dos cargos de 62,70**.

Entre la venta y el siniestro casi no pasa nada, y justamente por eso cada vez que pasa algo cuenta. Este capítulo sigue esos tres momentos y la pregunta que todos se hacen al final del año: ¿renueva o se va?

*Diagrama: **La semana de servicio de Florencia.** De izquierda a derecha: el lunes 12 pide el certificado por la app y lo recibe solo; el martes 13 cambia su cuenta de débito; el jueves 15 se cobran dos cuotas; el viernes 16 llama al 0800-555-0300 y el miércoles 21 recibe la devolución. Las cajas de abajo dicen qué sistema actuó.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-1))

## El cliente que casi nunca escribe: por qué cada contacto cuenta el doble

Un banco ve a su cliente muchas veces al mes. Una aseguradora, casi nunca: se firma, se paga la cuota por débito y, con suerte, no vuelve a saber de ti hasta la renovación. Muchos asegurados no tienen un siniestro en todo el año.

De ahí sale una consecuencia incómoda. Si una persona tiene **dos contactos al año**, cada uno pesa la mitad de todo lo que sabe de ti. Una llamada con espera larga, un certificado que tarda tres días o un cobro mal explicado no se diluyen entre cien experiencias buenas: son la experiencia.

> **Imagínalo así.** El seguro es como el extintor del edificio: nadie piensa en él hasta que lo necesita. Pero si la única vez que lo descuelgas está sin presión, ya no confías en ninguno.

La atención tampoco es un gasto aparte del negocio. Llega antes que el siniestro, deja datos (qué preguntan, qué no entienden, qué falla) y decide buena parte de la renovación.

## Autogestión: certificados, pagos y cambios en el portal y la app

La **autogestión** (*self-service*) es que el cliente haga solo lo que antes pedía a una persona. No es poner más botones: es que la app tenga acceso, al instante, a la misma verdad que el agente. Tres cosas que Florencia puede hacer sin hablar con nadie:

- **Certificado** (*certificate of insurance*): un documento que prueba que hay una póliza vigente, con sus coberturas y fechas. La app lo genera desde los datos del **sistema de administración de pólizas** (PAS, *Policy Administration System*) con una plantilla y un código para verificarlo.
- **Pagos:** ver las cuotas, pagar una vencida o cambiar la cuenta de débito. Aquí el dato vive en el sistema de **facturación y cobranza** (*billing*).
- **Cambios:** actualizar el teléfono o el correo es simple; cambiar de auto es un endoso, con precio nuevo, como se vio en [el ciclo de la póliza](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html).

El detalle que separa un buen portal de uno malo es **qué se puede cambiar solo**. Cambiar la cuenta de cobro toca dinero, así que pide más comprobación que ver un certificado: por ejemplo, aprobar en la app con la huella. Es la misma regla de cualquier canal digital: **la comprobación sube con el riesgo**.

Por dentro, la app no escribe en las tablas del *core*. Llama a una **interfaz de programación** (API, *Application Programming Interface*) que valida el permiso, ejecuta la operación y deja un registro de quién hizo qué. El *core* antiguo de Seguros Ejemplo, del año 2012, procesa mucho en la noche, así que algunos cambios se ven «al instante» en la app, pero entran al sistema de cobranza más tarde. Ese desfase es el que causó el problema del jueves 15.

## El centro de contacto, la mensajería y la asistencia de 24 horas

Cuando la app no alcanza, queda la voz. Seguros Ejemplo tiene una línea, **0800-555-0300**, que no contesta su propio personal: la atiende **Contacto Uno**, un centro de contacto tercerizado, en la cola «Seguros Ejemplo — asistencia 24 h». Quien contesta no es un empleado de la aseguradora, pero para Florencia es Seguros Ejemplo.

En esa línea conviven dos cosas muy distintas:

| Lo que pide | Urgencia | Quién actúa después |
|---|---|---|
| Asistencia: grúa, cerrajero, médico a domicilio | minutos | el proveedor de asistencia, que se envía al lugar |
| Aviso de un siniestro | horas | el área de siniestros |
| Póliza, cuota, certificado, queja | días | atención y cobranza |

Por eso el menú de voz (el **IVR**, *Interactive Voice Response*) pregunta primero por la urgencia y manda la emergencia a una cola con prioridad. Cómo se reparten las llamadas, con habilidades y prioridades, está en [ACD y distribución de llamadas](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html), y el camino completo de una llamada, en [La llamada de punta a punta](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html).

La mensajería (WhatsApp, chat web) sirve para preguntas que no corren prisa y que se pueden contestar con calma; el asistente automático responde lo simple y pasa el resto a una persona con el resumen. Cómo se unen los canales en una misma historia está en [Omnicanalidad](https://aaramirez.github.io/call-center/10-omnicanalidad.html).

*Diagrama: **La llamada del viernes 16.** Cuatro participantes: Florencia, el IVR de la línea 0800-555-0300, la agente de Contacto Uno y los sistemas de Seguros Ejemplo. ① Florencia llama. ② El IVR reconoce su número y pregunta si es una emergencia. ③ Entra a la cola de pagos. ④ La agente pide la ficha. ⑤ Los sistemas devuelven su póliza y los dos cargos de la cuota 6. ⑥ La agente abre un caso y ⑦ le da el número y el plazo.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-2))

El tercerizado solo sirve si ve lo mismo que la aseguradora. La agente necesita, en una pantalla, la identidad ya validada, las pólizas, las cuotas y los casos abiertos. Sin eso, Florencia cuenta su historia tres veces. Ese puente entre la central telefónica y la ficha se llama **CTI** (*Computer Telephony Integration*, integración de telefonía y computadora), y se ve en [CTI y ficha del cliente](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html).

> **Laboratorio interactivo: Viaje de servicio: tres trámites, seis canales**
>
> Florencia necesita un certificado, cambiar su cuenta de débito y reclamar un cobro duplicado. Elige el canal para cada cosa. Antes de calcular, apuesta cuál de los tres le costará más a la aseguradora y luego mira tiempos y costos, que son simulados.
>
> Costos y minutos simulados.
>
> Se usa en la página: https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-lab-1

## Quejas, reclamos, el defensor del asegurado y los plazos que fija el supervisor

Ojo con las palabras. Una **queja** o **reclamo** (*complaint*) es una expresión de disconformidad con el producto o el servicio. No es lo mismo que un **siniestro** (*claim*), el pedido de pago por algo asegurado, aunque en algunos países se les llame igual. La asociación internacional de supervisores de seguros, la **IAIS** (*International Association of Insurance Supervisors*), los distingue así en su principio básico de seguros (**ICP**, *Insurance Core Principle*) 19.11, sobre conducta, y pide que las aseguradoras los registren, respondan sin demoras injustificadas, informen al cliente y analicen las causas que se repiten.

Lo de Florencia es un reclamo. Así ocurrió, y vale la pena mirarlo porque es un problema de sistemas:

- **Lunes 12:** cobranza genera el archivo de cargos de las cuotas que vencen el 15 y lo manda a Banco Ejemplo, con la cuenta vieja.
- **Martes 13:** Florencia cambia la cuenta en la app. El sistema, al ver un mandato nuevo, genera otra vez el cargo pendiente, ahora con la cuenta nueva, **sin anular el que ya había enviado**.
- **Jueves 15:** el banco ejecuta los dos.

*Diagrama: **Cómo se cobra dos veces la misma cuota.** Tres participantes: la app, el sistema de cobranza y Banco Ejemplo. ① Cobranza envía el archivo con la cuota 6 y la cuenta vieja. ② La app registra la cuenta nueva. ③ Cobranza genera un segundo cargo de la cuota 6. ④ El banco debita los dos el 15. Abajo, la corrección: identificar cada cargo por póliza y número de cuota, y anular el anterior antes de emitir el nuevo.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-3))

La falla se evita con una **clave única** por cargo, póliza más número de cuota, y una operación que se pueda repetir sin efecto doble, lo que en sistemas se llama ser **idempotente** (*idempotent*). Con la corrección, el cambio de cuenta anula la instrucción anterior y, si ya no se puede anular, no emite otra: deja el cambio para la cuota siguiente.

El caso se resuelve el **miércoles 21 de junio**: la devolución de 62,70 vuelve a la cuenta nueva, con un mensaje que dice por qué pasó. Cumplir rápido y explicar la causa pesa más que la compensación.

### La escalera y los plazos

No todo termina en la primera respuesta. Cada país pone la suya. En el país ficticio de este curso, la **Superintendencia de Seguros** fija estos plazos (son inventados para el ejemplo): acuse de recibo en 2 días hábiles, respuesta en 15, y si el cliente no queda conforme puede ir al **defensor del asegurado** (*insurance ombudsman*), una instancia independiente de la aseguradora que responde en 30 días. Después quedan la Superintendencia y los tribunales. La IAIS pide que existan mecanismos independientes de resolución de disputas que sean simples, baratos y accesibles (ICP 19.11.9).

*Diagrama: **La escalera de una queja.** Cuatro peldaños, de abajo hacia arriba: atención (resuelve la mayoría), reclamo formal con número y plazo, defensor del asegurado, y Superintendencia o tribunales. Cada peldaño cuesta más que el anterior y tarda más; el costo de una queja bien resuelta abajo es una fracción de la que llega arriba. Los plazos son los del país ficticio del curso.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-4))

El sistema que sostiene esto es un gestor de casos: número único, categoría, fecha de ingreso, reloj de plazos con alerta, historia de cada respuesta y la causa raíz. Sin reloj, el plazo se incumple por olvido; sin causa raíz, el mismo error vuelve con otro nombre. El reporte de reclamos al supervisor sale de esa misma base, y se ve en [Regulación y cumplimiento](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html).

### Práctica (en el navegador): Las reglas de quejas en el documento de la IAIS

Abre el [documento de principios de la IAIS (ICPs y ComFrame, en inglés)](https://www.iais.org/uploads/2026/11/IAIS-ICPs-and-ComFrame-November-2026.pdf) en el navegador.

1. Con la búsqueda del visor (Ctrl+F o Cmd+F), escribe `19.11` y lee del 19.11.1 al 19.11.9.
2. Haz una tabla de dos columnas: lo que pide la IAIS y lo que ocurrió con el reclamo de Florencia (registro, respuesta, aviso al cliente, análisis de causa, instancia independiente).
3. Busca `19.9` (atender la póliza hasta que termine) y anota qué obliga a informar durante la vigencia.

**Qué observar:** la lista es de resultados, no de pantallas: no dice qué sistema usar, pero cada punto exige un dato guardado (cuándo entró, qué se respondió, por qué pasó). Si el documento tiene otra fecha cuando lo abras, los números de principio suelen ser los mismos; comprueba el texto.

## Retención: por qué se va un cliente, la oferta de renovación y la persistencia en vida

La **retención** (*retention*) es la parte de la cartera que sigue contigo; lo contrario es el **abandono** (*churn* o *lapse*). En autos, casi todo se decide una vez al año, en la renovación; en vida, cada mes que el cliente paga o deja de pagar.

La retención anual de Seguros Ejemplo cambia según por dónde entró el cliente, de 68 % en afinidad a 88 % con agentes propios, como se ve en [Canales y distribución](https://aaramirez.github.io/seguros/08-canales-y-distribucion.html). ¿Por qué se va alguien? Casi siempre por una mezcla de:

- **precio:** la prima de renovación sube y el comparador ofrece menos;
- **un siniestro mal atendido:** espera larga, pago menor de lo esperado y sin explicación;
- **contactos sin resolver:** la queja que nadie cerró o el cobro duplicado;
- **cambios de vida:** vendió el auto, se mudó o ya no puede pagar.

La oferta de renovación de Florencia llega para el lunes 15 de enero de 2029. Desde agosto, cuando cambió de auto, su prima neta anual es 912,00. Sube 6 % por el costo de los repuestos y baja 8 % por la app de manejo: 912,00 × 1,06 × 0,92 = **889,38**. Es un 2,5 % menos que lo que paga hoy, y como el choque del 9 de mayo no fue culpa suya, no pierde la bonificación. Con el impuesto son 978,32 al año, unas 81,53 al mes. El sistema de renovación envía el precio un mes antes, hacia el 15 de diciembre, por la app y el correo; si se renueva, la nueva vigencia va del 15 de enero de 2029 al 15 de enero de 2030 y la póliza conserva su número.

En vida se mira la **persistencia** (*persistency*): de las pólizas vendidas, cuántas siguen vigentes a los 13 meses, a los 25 y así. Si de 1 000 pólizas quedan 880 al mes 13, la persistencia es del 88 % (número simulado). Es crucial porque el costo de vender se paga al principio y se recupera con los años: una póliza que se anula pronto deja pérdida.

Un ejemplo hipotético: una aseguradora sube las primas de renovación de autos de forma pareja para compensar el costo de los repuestos, mide la retención total y ve que casi no cambia. Al separar por antigüedad y siniestros, los clientes sin siniestros y con varias pólizas se han ido más que los demás: son justamente los que mejor resultado dejan. La lección es medir la retención por grupo y no solo el promedio.

> **Laboratorio interactivo: Quién se va: precio, siniestros y contactos**
>
> Antes de mover los controles, apuesta qué pierde más clientes. Luego sube el precio, empeora la atención de siniestros o deja contactos sin resolver, y mira cuánta cartera se pierde al año en una cartera de autos de 140 000 pólizas. El modelo y sus pesos son simulados.
>
> Modelo simulado: abandono base 15 %; cada punto de alza suma 0,9 y cada punto de rebaja resta 0,3; el 20 % de las pólizas tiene un siniestro al año (mal atendido, suma 30 puntos a esa persona) y el 35 % hace un contacto (sin resolver, suma 18). 140 000 pólizas de auto de 750 dólares; reemplazar una cuesta 15 % de su prima.
>
> Se usa en la página: https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-lab-2

## La vista única del cliente: todas sus pólizas, cuotas y siniestros en una pantalla

Florencia tiene en Seguros Ejemplo cuatro pólizas propias: auto, hogar (el de su apartamento hipotecado), vida (80 000, por la app) y el colectivo de salud de Farmacias Ejemplo. A ellas se suma el desgravamen de la hipoteca, que está en el colectivo de deudores de Banco Ejemplo. Pueden estar en sistemas distintos, con números distintos y hasta con su nombre escrito de dos maneras. La **vista única del cliente** (*single customer view* o *360*) es la pantalla que los junta.

*Diagrama: **La vista única de Florencia.** Arriba, los sistemas donde nace cada dato: pólizas, cobranza, siniestros, casos y contactos. En el medio, un maestro de clientes (MDM) que sabe que todos esos registros son de la misma persona. Abajo, quien la consulta: la agente de Contacto Uno, la app, el corredor y el ajustador, cada uno con lo que puede ver.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-5))

El corazón es un **maestro de datos del cliente** (MDM, *Master Data Management*): decide que «Florencia Achaval» sin tilde y «Florencia Achával» son la misma persona, y le da un identificador que los demás sistemas usan. Con él, la agente ve que el 16 de junio Florencia tiene un siniestro pagado al taller hace dos semanas (`SIN-2028-031542`) y un recobro a Seguros del Valle todavía pendiente: cuando se cobre, le devolverán su deducible de 300. Puede decírselo sin que ella pregunte.

No todos ven todo. Un corredor ve sus clientes; la agente, lo que necesita para atender; los datos de salud, solo quien tiene que verlos. Es una regla de **mínimo privilegio** y de protección de datos, que se estudia en [Cómo funciona la protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). La historia de cada póliza se guarda además para los indicadores, como se ve en [Datos y analítica](https://aaramirez.github.io/seguros/14-datos-y-analitica.html).

## Indicadores: tiempo de respuesta, resolución al primer contacto, satisfacción y tasa de renovación

Los indicadores que miran en Seguros Ejemplo:

| Indicador | Qué mide |
|---|---|
| **Tiempo de respuesta** | cuánto pasa hasta la primera respuesta, o hasta cerrar el caso. *Trampa:* un promedio que esconde los casos que tardan semanas |
| **Resolución al primer contacto** (FCR, *First Contact Resolution*) | qué parte se resuelve sin que el cliente vuelva. *Trampa:* cerrar rápido y que reabra mañana |
| **Satisfacción** (CSAT, *Customer Satisfaction*) | la nota que pone el cliente después. *Trampa:* solo contesta quien está muy contento o muy molesto |
| **NPS** (*Net Promoter Score*, índice de promotores netos) | cuántos recomendarían, menos cuántos hablarían mal. *Trampa:* sirve de tendencia, no de diagnóstico |
| **Tasa de renovación** | pólizas renovadas sobre las que vencían. *Trampa:* mezclar canales y productos |

Todos se calculan desde datos: el caso, la llamada, la encuesta y la póliza. Cómo se miden en un centro de contacto está en [Métricas](https://aaramirez.github.io/call-center/11-metricas.html).

### Práctica (en la terminal): Resolución al primer contacto y tiempo de respuesta

Con Python calcula tres indicadores con diez contactos inventados. No necesita bibliotecas: crea un archivo `servicio.py` con este contenido.

```
contactos = [  # (cliente, motivo, minutos_hasta_respuesta, resuelto_al_primero)
    ("c1", "certificado", 2, True), ("c2", "cuota", 9, True),
    ("c3", "cuota", 45, False), ("c4", "certificado", 3, True),
    ("c5", "queja", 1440, False), ("c6", "cambio", 8, True),
    ("c7", "cuota", 12, True), ("c8", "queja", 2880, False),
    ("c9", "certificado", 2, True), ("c10", "cambio", 30, False),
]
n = len(contactos)
fcr = sum(c[3] for c in contactos) / n
tiempos = sorted(c[2] for c in contactos)
media = sum(tiempos) / n
mediana = (tiempos[n // 2 - 1] + tiempos[n // 2]) / 2
print(f"FCR {fcr:.0%}  media {media:.0f} min  mediana {mediana:.1f} min")
for m in sorted({c[1] for c in contactos}):
    g = [c for c in contactos if c[1] == m]
    print(m, f"{sum(c[3] for c in g) / len(g):.0%}")
```

```
# Windows
python servicio.py

# macOS y Linux
python3 servicio.py
```

1. Mira la media y la mediana.
2. Quita las dos quejas y vuelve a ejecutar.

**Qué observar:** la media (443 minutos) se dispara por dos quejas de días, pero la mediana (10,5 minutos) casi no las ve: sin ellas, la media cae a 14 minutos y la mediana apenas baja a 8,5. Un tablero con solo un promedio engaña en los dos sentidos.

**Lo que te llevas:** retener a un asegurado cuesta menos que conseguir uno nuevo, y se gana en cada contacto, no solo en el siniestro.

> **En la práctica.** Si trabajas en servicio, antes de cerrar un caso pregunta tres cosas: ¿el cliente sabe qué pasó?, ¿queda registrada la causa?, ¿la próxima persona que lo atienda lo verá? Y si tocas un proceso de cobro, comprueba qué pasa si el cliente cambia algo mientras el archivo ya viajó.

### Pruébate

- **¿Por qué un solo contacto pesa tanto en un seguro?**
  Respuesta: Porque el asegurado casi no habla con la aseguradora: con pocos contactos al año, cada uno es una gran parte de su experiencia.
- **¿Por qué cambiar la cuenta de débito pide más comprobación que bajar un certificado?**
  Respuesta: Porque toca dinero: alguien que suplante al cliente podría redirigir cobros, mientras que un certificado es información.
- **¿Qué causó el cobro doble de Florencia?**
  Respuesta: El cargo de la cuota ya se había enviado con la cuenta vieja y el cambio generó otro con la nueva sin anular el primero.
- **¿En qué se diferencian una queja y un siniestro?**
  Respuesta: La queja expresa disconformidad con el producto o el servicio; el siniestro pide el pago por un hecho asegurado.
- **¿Cuánto es la prima neta de renovación de Florencia y cómo se calcula?**
  Respuesta: 889,38: 912,00 por 1,06 (repuestos) por 0,92 (app de manejo).
- **¿Qué mide la persistencia en vida?**
  Respuesta: Qué parte de las pólizas vendidas sigue vigente a los 13 meses, 25 meses, etc.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un mandato de débito automático y quién puede revocarlo?
   Pista: busca «direct debit mandate» y la norma de pagos de tu país.
2. ¿Qué es una tasa de abandono «ajustada» por el número de clientes nuevos?
   Pista: busca cómo se calcula el churn con altas durante el periodo.
3. ¿Qué es el defensor del asegurado en tu país y qué decisiones suyas son obligatorias?
   Pista: busca la norma del supervisor de seguros sobre el defensor o el ombudsman.
4. ¿Cómo usa una API de pagos una clave de idempotencia y cuánto tiempo la recuerda?
   Pista: busca «idempotency key».

### Para saber más

- [Principios básicos de seguros de la IAIS (ICP, en inglés)](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma de referencia
- [La llamada de punta a punta, de Cómo funciona un call center](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html) · lectura
- [Métricas del centro de contacto](https://aaramirez.github.io/call-center/11-metricas.html) · lectura
- [Omnicanalidad: chat, correo, WhatsApp y la misma historia](https://aaramirez.github.io/call-center/10-omnicanalidad.html) · lectura
