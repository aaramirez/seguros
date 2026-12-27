---
titulo: "Qué es el seguro y cómo gana dinero una aseguradora"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 01 de 16"
url: https://aaramirez.github.io/seguros/01-que-es-el-seguro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es el seguro y cómo gana dinero una aseguradora

*Florencia va a pagar 752,40 dólares por algo que ojalá nunca use. Este capítulo explica qué compra con ese dinero, por qué la aseguradora puede prometerlo y de dónde sale su ganancia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/01-que-es-el-seguro.html.

Sábado 8 de enero de 2028, de noche. Florencia Achával, jefa de logística de Farmacias Ejemplo, tiene un sedán 2023 que vale 16 000 dólares y una pestaña abierta en ComparaFácil, un comparador de seguros. En segundos aparecen tres ofertas: 684,00, 712 y 745 dólares al año. Elige la de Seguros Ejemplo, la más barata. Con impuestos paga **752,40**, en 12 cuotas de 62,70 que saldrán solas de su cuenta de Banco Ejemplo.

A cambio recibe un documento y una promesa: si durante el año de vigencia le roban el auto, lo daña o hiere a alguien, Seguros Ejemplo pondrá el dinero. Lo más probable es que no pase nada grave y que ella sienta que pagó por nada. ¿Cómo puede una empresa vender eso sin quebrar, y sin estafar a quien no usa lo que compró?

## La analogía de la vaquita del barrio: juntar dinero para el vecino al que le toque la mala suerte

En muchos barrios, cuando a un vecino se le quema la cocina, los demás hacen una **vaquita**: cada uno pone algo y el afectado repara. El problema es que la vaquita llega **después** del incendio, cuando cada uno decide si pone, cuánto y cuándo.

Un grupo más organizado pone el dinero **antes**: 30 familias aportan 50 dólares al año a una caja. Junta 1 500. Si a una le entra agua y el arreglo cuesta 900, la caja paga. Nadie sabe a quién le tocará, y por eso a todos les conviene poner: cambian una pérdida **grande e incierta** por un pago **pequeño y seguro**.

Eso es un **seguro** (*insurance*): un contrato por el que una persona paga un precio, la **prima** (*premium*), y otra se compromete a cubrir una pérdida si ocurre algo incierto. A esa suma de muchos aportes que paga las pérdidas de pocos se le llama **mutualización** (*risk pooling*, mancomunar el riesgo).

> **Imagínalo así.** Una aseguradora es una vaquita que dejó de improvisar. Tiene reglas escritas de qué se paga y qué no, calcula cuánto debe poner cada uno según su riesgo, guarda el dinero mientras llega la mala suerte, y responde con su propio capital si la caja no alcanza. Esa última parte es la diferencia con la vaquita: tú no pones más aunque el año salga mal.

*Diagrama: **La mutualización.** A la izquierda, muchas personas pagan una prima pequeña a una caja común. A la derecha, la caja paga las pérdidas de las pocas que tuvieron un siniestro. Debajo de la caja, los gastos de administrarla y lo que queda como ganancia o se pone como pérdida.* ([ver el diagrama](https://aaramirez.github.io/seguros/01-que-es-el-seguro.html#01-diagrama-1))

Un **siniestro** (*claim* o *loss*) es el hecho cubierto que sí ocurrió: el choque, el incendio, la enfermedad. La promesa de pagar es la **cobertura** (*coverage*), y el documento que la escribe es la **póliza** (*policy*). Las tres palabras aparecen en cada capítulo del curso.

## Mutualizar y la ley de los grandes números: por qué el azar de uno se vuelve predecible en mil

Una sola persona no sabe si chocará este año. Seguros Ejemplo tampoco sabe si chocará Florencia. Lo que sí puede estimar es **cuántos** de muchos asegurados parecidos van a chocar y cuánto costará en promedio. Antes de explicar por qué, pruébalo: pon tu propia aseguradora y lanza los años al azar.

> **Laboratorio interactivo: Tu primera aseguradora: cien pólizas o diez mil**
>
> Vende pólizas de auto, cobra la prima y lanza un año de choques al azar. Lanza muchos años y mira cuántas veces pierdes. Después cambia el número de pólizas y compara. Las cifras son simuladas.
>
> Supuestos simulados: cada póliza tiene 12 % de probabilidad de un siniestro al año, con un costo medio de 3 420 dólares; los gastos y la comisión se llevan el 29 % de la prima. Cambiar la prima o la casilla borra los años ya lanzados.
>
> Se usa en la página: https://aaramirez.github.io/seguros/01-que-es-el-seguro.html#01-lab-1

Lo que acabas de ver tiene nombre: la **ley de los grandes números** (*law of large numbers*). Cuando se promedian muchos riesgos **independientes** (lo que le pasa a uno no cambia lo que le pasa a otro), el promedio real se acerca al esperado. El resultado de un asegurado es muy variable; el promedio de miles lo es mucho menos. La fluctuación relativa se reduce aproximadamente con la raíz cuadrada del número de pólizas: para que se estreche a la mitad hacen falta **cuatro veces** más.

*Diagrama: **El mismo riesgo, distinto tamaño de cartera.** Cada campana es la variedad de resultados posibles de un año, medida como el porcentaje de la prima que se va en siniestros. Con 100 pólizas la campana es ancha y una parte cae del lado de la pérdida; con 10 000 es angosta y se concentra alrededor de lo esperado. La línea punteada marca el punto de equilibrio. Las curvas son ilustrativas, con los supuestos del laboratorio.* ([ver el diagrama](https://aaramirez.github.io/seguros/01-que-es-el-seguro.html#01-diagrama-2))

La condición «independientes» es la que se rompe en los peores momentos. Un terremoto, una granizada o una epidemia tocan a miles de asegurados a la vez, y entonces vender más pólizas no estrecha nada: solo concentra más riesgo en el mismo lugar. Si marcaste la casilla del laboratorio, ya lo viste. Para eso existen el capital propio y el **reaseguro** (*reinsurance*), el seguro que compra la aseguradora, que se ve en el [capítulo de reaseguro](https://aaramirez.github.io/seguros/10-reaseguro.html).

En los sistemas, este trabajo empieza con datos: cuántos autos estuvieron asegurados, durante cuánto tiempo, cuántos choques tuvieron y cuánto costaron. Sin un registro ordenado de pólizas y siniestros no hay promedio que calcular.

### Práctica (en la terminal): Mide cuánto se estrecha el resultado

Un programa corto en Python, sin instalar ninguna librería, simula 200 años para tres tamaños de cartera. Guarda el texto como `mutualidad.py` en una carpeta tuya y ejecútalo ahí.

```
import random

random.seed(7)
PRIMA = 684          # prima neta anual por póliza
FRECUENCIA = 0.12    # probabilidad de un siniestro al año
ESCALA = 1710        # severidad media = 2 x 1710 = 3420
GASTOS = 0.29        # parte de la prima que se va en gastos

def siniestralidad(polizas):
    pagado = 0.0
    for _ in range(polizas):
        if random.random() < FRECUENCIA:
            pagado += random.gammavariate(2, ESCALA)
    return pagado / (polizas * PRIMA)

for n in (100, 1000, 10000):
    r = sorted(siniestralidad(n) for _ in range(200))
    perdidos = sum(x > 1 - GASTOS for x in r)
    print(n, "pólizas | año malo (1 de 20):", f"{r[189]:.0%}",
          "| año típico:", f"{r[100]:.0%}",
          "| años con pérdida:", perdidos, "de 200")
```

```
# Windows
python mutualidad.py

# macOS y Linux
python3 mutualidad.py
```

1. Ejecuta el programa y copia las tres líneas.
2. Cambia `FRECUENCIA` a `0.13` (un año con más choques) y vuelve a ejecutarlo.

**Qué observar:** el año típico queda cerca de 60 % en los tres tamaños, porque el promedio no depende del tamaño. Lo que cambia es el año malo: con 100 pólizas está mucho más lejos del típico y con 10 000 está pegado. Con frecuencia 0,13 el promedio sube (a unos 65 %) y con pocas pólizas las pérdidas se multiplican: el tamaño reduce el azar, pero no arregla una prima mal calculada.

## El ciclo invertido: cobrar hoy, pagar mañana y lo que la aseguradora hace con el dinero mientras tanto

Una panadería compra harina, la transforma, vende el pan y al final conoce su costo. En el seguro es al revés: se cobra primero, el «producto» (pagar) llega después y el costo real no se sabe hasta que termina. A esto se le llama **ciclo de producción invertido** (*inverted production cycle*).

Florencia paga su primera cuota en enero; su choque ocurrirá en mayo y el taller cobrará en junio. En otros ramos la espera es de años: una reclamación de responsabilidad civil puede tardar una década, y un seguro de vida puede pagarse cuarenta años después de vendido.

*Diagrama: **Cobrar antes, pagar después.** Arriba, un comercio gasta primero y cobra después. Abajo, la aseguradora cobra primero, invierte el dinero guardado y paga cuando llegan los siniestros. El tramo sombreado es el tiempo en que el dinero está en sus manos.* ([ver el diagrama](https://aaramirez.github.io/seguros/01-que-es-el-seguro.html#01-diagrama-3))

Ese dinero en espera tiene dos caras. Es una **deuda**: se llama **reserva técnica** (*technical reserve* o *technical provision*) y es lo que la aseguradora estima que todavía debe pagar. Y mientras tanto se **invierte**, casi siempre en instrumentos conservadores como bonos y depósitos. A esa suma de dinero ajeno que se invierte mientras llega el momento de pagarlo se le llama **flotante** (*float*).

En Seguros Ejemplo, en 2028 las reservas suman **640 millones** de dólares y las inversiones **600 millones**. El negocio de vender promesas es, en buena parte, también un negocio de administrar dinero ajeno con prudencia. Cómo se estiman las reservas e invierten se ve en [Reservas e inversiones](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html).

En tecnología, este desfase obliga a dos cosas: cada póliza debe guardar su historia con fechas (qué se cobró, qué se cubría y cuándo), y el sistema contable tiene que repartir la prima a lo largo del tiempo y no el día que entra.

## De qué está hecha la prima: costo esperado de siniestros, gastos, comisiones, impuestos y utilidad

La prima de Florencia no es un número redondo puesto a ojo. Tiene partes, y cada una responde a una pregunta. La **prima neta** (*net premium*, aquí en el sentido de antes de impuestos) es 684,00:

| Parte | Dólares | % de la prima neta | Qué paga |
|---|---|---|---|
| Siniestros esperados | 410,40 | 60 % | El costo promedio de los siniestros de alguien con su perfil |
| Gastos de administración | 95,76 | 14 % | Sistemas, personal, oficinas, atención |
| Adquisición: comisión de ComparaFácil | 102,60 | 15 % | Traer a la cliente |
| Margen | 75,24 | 11 % | Ganancia prevista y colchón si el año sale peor |
| **Prima neta** | **684,00** | **100 %** |  |
| Impuesto (10 % aparte) | 68,40 |  | Va al Estado |
| **Total que paga** | **752,40** |  | 12 cuotas de 62,70 |

*Diagrama: **La prima de Florencia por dentro.** La barra completa son los 752,40 que salen de su cuenta. Cada tramo muestra a dónde va ese dinero. Solo la primera parte, los siniestros esperados, vuelve a los asegurados en forma de pagos.* ([ver el diagrama](https://aaramirez.github.io/seguros/01-que-es-el-seguro.html#01-diagrama-4))

El **costo esperado** (*expected claims cost*) es el promedio, no lo que le pasará a ella. Florencia puede costar cero o 16 000. El cálculo multiplica cuántos siniestros se esperan por cuánto cuesta cada uno. Con la frecuencia simulada del laboratorio, 0,12 siniestros al año y 3 420 dólares de costo medio: 0,12 × 3 420 = 410,40. La prima que solo cubre ese promedio se llama **prima pura** (*pure premium*); los **actuarios** (*actuaries*, especialistas en calcular riesgos y precios) le suman recargos.

La comisión no es un detalle menor. Los **canales** (quién vende) cambian el costo: un comparador, un corredor o un banco cobran distinto, y se ven en [Canales y distribución](https://aaramirez.github.io/seguros/08-canales-y-distribucion.html). El **impuesto** no es ingreso de la aseguradora: lo recauda y lo entrega.

Este desglose vive en el **motor de tarifas** (*rating engine*), el programa que calcula el precio de cada persona en milisegundos. Decidir cuánto de cada factor usar es [tarificación](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html).

## Las dos ganancias: el resultado técnico y el financiero, y el índice combinado (*combined ratio*) que todo el mundo mira

Una aseguradora gana por dos caminos distintos. Para verlos, primero hay que repartir la prima en el tiempo. La **prima emitida** (*written premium*) es todo lo que se vendió en el año; la **prima devengada** (*earned premium*) es la parte que corresponde al tiempo ya transcurrido. Si se vende un año de seguro el 1 de julio, al 31 de diciembre solo se ha devengado la mitad.

El **resultado técnico** (*underwriting result*) es lo que queda del negocio de asegurar: prima devengada retenida menos siniestros, comisiones y gastos. **Retenida** significa lo que la aseguradora se queda después de ceder parte a los reaseguradores.

El **índice combinado** (*combined ratio*) resume ese negocio en un porcentaje:

```
índice combinado = (siniestros + adquisición + gastos) / prima devengada
```

Por debajo de 100 % hay ganancia técnica; por encima, pérdida. Sus dos mitades tienen nombre: la **siniestralidad** (*loss ratio*), la parte de la prima que se va en siniestros, y la **ratio de gastos** (*expense ratio*).

El **resultado financiero** (*investment result*) es lo que rinden las inversiones. Estas son las cifras simuladas de Seguros Ejemplo en 2028, en millones:

| Concepto | Millones | % de la prima devengada |
|---|---|---|
| Prima emitida bruta | 300 |  |
| Cedida a reaseguradores | 50 |  |
| Prima devengada retenida | 240 | 100 % |
| Siniestros incurridos retenidos | 150 | 62,5 % |
| Adquisición y comisiones | 52,8 | 22 % |
| Gastos de administración | 33,6 | 14 % |
| **Resultado técnico** | **3,6** | **índice combinado 98,5 %** |
| Resultado financiero (600 al 4,5 %) | 27 |  |
| **Utilidad antes de impuestos** | **30,6** |  |
| Utilidad neta (impuesto 30 %) | 21,4 |  |

Con un patrimonio de 180 millones, esos 21,4 de utilidad neta dan un **ROE** (*return on equity*, rentabilidad sobre el patrimonio) de 11,9 %.

*Diagrama: **De la prima a la utilidad.** La barra de la izquierda es la prima devengada. Cada paso hacia abajo resta un costo. Lo que sobra es el resultado técnico, casi invisible; luego se suma el resultado financiero y se resta el impuesto.* ([ver el diagrama](https://aaramirez.github.io/seguros/01-que-es-el-seguro.html#01-diagrama-5))

Ahora cambia las palancas y busca las dos fronteras: la que separa ganar de perder en lo técnico y la que separa ganar de perder el año.

> **Laboratorio interactivo: Índice combinado: lo técnico contra el año**
>
> Mueve la siniestralidad, los gastos, las comisiones y la tasa de las inversiones de Seguros Ejemplo. Busca un año en el que pierda en lo técnico y aun así cierre en positivo. Después busca cuánta tasa haría falta si la siniestralidad sube 10 puntos.
>
> Cifras simuladas de Seguros Ejemplo en millones: prima devengada retenida 240, inversiones 600, patrimonio 180, impuesto 30 %.
>
> Se usa en la página: https://aaramirez.github.io/seguros/01-que-es-el-seguro.html#01-lab-2

La lección práctica: una aseguradora puede vivir un tiempo de sus inversiones, pero no de por vida. Cuando las tasas bajan, el colchón financiero se encoge y la disciplina técnica vuelve a mandar. Los analistas miran el índice combinado justamente porque no depende del mercado financiero.

El dato sale de tres sistemas que tienen que coincidir: pólizas (primas), siniestros (pagos y reservas) y contabilidad. Cuando no coinciden, el indicador que ve el gerente no es el que ve el supervisor.

### Práctica (en el navegador): Arma el estado de resultados en una hoja de cálculo

En una hoja de cálculo (Google Sheets, LibreOffice Calc o Excel) reconstruye las cifras simuladas de Seguros Ejemplo.

1. En `A1:B5` escribe prima devengada 240, siniestros 150, adquisición 52,8, gastos 33,6 e inversiones 600.
2. En otra celda, el índice combinado: `=(B2+B3+B4)/B1`. En otra, el resultado técnico: `=B1-B2-B3-B4`.
3. Agrega una celda con la tasa (4,5 %) y calcula el resultado financiero y la utilidad antes de impuestos.
4. Sube los siniestros a 165 y observa las tres cifras. Luego baja la tasa a 2 %.

**Qué observar:** el índice combinado debe dar 98,5 % y el resultado técnico 3,6. Con 165 de siniestros el índice combinado pasa de 100 %, el técnico es negativo y las inversiones deciden si el año cierra en verde. Con la tasa en 2 % el financiero baja a 12, apenas cubre la pérdida técnica de 11,4 y el año queda en 0,6, casi en cero.

## Selección adversa y riesgo moral: lo que el asegurado sabe y la aseguradora no

El que compra sabe más de sí mismo que quien vende. Eso se llama **información asimétrica** (*information asymmetry*) y produce dos problemas con nombres propios.

La **selección adversa** (*adverse selection*) ocurre **antes** de firmar: quienes más probablemente van a reclamar son los que más quieren asegurarse. Si una aseguradora cobra lo mismo a todos, los buenos conductores encuentran el precio caro y se van, quedan los riesgosos, el costo promedio sube, hay que subir la prima y se van otros. Es una espiral.

El **riesgo moral** (*moral hazard*) ocurre **después**: quien está asegurado puede cuidar menos lo que tiene (dejar el auto sin llave) o usar más de lo necesario (pedir un estudio que no hace falta porque «ya está pagado»). No tiene por qué haber mala intención.

| Problema | Cuándo | Cómo se combate | Dónde vive en los sistemas |
|---|---|---|---|
| Selección adversa | Antes de firmar | Cuestionarios, precio según el riesgo, períodos de carencia, inspecciones | Cotizador, reglas de **suscripción** (*underwriting*, decidir si se acepta el riesgo), fuentes externas |
| Riesgo moral | Durante la vigencia | Deducible, coaseguro, bonificación por no reclamar (*no-claims bonus*), telemática (*telematics*) | *Core* de pólizas, siniestros |
| Fraude | Al reclamar o al firmar | Reglas, modelos, investigación | Siniestros y unidad antifraude |

El **deducible** (*deductible*) es la parte de cada siniestro que paga el asegurado (en el auto de Florencia, los primeros 300 de los daños propios). El **coaseguro** (*coinsurance*) es un porcentaje que también paga él, habitual en salud. La **carencia** (*waiting period*) es un plazo desde la firma en que ciertas coberturas todavía no aplican, para que nadie contrate el seguro cuando ya sabe que lo va a usar. El engaño deliberado ya no es riesgo moral sino fraude, con su propio [capítulo](https://aaramirez.github.io/seguros/15-fraude-en-seguros.html).

La telemática (una app o dispositivo que mide cómo se conduce) da información que antes no existía; Seguros Ejemplo ofrece la suya desde julio de 2025. No elimina el problema, pero lo achica.

## Aseguradoras, reaseguradoras, mutuales, corredores y agentes: quién es quién en la industria

*Diagrama: **Quién es quién.** La persona o empresa que compra llega a la aseguradora directamente o por un intermediario. La aseguradora cede parte del riesgo a una reaseguradora. Encima de todos, el supervisor de seguros autoriza, vigila y puede intervenir.* ([ver el diagrama](https://aaramirez.github.io/seguros/01-que-es-el-seguro.html#01-diagrama-6))

- **Aseguradora** (*insurer* o *carrier*): asume el riesgo, cobra la prima y paga los siniestros. Seguros Ejemplo es una. Suele pertenecer a accionistas que ponen capital y esperan una ganancia.
- **Mutual** (*mutual insurer*): una aseguradora propiedad de sus propios asegurados. No hay accionistas: si sobra, vuelve a los socios o se guarda; si falta, lo cubre el colchón o una cuota adicional, según el estatuto.
- **Reaseguradora** (*reinsurer*): la aseguradora de las aseguradoras. Seguros Ejemplo trabaja con Reaseguros Ejemplo.
- **Agente** (*agent*): vende en nombre de la aseguradora. Puede ser exclusivo de una sola.
- **Corredor** (*broker*): trabaja para el cliente, compara entre varias aseguradoras y le aconseja. Ivonne Echeverría, de Corredores Echeverría, lo es para el colectivo de salud de Farmacias Ejemplo.
- **Otros que venden**: el banco (**bancaseguros**, *bancassurance*), el comparador como ComparaFácil, el comercio y la app.
- **Lloyd's**: un mercado de Londres donde grupos de inversores asumen riesgos. Nació en el café de Edward Lloyd, que aparece mencionado por primera vez en 1688 y era el lugar donde se reunían quienes aseguraban barcos.
- **Supervisor** (*regulator* o *supervisor*): el organismo público que autoriza y vigila; en el país del curso, la Superintendencia de Seguros. Se ve en [Regulación y cumplimiento](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html).

## La aseguradora ficticia del curso y su clienta

**Seguros Ejemplo** es una aseguradora ficticia, mediana y de varios ramos: vida, salud, autos y patrimoniales. Tiene **850 empleados**, unas **520 000 pólizas vigentes** y unos 900 000 asegurados contando los colectivos. En 2028 emite 300 millones de dólares de primas, vende por corredores, bancos, agentes, internet y **afinidad** (*affinity*, venta a través de una entidad con la que el cliente ya tiene un vínculo, como un comercio o una asociación), y atiende con la línea **0800-555-0300**, que responde el centro de contacto Contacto Uno.

Su *core* (el sistema central de pólizas y facturación) es un producto de mercado comprado en 2012. Néstor Galván, arquitecto de sistemas, explicará ese mapa; Marisela Rengel, actuaria jefa, la tarifa, las reservas y el capital; Efraín Mujica, ajustador de autos, los siniestros; Begoña Almeida, cumplimiento.

La clienta es **Florencia Achával**, de 37 años. Su año 2028 es el hilo del curso:

| Fecha | Momento |
|---|---|
| 1 de enero | Entra al seguro de salud colectivo de Farmacias Ejemplo |
| 8 de enero | Cotiza el auto en ComparaFácil |
| 15 de enero | Empieza su póliza de auto |
| 1 de marzo | Compra un apartamento y asegura su casa con la hipoteca |
| 18 de marzo | Contrata un seguro de vida desde la app |
| 9 de mayo | La chocan por detrás un martes de lluvia |
| 15 de agosto | Cambia de auto |
| 15 de enero de 2029 | Renueva |

Cada capítulo sigue uno de esos momentos por las áreas y los sistemas.

Aquí te llevaste la idea de mutualizar; la matemática detrás de la ley de los grandes números está en [Probabilidad, capítulo 13](https://aaramirez.github.io/mate-probabilidad/13-sumas-y-teoremas-limite.html), y la forma de elegir el recargo sobre el costo esperado, en [Teoría del riesgo, capítulo 3](https://aaramirez.github.io/mate-teoria-del-riesgo/03-principios-de-prima.html).

**Lo que te llevas:** una aseguradora gana si cobra el precio justo por cada riesgo y si invierte bien el dinero que guarda mientras llega el siniestro.

> **Un caso real.** Una aseguradora mediana de la región creció rápido en autos bajando el precio a quienes más cotizaban en comparadores. El primer año todo se veía bien: muchas pólizas nuevas y pocos siniestros pagados, porque los pagos tardan. Al segundo año, cuando los talleres terminaron de facturar y aparecieron los reclamos pendientes, el índice combinado superó el 100 % y hubo que subir precios, con lo que se fueron primero los buenos conductores. El problema no fue vender mucho, sino no medir por segmento el costo real de lo vendido.

> **En la práctica.** Si trabajas en ventas, recuerda que la prima tiene que alcanzar para los siniestros: un descuento no es gratis, sale del margen o de la solvencia. Si trabajas en atención o siniestros, cada pago excesivo lo pagan todos los asegurados en la prima del año siguiente. Si trabajas en tecnología, la prima, la siniestralidad y las reservas salen de sistemas distintos: hacer que cuadren entre sí es trabajo de todos los días.

### Pruébate

- **¿Por qué la prima de Florencia (684) es mayor que el costo esperado de sus siniestros (410,40)?**
  Respuesta: Porque además hay que pagar gastos de administración (95,76), la comisión de quien la trajo (102,60) y dejar un margen (75,24).
- **Una aseguradora tiene prima devengada 100, siniestros 70, comisiones 20 y gastos 14. ¿Cuál es su índice combinado y qué significa?**
  Respuesta: 104 %. Pierde 4 en el negocio de asegurar; solo cierra en positivo si sus inversiones rinden más de 4.
- **¿Por qué vender más pólizas no protege a una aseguradora de un terremoto?**
  Respuesta: Porque los riesgos dejan de ser independientes: un mismo evento toca a muchos a la vez y el promedio no lo diluye.
- **¿Qué diferencia hay entre selección adversa y riesgo moral?**
  Respuesta: La selección adversa ocurre antes de firmar (quién decide asegurarse); el riesgo moral, después (cómo se comporta quien ya está asegurado).
- **¿En qué se diferencia una mutual de una aseguradora con accionistas?**
  Respuesta: La mutual es propiedad de sus asegurados: las ganancias y las pérdidas vuelven a ellos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *tontine* y por qué se considera un antecesor de algunos seguros de vida?
   Pista: busca «tontina historia».
2. ¿Cómo se llama el impuesto a las primas de seguro en tu país y quién lo recauda?
3. ¿Qué aseguradoras de tu país son mutuales o cooperativas?
4. ¿Qué es el «ciclo del mercado» (*underwriting cycle*) del que hablan los reaseguradores?
   Pista: busca «hard market soft market insurance».

### Para saber más

- [Lloyd's: el café de Edward Lloyd y el nacimiento del mercado (inglés)](https://www.lloyds.com/about-lloyds/history/coffee-and-commerce) · historia
- [IAIS (International Association of Insurance Supervisors, Asociación Internacional de Supervisores de Seguros): los principios básicos de seguros (inglés)](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma
- [Swiss Re Institute: estudios sigma sobre el mercado mundial (inglés)](https://www.swissre.com/institute/research/sigma-research.html) · lectura
- [EIOPA (European Insurance and Occupational Pensions Authority, Autoridad Europea de Seguros y Pensiones de Jubilación): estadísticas de seguros de Europa (inglés)](https://www.eiopa.europa.eu/tools-and-data/insurance-statistics_en) · datos
