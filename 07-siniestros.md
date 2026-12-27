---
titulo: "Siniestros: el momento de cumplir la promesa"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 07 de 16"
url: https://aaramirez.github.io/seguros/07-siniestros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Siniestros: el momento de cumplir la promesa

*Martes de lluvia, 07:50: a Florencia la chocan por detrás. A las 08:05 avisa por la app, y desde ese minuto Seguros Ejemplo tiene que cumplir lo que vendió: este capítulo sigue el caso del aviso al pago, y hasta que el dinero vuelve.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/07-siniestros.html.

Martes 9 de mayo de 2028, 07:50, con lluvia. Florencia Achával va a la oficina central de Farmacias Ejemplo cuando frena en un semáforo y Benigno Sotillo la choca por detrás. Nadie sale herido, pero el parachoques quedó hundido y la compuerta no cierra. Benigno tiene su seguro en otra compañía, **Seguros del Valle**. Ella abre la app de Seguros Ejemplo y a las **08:05** envía el aviso.

Hace cuatro meses compró una promesa: una prima a cambio de que, si pasaba esto, alguien se ocupara. Hasta hoy no había vuelto a pensar en la aseguradora. Ahora la aseguradora tiene que demostrar que su promesa funciona: saber si está cubierta, mandar una grúa, calcular cuánto va a costar, guardar ese dinero en sus libros, pagar al taller y después pedirle a la otra compañía que le devuelva lo que gastó por culpa de su asegurado.

> **Imagínalo así.** Un siniestro es como una urgencia en un hospital. Primero te reciben y anotan lo mínimo (el aviso), después deciden si eres paciente de ese servicio (la cobertura), te examinan (el ajuste), apartan cama y presupuesto según lo que creen que necesitarás (la reserva), te tratan con médicos propios o de convenio (los proveedores) y al final pasan la cuenta a quien corresponde (los recobros). Si en alguna puerta nadie sabe quién sigue, el paciente espera en el pasillo.

## El siniestro como «momento de la verdad»

Un **siniestro** (*claim*, reclamación) es el hecho que la póliza cubre y que obliga a la aseguradora a responder: un choque, un incendio, una hospitalización, una muerte. La palabra también nombra el expediente que se abre para tramitarlo. En la industria se le llama el **momento de la verdad** (*moment of truth*): la prima se cobra cada mes sin que el cliente vea nada a cambio, y el siniestro es la primera vez que ve el producto.

Por eso lo que el cliente suele recordar no es la prima ni el folleto, sino cuánto tardaron, si le explicaron y si pagaron lo que entendió que pagarían. Un siniestro pequeño mal llevado puede perder una cartera de varias pólizas. Florencia tiene auto, hogar, salud colectiva y vida con Seguros Ejemplo: lo que pase con este choque afecta a los cuatro contratos.

Para la aseguradora, además, es el mayor gasto del negocio. En las cifras de 2028 de Seguros Ejemplo, los siniestros incurridos retenidos son 150 millones de dólares, el 62,5 % de la prima devengada retenida. Atender bien y pagar lo justo, ni más ni menos, no es un asunto de buena voluntad: es la cuenta más grande de la empresa.

*Diagrama: **Lo que se mueve cuando se abre un siniestro.** Un solo aviso dispara tres hilos en paralelo: el del cliente (arreglar su auto y saber en qué va), el del dinero (guardar una reserva y pagar) y el de la evidencia (qué pasó, quién tuvo la culpa, cuánto vale). El expediente del sistema de siniestros es la mesa donde se juntan los tres.* ([ver el diagrama](https://aaramirez.github.io/seguros/07-siniestros.html#07-diagrama-1))

Antes de leer cómo se resuelve, haz tú de aseguradora. El laboratorio te pone las decisiones una por una: elige y mira cuánto tarda y cuánto cuesta.

> **Laboratorio interactivo: El choque de la clienta: decide en cada paso**
>
> Sigue el siniestro de Florencia desde el aviso hasta el pago. En cada paso elige una opción y observa cómo cambian los días, el costo para la aseguradora y la experiencia de la clienta.
>
> Los días, costos y puntos de experiencia de cada opción son simulados. La experiencia parte de 80 puntos sobre 100.
>
> Se usa en la página: https://aaramirez.github.io/seguros/07-siniestros.html#07-lab-1

## El aviso: teléfono, app, corredor o taller

El primer paso se llama **FNOL** (*first notice of loss*, primer aviso de siniestro): el momento en que la aseguradora se entera. Llega por varios caminos:

| Canal | Cómo entra | Qué gana y qué pierde |
|---|---|---|
| **Teléfono** (0800-555-0300, cola «Seguros Ejemplo — asistencia 24 h» que atiende Contacto Uno) | Un agente llena la ficha mientras habla | Calma a quien está alterado; los datos dependen de lo que el agente pregunta |
| **App o portal** | El cliente llena campos, manda fotos y ubicación | Rápido y con evidencia; exige que la persona sepa usarlo |
| **Corredor o agente** | El intermediario avisa en nombre del cliente | El cliente tiene quien lo acompañe; se agrega un eslabón |
| **Taller, clínica o proveedor** | El proveedor de la red abre el caso | El cliente no hace nada; el proveedor es juez y parte |

Para abrir el expediente hacen falta pocos datos: **quién** avisa, **qué póliza**, **cuándo** y **dónde** ocurrió, **qué pasó**, **qué se dañó** y **si hay heridos**. Todo lo demás (fotos, presupuestos, parte policial) se agrega después. Pedir veinte documentos para abrir un caso es la forma más común de atrasarlo.

En cuanto el aviso entra, el **sistema de siniestros** (*claims management system*) hace varias cosas sin que nadie las pida:

1. Busca la póliza en el *core* (el sistema que administra las pólizas, del [capítulo 5](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html)) y comprueba que estaba vigente **el día y la hora del hecho**, no el día en que se avisa.
2. Busca avisos parecidos (mismo auto, misma fecha) para no abrir dos expedientes.
3. Crea el número de siniestro, aquí `SIN-2028-031542`, y lo asigna a una cola según el tipo y la complejidad.
4. Pone una reserva inicial automática.
5. Pide la grúa a la asistencia y avisa al cliente en qué va.

*Diagrama: **Los primeros minutos del aviso de Florencia.** Cinco participantes: ella con la app, el sistema de siniestros, el *core* de pólizas, la asistencia (grúa) y el taller. ① Envía el aviso con fotos y ubicación. ② El sistema pregunta al *core* si la póliza `AU-2028-104733` estaba vigente a las 07:50. ③ El *core* responde sí, con sus coberturas y deducible. ④ Se crea `SIN-2028-031542`. ⑤ Se pide la grúa. ⑥ La grúa lleva el auto a Autocentro La Recta. ⑦ Florencia recibe el número y el siguiente paso en la app.* ([ver el diagrama](https://aaramirez.github.io/seguros/07-siniestros.html#07-diagrama-2))

## Cobertura y ajuste: ¿está cubierto y cuánto vale?

Con el expediente abierto, alguien responde dos preguntas en este orden.

**¿Está cubierto?** El **análisis de cobertura** (*coverage check*) compara el hecho con el contrato: ¿la póliza estaba vigente?, ¿el riesgo (colisión) está entre las coberturas contratadas?, ¿hay alguna **exclusión** (*exclusion*, lo que el contrato dice que no cubre), como conducir ebrio o usar un auto particular para reparto?, ¿cuál es el **deducible** (*deductible*, la parte que paga el asegurado)?

**¿Cuánto vale?** Es el **ajuste** (*loss adjustment*), que hacen un **ajustador** (*claims adjuster*) de la aseguradora o un **perito** (*loss assessor* o *surveyor*), un experto que mide el daño. El ajustador decide qué se repara y qué se reemplaza, revisa el presupuesto del taller y autoriza. En Seguros Ejemplo es Efraín Mujica. Hay tres niveles de revisión:

- **Sin revisión:** daños muy pequeños con fotos claras; se paga por reglas.
- **Peritaje en escritorio:** el ajustador mira fotos y presupuesto.
- **Peritaje en persona:** va al taller a ver el auto, cuando el monto o las dudas lo justifican.

*Diagrama: **Las preguntas de la cobertura.** Se recorre de arriba hacia abajo. Si la póliza no estaba vigente, o el hecho no está cubierto, o cae en una exclusión, se rechaza y se explica por qué. Si pasa los tres filtros, se ajusta el daño. La culpa de un tercero no frena la reparación: se resuelve después, al recobrar.* ([ver el diagrama](https://aaramirez.github.io/seguros/07-siniestros.html#07-diagrama-3))

En el caso de Florencia hay un detalle que confunde a muchos: **no tuvo la culpa**, pero la repara su propia aseguradora. Su póliza tiene cobertura de **daños propios** (*own damage*), que paga su auto sin esperar a saber quién fue el culpable, descontando el deducible de 300 dólares. La aseguradora, después, le cobra al seguro de quien la chocó. La alternativa (reclamar a Seguros del Valle por la responsabilidad civil de Benigno) también existe, pero la obliga a esperar que la otra compañía reconozca la culpa.

El plazo para responder suele estar en la ley. En España, como ejemplo, la [Ley 50/1980 de Contrato de Seguro](https://www.boe.es/buscar/act.php?id=BOE-A-1980-22501) da siete días al asegurado para comunicar el siniestro (salvo que la póliza fije más) y obliga a la aseguradora a pagar, dentro de los cuarenta días del aviso, al menos el importe mínimo que pueda deber. Los principios internacionales de los supervisores, los **ICP** (*Insurance Core Principles*, principios básicos de seguros) de la **IAIS** (*International Association of Insurance Supervisors*, asociación internacional de supervisores de seguros), piden en el ICP 19 que los siniestros se tramiten de forma oportuna, justa y transparente, que el cliente sepa en qué va su caso y que se le explique un rechazo total o parcial.

Cada vez más partes de este paso se automatizan: un modelo estima el daño a partir de las fotos, un motor de reglas decide qué caso va a un humano y otro busca señales de fraude. La insurtech Lemonade publicó, a fines de 2016, que su asistente de inteligencia artificial pagó un [reclamo pequeño en tres segundos](https://www.lemonade.com/blog/lemonade-sets-new-world-record/). Sirve como ejemplo de hasta dónde llega lo sencillo; un choque con daños ocultos es otra cosa.

## La reserva del caso: lo que se cree que costará

Desde el aviso, la aseguradora **sabe que debe algo** aunque no sepa cuánto. Por eso anota una **reserva del caso** (*case reserve* o *case outstanding*): su mejor estimación de lo que falta por pagar de ese siniestro. Es un gasto que aparece en el resultado y un pasivo en el balance, aunque no haya salido un centavo.

La reserva **no es un pago** ni un tope. Es una estimación que cambia cada vez que llega información:

| Cuándo | Qué se supo | Reserva |
|---|---|---|
| 9-5, aviso | Nada más que «choque trasero»: se usa el **costo medio** de casos parecidos | 1 500 |
| 10-5, peritaje | El taller presupuesta; Efraín revisa el auto | 2 350 |
| 17-5, desarme | Aparece un daño oculto detrás del parachoques | 2 980 |
| 26-5, factura | Trabajo terminado, con su factura | 2 870 |
| 2-6, pago | Se paga al taller y la reserva se cierra | 0 |

La reserva se anota aquí por el costo total de la reparación. Al pagar, los 300 del deducible los pone Florencia, así que la aseguradora desembolsa 2 570. Hay compañías que reservan ya sin el deducible; lo importante es que la regla sea una y esté escrita.

El **costo incurrido** (*incurred cost*) de un siniestro es lo pagado más lo que queda reservado. Si la reserva sube, el incurrido sube ese mismo mes; si baja, se **libera** y el resultado mejora. Una cartera con reservas siempre cortas muestra ganancias que después se evaporan; una con reservas infladas esconde ganancias. Por eso las reservas tienen reglas escritas y revisión actuarial.

*Diagrama: **La reserva del caso de Florencia, escalón por escalón.** Cada barra es la estimación en ese momento; la línea punteada marca lo que terminó costando la reparación, 2 870. La reserva no se «equivoca» al subir: aprende. El último escalón es el pago, que deja el expediente en cero.* ([ver el diagrama](https://aaramirez.github.io/seguros/07-siniestros.html#07-diagrama-4))

Además de los casos conocidos, hay siniestros que **ya ocurrieron y nadie ha avisado**. Se reservan con una estimación actuarial llamada **IBNR** (*incurred but not reported*, ocurridos y no reportados). En Seguros Ejemplo, de los 160 millones de siniestros pendientes, 45 son IBNR. Su cálculo pertenece al [capítulo 11 sobre reservas e inversiones](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html).

> **Laboratorio interactivo: Reserva que se mueve: tres presupuestos y el cierre del mes**
>
> Cambia el presupuesto, el daño oculto y la factura, elige la fecha del cierre contable y mira cuánto muestra la reserva, cuánto pesa en el resultado de cada mes y qué pasa si nadie la actualiza.
>
> Deducible 300 y recobro completo a Seguros del Valle el 18-7, con la devolución de los 300 a Florencia. La reserva se anota por el costo total de la reparación.
>
> Se usa en la página: https://aaramirez.github.io/seguros/07-siniestros.html#07-lab-2

## Proveedores: talleres, grúas, clínicas y abogados

La aseguradora rara vez repara con sus manos. Trabaja con una **red de proveedores** (*provider network*): talleres, grúas, clínicas, laboratorios, peritos externos y abogados con tarifas y plazos pactados. Hay dos formas de pagar:

| Forma | Cómo funciona | Ejemplo |
|---|---|---|
| **Pago directo** (*direct billing*) | La aseguradora autoriza y paga al proveedor; el cliente solo pone su parte | El taller Autocentro La Recta cobra a Seguros Ejemplo |
| **Reembolso** (*reimbursement*) | El cliente paga y presenta las facturas | Una consulta médica fuera de la red, en el seguro de salud |

El choque usa pago directo: Florencia deja el auto en La Recta, la grúa la pone la **asistencia** (85 dólares que no forman parte de la factura del taller), Efraín autoriza el viernes 12-5, el auto está listo el viernes 26-5, ella paga sus 300 de deducible al retirarlo y Seguros Ejemplo paga al taller 2 570 el viernes 2-6.

Con el daño oculto la autorización cambia. El taller no repara lo que encontró hasta que Efraín lo apruebe: es un **suplemento** (*supplement*) del presupuesto. Si la aprobación tarda una semana, el auto espera una semana. Buena parte de la tecnología de siniestros sirve para eso: que el taller suba las fotos en su portal, que la solicitud llegue a la cola del ajustador con la póliza y la reserva a la vista, y que la respuesta salga el mismo día. El intercambio entre sistemas usa **API** (*application programming interface*, interfaz de programación de aplicaciones: la puerta por la que un programa le pide datos a otro) y formatos comunes como los de [ACORD](https://www.acord.org/standards-architecture/acord-data-standards), que publica estándares de datos para la industria de seguros.

Los proveedores de la red también son un riesgo: facturas infladas, repuestos que no se cambiaron, choques arreglados entre conocidos. Las señales las busca la unidad de investigación de siniestros, la **SIU** (*Special Investigation Unit*); el [capítulo 15 sobre fraude](https://aaramirez.github.io/seguros/15-fraude-en-seguros.html) la sigue, y los grafos que destapan anillos están en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html).

## Recobros, salvamentos y la otra aseguradora

Pagar no es siempre el final. Hay dos formas de recuperar dinero.

El **recobro** (*recovery*) por **subrogación** (*subrogation*): la aseguradora que pagó toma el lugar de su cliente para cobrar al responsable o a su seguro. La misma ley española, en su artículo 43, lo dice así: una vez pagada la indemnización, el asegurador puede ejercer los derechos del asegurado frente al responsable, hasta el límite de lo pagado. Seguros Ejemplo reclama a Seguros del Valle **2 870**: los 2 570 que pagó más los 300 que puso Florencia. El dinero llega el martes 18-7-2028, setenta días después del choque, y Seguros Ejemplo le **devuelve los 300** a Florencia. Como no fue su culpa, además, no pierde su bonificación.

El **salvamento** (*salvage*) aparece cuando el bien se declara **pérdida total** (*total loss*): la reparación cuesta demasiado frente al valor del auto. La aseguradora paga el valor, se queda con los restos y los vende; lo que obtiene reduce el costo del siniestro. No es el caso aquí.

*Diagrama: **Quién le paga a quién.** Las flechas se numeran en el orden en que ocurren: ① Florencia paga 300 al taller; ② Seguros Ejemplo paga 2 570 al taller; ③ Seguros del Valle devuelve 2 870 a Seguros Ejemplo; ④ Seguros Ejemplo devuelve 300 a Florencia. Al final, Seguros Ejemplo no cargó con el costo de la reparación y Florencia tampoco.* ([ver el diagrama](https://aaramirez.github.io/seguros/07-siniestros.html#07-diagrama-5))

Sumando todo, el costo neto de la reparación para Seguros Ejemplo es cero: 2 570 pagados + 300 devueltos − 2 870 recobrados = 0. No es gratis: quedan la grúa, el tiempo de Efraín y el dinero que estuvo adelantado desde junio hasta julio. Y el recobro no siempre llega completo: la otra compañía puede discutir la culpa o el monto, y entonces los dos expedientes se negocian o van a un arbitraje.

### Práctica (en la terminal): El expediente de Florencia en Python: estados, reserva y dinero

Vas a reconstruir el siniestro como una lista de eventos y dejar que un programa calcule la reserva, lo pagado y el incurrido en cada fecha. Solo necesitas Python; no instales nada más.

1. Crea una carpeta y un archivo `siniestro.py` con este código.

```
from datetime import date

# (fecha, evento, reserva que queda, dinero que sale (+) o entra (-) de la aseguradora)
eventos = [
    (date(2028, 5, 9),  "aviso, reserva automática",     1500, 0),
    (date(2028, 5, 10), "peritaje y presupuesto",        2350, 0),
    (date(2028, 5, 17), "daño oculto",                   2980, 0),
    (date(2028, 5, 26), "factura del taller",            2870, 0),
    (date(2028, 6, 2),  "pago al taller (deducible 300)",   0, 2570),
    (date(2028, 7, 18), "recobro y devolución del deducible", 0, 300 - 2870),
]

pagado = 0
antes = 0
for fecha, texto, reserva, dinero in eventos:
    pagado += dinero
    incurrido = pagado + reserva
    print(f"{fecha}  {texto:36s} reserva={reserva:5d} incurrido={incurrido:6d} cambio={incurrido - antes:+6d}")
    antes = incurrido

aviso = eventos[0][0]
print("días hasta el pago:", (eventos[4][0] - aviso).days)
print("días hasta el recobro:", (eventos[5][0] - aviso).days)
```

2. Ejecútalo.

```
# Windows (PowerShell)
python siniestro.py

# macOS y Linux
python3 siniestro.py
```

3. Cambia la factura a `3400` (y el pago a `3100`) y el recobro a `300 - 3400`, y vuelve a ejecutar.

**Qué observar:** la columna `cambio` es lo que pesa en el resultado de ese día. Sube con el peritaje y el daño oculto, baja al facturar y queda en −300 el día del pago (porque el deducible lo pone Florencia). Al final el incurrido es 0: el recobro cubrió todo. Con la factura más cara, el recorrido cambia, pero el total vuelve a cero.

## Indicadores: tiempo, costo y confianza

Lo que no se mide no mejora. Un área de siniestros mira, como mínimo:

| Indicador | Qué dice | En el caso de Florencia |
|---|---|---|
| **Tiempo de ciclo** (*cycle time*) | Días del aviso al cierre o al pago | 24 días hasta el pago; 17 hasta el auto listo |
| **Costo medio** (*average claim cost*) | Lo que cuesta en promedio un siniestro | Este caso costó 2 870; el costo medio usado al abrirlo era 1 500 |
| **Frecuencia** (*claim frequency*) | Siniestros por cada póliza en el año | Se calcula sobre toda la cartera de autos |
| **Siniestros abiertos** y antigüedad | Cuántos esperan y hace cuánto | Un expediente viejo suele ser un cliente molesto |
| **Reclamos o quejas** (*complaints*) | Cuántos casos acaban en una queja | Se cruza con el canal y el proveedor |
| **Satisfacción**: *CSAT* (*Customer Satisfaction*, satisfacción del cliente) y *NPS* (*Net Promoter Score*, índice de recomendación: el porcentaje que recomendaría la empresa menos el que no) | Cómo quedó el cliente | Se pregunta al cerrar el expediente |

Un indicador solo, sin el resto, engaña. Cerrar rápido es fácil si se rechaza todo; pagar poco es fácil si se discute cada factura. Se miran juntos: días, costo y quejas.

*Diagrama: **El siniestro de Florencia en una línea de tiempo.** De izquierda a derecha y de mayo a julio: aviso, peritaje, autorización, daño oculto, auto listo, pago y recobro. Debajo de cada punto está lo que la aseguradora creía que costaría. Los 24 días hasta el pago son la parte que ella siente; los 46 siguientes, hasta el recobro, son trabajo interno.* ([ver el diagrama](https://aaramirez.github.io/seguros/07-siniestros.html#07-diagrama-6))

### Práctica (en el navegador): Calcula los indicadores de diez siniestros

En una hoja de cálculo (Google Sheets, LibreOffice Calc o Excel) escribe estos diez casos inventados con las columnas *aviso*, *pago* y *costo*. Usa las fechas como fechas.

```
aviso,pago,costo
2028-05-02,2028-05-09,420
2028-05-03,2028-05-30,3100
2028-05-04,2028-05-27,980
2028-05-06,2028-07-10,12500
2028-05-08,2028-05-19,650
2028-05-09,2028-06-02,2870
2028-05-12,2028-05-24,2300
2028-05-15,2028-06-20,2400
2028-05-18,2028-05-29,530
2028-05-22,2028-06-30,4100
```

1. Agrega una columna *días* con la resta `pago − aviso`.
2. Calcula el promedio y la **mediana** de *días* y de *costo* (`=PROMEDIO()` y `=MEDIANA()`; en inglés `AVERAGE` y `MEDIAN`).
3. Borra el caso de 12 500 y compara otra vez.

**Qué observar:** un solo caso grande mueve mucho el promedio y poco la mediana. Al borrarlo, el costo promedio cae de 2 985 a 1 928 y la mediana apenas de 2 350 a 2 300; en días, el promedio baja de 25,5 a 21,1 y la mediana de 23,5 a 23. Por eso el costo medio se mira junto con la mediana y con la lista de los casos grandes.

> **Un caso real.** Una aseguradora mediana de la región descubrió que buena parte de sus siniestros de autos tardaba más de un mes por una sola causa: los suplementos de los talleres esperaban en un correo compartido. Creó una cola propia para ellos, con la foto, la póliza y la reserva en la misma pantalla, y un plazo de un día para responder. No cambió las coberturas ni los talleres; cambió por dónde viajaba la solicitud.

> **En la práctica.** Si atiendes a un cliente después de un choque, dale su número de siniestro, di cuál es el paso siguiente y cuándo le avisarás. Si eres ajustador, actualiza la reserva el mismo día en que sabes algo nuevo. Si estás en finanzas, mira la antigüedad de las reservas: una que no se mueve en meses es una pregunta. Si estás en tecnología, los puntos frágiles son la comprobación de vigencia contra el *core* (con la hora exacta), la integración con talleres y la ausencia de duplicados.

El siniestro a fondo, con los ramos de salud y patrimoniales, la tramitación por reglas y los recobros entre compañías, está en el curso [Siniestros](https://aaramirez.github.io/siniestros/temario.html).

**Lo que te llevas:** un siniestro bien atendido vale más que cualquier campaña de ventas: se mide en días, en costo y en la confianza que deja. La póliza que Florencia compró en un comparador la vendió un canal, y eso se ve en el [capítulo siguiente](https://aaramirez.github.io/seguros/08-canales-y-distribucion.html).

### Pruébate

- **¿Por qué el sistema pregunta al *core* si la póliza estaba vigente el 9-5 a las 07:50 y no solo si está vigente hoy?**
  Respuesta: Porque la cobertura depende del momento del hecho. Una póliza cancelada ayer pudo estar vigente ese día, y una contratada hoy no cubre un choque de ayer.
- **Florencia no tuvo la culpa. ¿Por qué paga el deducible?**
  Respuesta: Porque usó su cobertura de daños propios, que lo tiene. Lo recupera cuando Seguros del Valle devuelve el dinero.
- **¿Qué diferencia hay entre la reserva y el pago?**
  Respuesta: La reserva es una estimación de lo que falta por pagar y aparece en libros; el pago es dinero que sale. El incurrido es la suma de ambos.
- **¿Cuánto costó la reparación neta para Seguros Ejemplo al final?**
  Respuesta: Cero: pagó 2 570, devolvió 300 y recobró 2 870. Quedan la grúa, el tiempo del ajustador y el dinero adelantado.
- **¿Qué es un suplemento?**
  Respuesta: El pedido de aprobar un daño nuevo que el taller encontró al desarmar el auto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un convenio entre aseguradoras para liquidar choques entre autos, y existe alguno en tu país?
   Pista: busca «convenio de indemnización directa» o «CICOS» y el nombre de tu país.
2. ¿Cómo se define la pérdida total de un vehículo donde vives y qué pasa con los restos?
   Pista: busca «pérdida total» junto a «salvamento».
3. ¿Qué es un peritaje contradictorio y cuándo puede pedirlo el asegurado?
   Pista: busca «tercer perito» en la ley de seguros.
4. ¿Cómo estima el daño un modelo de visión a partir de fotos y en qué falla?
   Pista: busca «estimación de daños vehiculares con visión por computadora».
5. ¿Qué significa *salvage* en el seguro marítimo y por qué viene de ahí la palabra?
   Pista: busca «salvage law» en inglés.

### Para saber más

- [IAIS: principios básicos de seguros (ICP), en inglés](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma
- [BOE: Ley 50/1980 de Contrato de Seguro](https://www.boe.es/buscar/act.php?id=BOE-A-1980-22501) · norma
- [BOE: ley sobre responsabilidad civil y seguro de vehículos a motor](https://www.boe.es/buscar/act.php?id=BOE-A-2004-18911) · norma
- [ACORD: estándares de datos para seguros (inglés)](https://www.acord.org/standards-architecture/acord-data-standards) · referencia
- [Lemonade: el reclamo pagado en tres segundos (inglés)](https://www.lemonade.com/blog/lemonade-sets-new-world-record/) · lectura
