---
titulo: "Fraude en seguros: del choque inventado a la red organizada"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 15 de 16"
url: https://aaramirez.github.io/seguros/15-fraude-en-seguros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Fraude en seguros: del choque inventado a la red organizada

*El 9 de mayo de 2028, a Florencia la chocan por detrás. Antes de pagar, Seguros Ejemplo se hace en segundos una pregunta incómoda: ¿esto pasó como lo cuentan? Este capítulo abre las formas del fraude, las reglas, los puntajes y las redes de relaciones que lo descubren, y lo que cuesta equivocarse con un cliente honesto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/15-fraude-en-seguros.html.

Martes 9 de mayo de 2028, 08:05. Florencia Achával avisa por la app que Benigno Sotillo la chocó por detrás. Se abre el siniestro `SIN-2028-031542` y, sin que nadie lo pida, un programa le pone un **puntaje de sospecha** (*fraud score*): un número, en este ejemplo de 0 a 1 000, que dice cuánto se parece este caso a los que terminaron siendo falsos. El de Florencia sale bajo, 230. El caso sigue su camino normal: Efraín Mujica lo peritará, el taller lo reparará y la aseguradora pagará.

Casi todos los siniestros son como el suyo. El problema es el resto, y encontrarlo sin tratar a todos como sospechosos.

> **Imagínalo así.** En la puerta de un estadio, el control no desviste a cada aficionado. Mira la entrada, mira la mochila y solo aparta al que tiene algo raro. Si apartara a todos, la fila daría la vuelta a la manzana y la gente decente dejaría de venir.

## Oportunista y organizado: inflar un daño frente a montar choques en serie

El **fraude de seguros** (*insurance fraud*) es un engaño deliberado para obtener un pago o una condición que no corresponde. Un error al llenar un formulario no lo es: hace falta intención. Conviene separar dos familias.

El **fraude oportunista** (*opportunistic fraud*) lo comete una persona común ante una ocasión: ya que hubo un choque, incluye el faro que ya estaba roto, o redondea hacia arriba la lista de cosas robadas. El **fraude organizado** (*organised fraud*) es un negocio: un grupo que fabrica siniestros, reparte papeles (conductor, tercero, testigo, taller) y lo repite.

*Diagrama: **Dos fraudes distintos.** A la izquierda, la persona que aprovecha un siniestro real una vez. A la derecha, el grupo que los fabrica en serie. El primero se busca en una fila de datos (un monto raro); el segundo, en la relación entre muchas filas.* ([ver el diagrama](https://aaramirez.github.io/seguros/15-fraude-en-seguros.html#15-diagrama-1))

La asociación de aseguradoras británica (**ABI**, *Association of British Insurers*) publica cada año lo que sus miembros detectan. En 2024 fueron unos 98 400 siniestros fraudulentos por 1 160 millones de libras; más de la mitad de los casos eran de autos, y la forma más común fue la **exageración de la pérdida** (*exaggerated loss*): reclamar más de lo que se perdió. Es lo detectado, no lo que existe: el fraude que nadie descubre no aparece en ninguna estadística.

## Fraude en la venta: datos falsos, preexistencias ocultas y pólizas compradas después del siniestro

El fraude puede empezar antes del primer siniestro, al contestar el cotizador. En la **declaración del riesgo** (*risk disclosure*), la clienta o el solicitante cuenta lo que la aseguradora no puede ver: dónde duerme el auto, quién lo maneja, qué enfermedades tiene. Si miente, paga menos de lo que corresponde.

- **Datos falsos** (*misrepresentation*): declarar un auto de uso particular cuando es de reparto, o una dirección en una zona más barata.
- **Preexistencia oculta** (*non-disclosed pre-existing condition*): pedir vida o salud sin decir una enfermedad ya diagnosticada. Florencia contestó un cuestionario de salud el 18 de marzo y el sistema aprobó su seguro de vida en 4 minutos: la rapidez se apoya en que dice la verdad, y en cruces con los datos que la ley permite consultar.
- **Póliza comprada después del siniestro** (*post-loss policy*, contratar cuando el daño ya ocurrió): chocar el sábado sin seguro, contratar el domingo y «chocar» el lunes. Las defensas son fotos del auto al contratar, **carencias** (*waiting periods*, plazos desde la contratación en los que ciertas coberturas todavía no pagan), y reglas que marcan un siniestro en los primeros días.

*Diagrama: **Por dónde entra el fraude.** Cada etapa de la póliza tiene su trampa. La franja de abajo recuerda la que vive dentro de la casa: quien tiene permiso en el sistema puede entrar en cualquier etapa.* ([ver el diagrama](https://aaramirez.github.io/seguros/15-fraude-en-seguros.html#15-diagrama-2))

## Fraude en el siniestro: el daño viejo, la factura inflada, el taller o la clínica cómplice

> **Imagínalo así.** El mecánico que te dice que además del golpe hay que cambiar media suspensión puede tener razón. O puede estar contando que tú no vas a mirar, porque paga el seguro.

Las formas más corrientes son cuatro: el **daño preexistente** (*pre-existing damage*), sumado al nuevo; la **factura inflada** (*inflated invoice*, cobrar piezas u horas que no se usaron); el **proveedor cómplice** (*complicit provider*), un taller o una clínica que certifica lo que no pasó; y el **siniestro inventado** (*staged claim*), que se prepara o nunca ocurrió.

Ojo con las apariencias. En el siniestro de Florencia, la reserva pasó de 1 500 a 2 350 con el presupuesto del taller, subió a 2 980 cuando apareció un daño oculto y cerró en 2 870 de factura. Si alguien escribiera la regla «presupuesto que sube más de 20 % entre una versión y otra», Florencia quedaría marcada: el paso de 2 350 a 2 980 es un 27 % más. Y no hizo nada: el daño estaba debajo del paragolpes. Las reglas simples confunden lo raro con lo fraudulento.

## Fraude interno y de canal: el empleado, el agente o el proveedor

El **fraude interno** (*internal fraud*) lo comete quien está dentro: un ajustador que aprueba a un conocido, un empleado que cambia la cuenta bancaria de un pago, alguien que crea un proveedor que no existe. El **fraude de canal** (*channel fraud*) viene de quien vende o presta servicios: un agente que se queda con primas cobradas, pólizas falsas para ganar comisión, un proveedor que factura dos veces.

Contra esto no sirve el puntaje del siniestro; sirven controles de la casa:

- **Separación de funciones** (*segregation of duties*): quien registra el pago no es quien lo aprueba.
- **Límites por persona** y doble firma desde cierto monto.
- **Registro de auditoría** (*audit log*): cada cambio de cuenta, monto o estado queda con usuario y hora.
- Cruce de cuentas bancarias de empleados con las de proveedores y beneficiarios.

## Cómo se detecta: reglas, puntajes, análisis de redes y unidades de investigación

Hay cuatro herramientas y se usan juntas.

- **Reglas** (*rules*): condiciones escritas, como «aviso antes de que pasen 15 días desde la emisión». Son claras y se cambian en minutos, pero el que engaña las aprende.
- **Modelos** (*models*): programas que aprenden de casos pasados confirmados y devuelven el puntaje.
- **Análisis de redes** (*network analysis*): en vez de mirar un siniestro, mira cómo se relaciona con los demás: personas, teléfonos, direcciones, talleres y testigos repetidos.
- **Unidad de investigación especial** (**SIU**, *Special Investigations Unit*): personas que entrevistan, visitan el lugar, piden pruebas y deciden. Sin ellas, el puntaje es solo una sospecha.

Antes de seguir, prueba tú la tercera.

> **Laboratorio interactivo: Red de fraude: cien siniestros conectados, y un grupo que choca siempre entre sí**
>
> Son 100 siniestros simulados de un mes. Activa de a una las conexiones (persona, teléfono, dirección, testigo, taller) y mira quién queda junto. Marca los siniestros que forman el grupo que te parece organizado y pulsa «Revisar mi grupo». No marques por aparecer mucho: un testigo que vende en una esquina puede repetirse sin culpa.
>
> Toca un punto para elegirlo. El punto con anillo es el choque de Florencia. En verde, lo que marcas. Cuadrados: talleres. Datos simulados.
>
> Se usa en la página: https://aaramirez.github.io/seguros/15-fraude-en-seguros.html#15-lab-1

El análisis de redes mira lo que ninguna fila muestra por sí sola. Los choques honestos son entre desconocidos: dos personas, un choque, un taller y cada uno sigue su vida. En un **anillo de fraude** (*fraud ring*), las mismas pocas personas reaparecen con papeles cambiados. También hay ruido honesto: un edificio con muchos vecinos, una familia que comparte teléfono, un repartidor con mala suerte, un taller popular. Por eso ninguna señal aislada acusa a nadie.

*Diagrama: **El choque de Florencia frente al anillo.** A la izquierda, dos desconocidos que chocaron una vez. A la derecha, el grupo simulado: siete personas, diez choques entre ellas en un mes, todos en el «Taller 5» y casi siempre con la «Clínica 3». Compáralo con lo que marcaste en el laboratorio.* ([ver el diagrama](https://aaramirez.github.io/seguros/15-fraude-en-seguros.html#15-diagrama-4))

Tobías Olivares, del área actuarial de Seguros Ejemplo, estudió este mismo anillo con un método que agrupa automáticamente (**detección de comunidades**, *community detection*), en el capítulo de grafos de Aprendizaje automático. Su resultado: un grupo de 7 personas con 1,43 choques por persona, contra 0,5 de una pareja de desconocidos.

El puntaje final junta todo, y la plataforma decide el camino.

*Diagrama: **Del aviso al resultado.** El siniestro llega al **core** (*core system*, el sistema central) de siniestros, se enriquece con datos de la póliza, el historial y la red, se puntúa y toma uno de tres caminos. Lo que se confirma vuelve como **etiqueta** (*label*, la respuesta correcta que un modelo aprende).* ([ver el diagrama](https://aaramirez.github.io/seguros/15-fraude-en-seguros.html#15-diagrama-3))

En el mercado hay plataformas especializadas, como FRISS o Shift Technology, además de los módulos de las casas de *core*; son ejemplos, y todas siguen la forma del diagrama.

### Práctica (en la terminal): Encuentra el anillo en una lista de choques

Con Python y la biblioteca networkx vas a armar un **grafo** (*graph*, puntos unidos por líneas: aquí, personas unidas por los choques entre ellas) y a buscar los grupos. Todo es simulado.

```
# Windows (PowerShell)
python -m venv fraude
fraude\Scripts\Activate.ps1
python -m pip install networkx

# macOS y Linux
python3 -m venv fraude
source fraude/bin/activate
python -m pip install networkx
```

1. Guarda esto como `red.py`; el comando para ejecutarlo está debajo del programa.

```
import random
import networkx as nx

random.seed(5)
talleres = ["Taller 1", "Taller 2", "Taller 3", "Taller 4", "Taller 5"]
choques = []                      # (persona_a, persona_b, taller)
for i in range(90):               # choques normales: dos desconocidos cada uno
    choques.append((f"P{2*i:03d}", f"P{2*i+1:03d}", random.choice(talleres)))
anillo = [f"R{i}" for i in range(1, 8)]
pares = [(0,1), (2,3), (4,5), (6,0), (1,2), (3,4), (5,6), (0,3), (2,5), (1,4)]
for a, b in pares:                # el anillo: 10 choques entre 7 personas
    choques.append((anillo[a], anillo[b], "Taller 5"))

G = nx.Graph()
for a, b, taller in choques:
    G.add_edge(a, b)

print("choques:", len(choques), "- personas:", G.number_of_nodes())
for grupo in sorted(nx.connected_components(G), key=len, reverse=True)[:3]:
    dentro = [c for c in choques if c[0] in grupo and c[1] in grupo]
    taller, veces = max(((t, sum(c[2] == t for c in dentro)) for t in talleres), key=lambda x: x[1])
    print(f"{len(grupo):2} personas, {len(dentro):2} choques, "
          f"{len(dentro)/len(grupo):.2f} por persona, {taller} en {veces}")
```

```
# Windows
python red.py

# macOS y Linux
python3 red.py
```

2. Borra las líneas del anillo y vuelve a correrlo.
3. Vuelve a poner las líneas del anillo y agrega un choque entre `R1` y `P000`, para unir el anillo con el resto.

**Qué observar:** salen 100 choques y 187 personas. El grupo más grande tiene 7 personas, 10 choques (1,43 por persona) y el Taller 5 en 10; los siguientes son parejas de desconocidos con 0,50. Con una sola conexión hacia un desconocido el grupo crece: un defraudador que choca con un honesto lo arrastra a la red, y por eso se usan métodos como la detección de comunidades.

## Bases compartidas entre aseguradoras y lo que permite la ley

Un grupo organizado rara vez usa una sola aseguradora. Por eso el sector comparte información. En el Reino Unido existen la **Claims and Underwriting Exchange** (registro de siniestros) y el **Insurance Fraud Register** (registro de fraudes confirmados), además de la oficina **IFB** (*Insurance Fraud Bureau*) que investiga redes; en Estados Unidos, la base de siniestros **ClaimSearch**. Son ejemplos públicos de bases compartidas.

Compartir tiene límites. Los datos son personales: se necesita una base legal, un fin definido, un plazo de conservación y una forma de corregir errores. El reglamento europeo de protección de datos (**RGPD**, *General Data Protection Regulation*) reconoce la prevención del fraude como un **interés legítimo** (*legitimate interest*) en el considerando 47, y su artículo 22 da derechos ante decisiones tomadas solo por máquinas. En Seguros Ejemplo, Begoña Almeida, oficial de cumplimiento, revisa qué se puede consultar y qué queda registrado. La ley de cada país manda.

La supervisión internacional lo trata como obligación: el principio básico 21 de la **IAIS** (*International Association of Insurance Supervisors*, asociación internacional de supervisores de seguros) pide que aseguradoras e intermediarios tomen medidas para disuadir, prevenir, detectar, denunciar y remediar el fraude.

## Falsos positivos: el costo de tratar como sospechoso a un cliente honesto

> **Imagínalo así.** Un guardia que detiene a diez personas honestas por cada ladrón acaba consiguiendo que nadie quiera entrar a la tienda.

Un **falso positivo** (*false positive*) es un caso honesto marcado como sospechoso. Para Florencia sería esperar semanas sin auto, contestar preguntas que suenan a acusación y recordarlo al renovar. Para la aseguradora, horas de investigador, quejas y clientes que se van.

*Diagrama: **Los cuatro resultados de una decisión.** Dos son aciertos y dos son errores. El umbral no elimina los errores: decide cuál pagas más.* ([ver el diagrama](https://aaramirez.github.io/seguros/15-fraude-en-seguros.html#15-diagrama-5))

El **umbral** (*threshold*) es el puntaje desde el cual un caso va a investigación. Bajo, atrapa más fraude y molesta a más honestos; alto, al revés. Además la SIU tiene un **cupo**: si se marcan más casos de los que puede revisar, los demás solo esperan.

> **Laboratorio interactivo: Umbral de sospecha: fraudes detenidos, clientes honestos demorados y ahorro neto**
>
> Un mes simulado de 2 000 siniestros de autos, 100 de ellos fraudulentos, de 3 000 USD cada uno en promedio. Investigar un caso cuesta 120 USD y la unidad confirma 7 de cada 10 fraudes que revisa. Mueve el umbral, el cupo y el costo de demorar a un honesto; después activa la red de relaciones.
>
> Se usa en la página: https://aaramirez.github.io/seguros/15-fraude-en-seguros.html#15-lab-2

Con 200 casos de cupo y 80 USD por demorar a un honesto, la puntuación sin red da su mayor ahorro cerca de 525 y la que incluye la red, cerca de 475 y bastante más alto: la red separa mejor a los fraudes de los honestos. Un umbral muy bajo da pérdidas, porque se paga por investigar y molestar a cientos. Si el costo de demorar sube, conviene subir el umbral.

### Práctica (en el navegador): Escribe tres reglas y cuenta a quién molestan

En LibreOffice Calc o Excel, en tu computadora, con datos inventados.

1. Crea columnas `siniestro`, `dias_desde_emision`, `subida_presupuesto_%`, `taller_repetido` (0 o 1) y `fraude` (0 o 1). Anota 20 filas: cuatro fraudes y dieciséis honestos, entre ellos uno como el de Florencia (115 días, subida de 27 %, taller no repetido, honesto).
2. Agrega una columna por regla: `dias_desde_emision<15`, `subida_presupuesto_%>20` y `taller_repetido=1`.
3. Cuenta, por regla, cuántos fraudes y cuántos honestos marca.

**Qué observar:** la regla del presupuesto marca el caso honesto de Florencia. Con dos reglas unidas («subida alta» y «taller repetido») molestas a menos gente y quizá se te escapen fraudes. Es el mismo intercambio del laboratorio.

> **Un caso real.** Una aseguradora mediana de la región empezó por derivar a investigación todos los siniestros con aviso tardío. La unidad se atascó con casos inocentes y los pagos se demoraron. Pasó a combinar varias señales y a medir cada mes cuántos derivados terminaban confirmados; solo entonces supo qué señales valían la pena.

> **En la práctica.** Cada caso investigado se cierra con un resultado y un motivo. Sin ese registro no hay etiquetas para el modelo, y sin etiquetas el puntaje se queda viejo mientras los defraudadores cambian de método. La plataforma de siniestros y su trabajo diario están en [Siniestros](https://aaramirez.github.io/siniestros/temario.html).

Qué te llevas de aquí: el fraude se esconde en las relaciones y se mide por lo que ahorra y lo que molesta. En [Aprendizaje automático, cap. 13 «Grafos y redes para detectar fraude»](https://aaramirez.github.io/aprendizaje-estadistico/13-grafos-contra-el-fraude.html) verás cómo se calculan la centralidad, las comunidades y la sospecha que se propaga, con el mismo anillo.

**Lo que te llevas:** el fraude en seguros se esconde en las relaciones: se detecta conectando datos y se mide por lo que ahorra y por lo que molesta.

### Pruébate

- **¿Qué diferencia al fraude oportunista del organizado?**
  Respuesta: El oportunista aprovecha un siniestro real una vez; el organizado fabrica siniestros en serie con un grupo.
- **¿Por qué una regla sobre la subida del presupuesto puede marcar a Florencia?**
  Respuesta: Porque su presupuesto subió 27 % (de 2 350 a 2 980) por un daño oculto real: lo raro no es lo mismo que lo fraudulento.
- **¿Qué muestra un análisis de redes que una fila no muestra?**
  Respuesta: Que las mismas personas, talleres o testigos se repiten entre muchos siniestros.
- **¿Qué controles frenan el fraude interno?**
  Respuesta: Separación de funciones, límites con doble firma, registro de auditoría y cruce de cuentas bancarias.
- **¿Qué pasa si el umbral marca más casos de los que la unidad puede investigar?**
  Respuesta: El resto espera sin revisión: se demora a honestos sin ganar fraude detenido.
- **¿Para qué sirven las etiquetas?**
  Respuesta: Para enseñar al modelo qué casos fueron fraude y ajustar las reglas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un «crash for cash» y cómo actúan los que lo provocan?
   Pista: busca ese término en una asociación de aseguradoras británica.
2. ¿Qué diferencia hay entre reticencia y fraude en la ley de seguros de tu país?
3. ¿Cómo se comprueba que una foto de un daño no fue editada ni es de otro siniestro?
   Pista: busca «image forensics insurance claims».
4. ¿Qué derechos te da la ley de datos de tu país si tu nombre aparece en una base de fraude?

### Para saber más

- [IAIS: principios básicos de seguros, con el ICP 21 sobre fraude (inglés)](https://www.iais.org/uploads/2025/06/IAIS-ICPs-and-ComFrame-December-2024.pdf) · documento oficial
- [Fraude detectado en el Reino Unido en 2024, informe de la ABI (inglés)](https://www.insurancejournal.com/news/international/2025/11/26/849180.htm) · prensa del sector
- [Insurance Fraud Bureau del Reino Unido (inglés)](https://www.insurancefraudbureau.org/) · oficina del sector
- [RGPD, considerando 47: intereses legítimos (inglés)](https://gdpr-info.eu/recitals/no-47/) · texto legal
