---
titulo: "Canales y distribución: agentes, corredores, bancos y la venta digital"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 08 de 16"
url: https://aaramirez.github.io/seguros/08-canales-y-distribucion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Canales y distribución: agentes, corredores, bancos y la venta digital

*Florencia no fue a buscar un seguro de hogar: se lo ofreció la app de su banco el día que firmó la hipoteca. Este capítulo recorre quién vende los seguros, cuánto cobra cada uno y qué sistemas conectan la venta con la aseguradora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/08-canales-y-distribucion.html.

Miércoles 1 de marzo de 2028. Florencia acaba de comprar un apartamento con una hipoteca de 105 000 dólares a 20 años de Banco Ejemplo. En la app del banco, debajo del resumen de la hipoteca, aparece una tarjeta: «Protege tu casa: 16,50 al mes, se cobra con tu cuota. Seguros Ejemplo». Ella no había pensado en el seguro. Toca para leer.

Dos meses antes, de noche, había cotizado el auto en **ComparaFácil** y elegido a Seguros Ejemplo entre tres ofertas. Desde enero tiene el seguro de salud colectivo de su empresa, que administra una corredora. Tres ventas, tres caminos distintos, una sola aseguradora al final. A esos caminos se los llama **canales de distribución** (*distribution channels*).

> **Imagínalo así.** Una aseguradora es como una panadería que hornea en una cocina y vende en muchos lugares: su local, la tienda de la esquina, el supermercado y una app de reparto. El pan es el mismo, pero cada vendedor atiende distinto, cobra una parte distinta y es quien el cliente recuerda. Si la tienda de la esquina recomienda el pan por lo que gana y no por lo que el cliente quiere, el problema es de la panadería también.

## Por qué el seguro se vende y no se compra

Casi nadie despierta queriendo un seguro. Un teléfono se disfruta el primer día; un seguro, en el mejor de los casos, nunca se usa. Su valor es abstracto (una promesa), su costo es concreto (la cuota) y el riesgo se siente lejano hasta que ocurre. Por eso en la industria se repite que **el seguro se vende y no se compra**: alguien tiene que ponerlo delante en el momento en que la necesidad se ve.

Ese momento suele ser un **evento de vida**: comprar un auto, firmar una hipoteca, tener un hijo, abrir un negocio, empezar un empleo. Por eso los canales se pegan a esos eventos. A esto se llama **distribución** (*distribution*): todo lo que pasa para que un producto llegue a quien lo necesita, lo entienda y lo contrate. El intermediario es quien está entre la aseguradora y el cliente.

En las cifras de 2028 de Seguros Ejemplo, los 300 millones de primas emitidas entran así:

| Canal | % de la prima | Millones de dólares |
|---|---|---|
| Corredores | 45 % | 135 |
| Bancaseguros | 25 % | 75 |
| Agentes propios | 15 % | 45 |
| Digital directo y comparadores | 8 % | 24 |
| Afinidad y masivos | 7 % | 21 |

*Diagrama: **Los caminos hasta el cliente.** A la izquierda Seguros Ejemplo, a la derecha los asegurados. Cada carril es un canal, con su parte de la prima. Los intermediarios (corredor, banco, comercio) se quedan en medio; los canales directos (portal y app propios) no tienen a nadie en medio, y el comparador sí, aunque sea digital.* ([ver el diagrama](https://aaramirez.github.io/seguros/08-canales-y-distribucion.html#08-diagrama-1))

## Agentes y corredores: a quién representa cada uno

Se parecen, pero la diferencia es de fondo.

|  | **Agente** (*agent*) | **Corredor** (*broker*) |
|---|---|---|
| Representa a | La aseguradora | El cliente |
| Qué ofrece | Los productos de su aseguradora (o de las pocas con las que tiene contrato) | Una comparación entre varias aseguradoras |
| Qué hace | Vende, cobra a veces, acompaña | Analiza el riesgo, recomienda, negocia y acompaña |
| Quién le paga | La aseguradora, con comisión | La aseguradora con comisión, o el cliente con honorarios |

En España, como ejemplo de norma, el [Real decreto-ley 3/2020](https://www.boe.es/buscar/act.php?id=BOE-A-2020-1651) define al corredor como quien ofrece **asesoramiento independiente** basado en un análisis objetivo y personalizado, y distingue al agente, que actúa con un contrato de agencia con una o más aseguradoras. Cada país pone los nombres y los requisitos a su manera, y en casi todos hay que **registrarse** ante el supervisor para vender.

En Farmacias Ejemplo, la tesorera Leticia Valdés firma el contrato del colectivo de salud, pero quien lo preparó es **Ivonne Echeverría**, de Corredores Echeverría. Ella comparó ofertas, explicó el **deducible** (*deductible*, lo que paga el asegurado antes de que pague el seguro) de 150 dólares al año y ahora altas y bajas de empleados pasan por su oficina. Cuando Florencia tiene una duda sobre una consulta, puede llamar a Ivonne o a la línea de Seguros Ejemplo. Para la aseguradora, el corredor es un cliente más difícil de ganar y más fácil de perder: si se va, se lleva su cartera.

La tecnología de este canal es un **portal de corredores** (*broker portal*): cotiza, emite, consulta pólizas y siniestros, y descarga las liquidaciones de comisiones. Los corredores grandes prefieren conectar su propio sistema al de la aseguradora por **API** (*application programming interface*, interfaz de programación de aplicaciones: la puerta por la que un programa le pide datos a otro) o enviar **archivos en lote** (*batch files*, listas que se procesan de una vez), muchas veces con formatos de [ACORD](https://www.acord.org/standards-architecture/acord-data-standards).

*Diagrama: **A quién representa cada uno.** El agente queda del lado de la aseguradora; el corredor, del lado del cliente. La flecha gruesa marca la lealtad; la comisión sale, en los dos casos, de la prima.* ([ver el diagrama](https://aaramirez.github.io/seguros/08-canales-y-distribucion.html#08-diagrama-2))

## Bancaseguros: el seguro que viene con la hipoteca

**Bancaseguros** (*bancassurance*) es vender seguros a través de un banco. Al banco le conviene porque cobra una comisión y porque algunos seguros protegen su préstamo; a la aseguradora le conviene porque llega a clientes en el momento en que deciden y con un cobro que ya funciona.

El 1 de marzo Florencia ve dos seguros ligados a la hipoteca:

- **Desgravamen** (*credit life insurance*): paga al banco el saldo de la deuda si ella muere (según las condiciones). Cuesta 0,035 % del saldo al mes, así que el primer mes son 105 000 × 0,035 % = **36,75** dólares, y baja a medida que paga. Lo cubre también Seguros Ejemplo, con un seguro de vida colectivo de deudores de Banco Ejemplo, aunque ella lleve el hogar a otra aseguradora.
- **Hogar**: cubre el edificio (110 000, el costo de reconstruirlo) y el contenido (12 000), con incendio, terremoto (deducible del 2 % de la suma del edificio, 2 200) y daños por agua. La prima neta es **198,00** al año, o sea 16,50 al mes.

El banco queda como **beneficiario preferente** (*loss payee*) de la póliza de hogar: si la casa se quema, primero cobra quien tiene la garantía. Ese seguro no es obligatoriamente de Seguros Ejemplo: Florencia puede contratar en otra aseguradora y **endosarlo** al banco (dejar en la póliza que el banco tiene prioridad). Ofrecerle esa opción con claridad es parte de la venta correcta.

Detrás de los 16,50 hay dos pagos: la aseguradora recibe la prima y le paga al banco su **comisión** (*commission*), el 25 %, o sea **49,50** dólares al año. Lo que le queda, 148,50, tiene que cubrir siniestros, gastos y margen.

*Diagrama: **Del botón en la app del banco a la póliza en el core.** Cuatro participantes: Florencia, el banco, el motor de tarifas y el *core* (el sistema que administra las pólizas) de la aseguradora. ① Toca la oferta. ② El banco manda por API los datos de la hipoteca y la vivienda. ③ El motor responde la prima. ④ Ella acepta. ⑤ El *core* emite `HO-2028-022187` con el banco como beneficiario. ⑥ Cada mes el banco cobra con la cuota y manda la prima. ⑦ La aseguradora liquida la comisión.* ([ver el diagrama](https://aaramirez.github.io/seguros/08-canales-y-distribucion.html#08-diagrama-3))

Las piezas técnicas son las mismas en casi todos los bancos:

1. Una **API** entre el banco y la aseguradora: el banco no necesita el sistema de pólizas, solo pide una cotización y después una emisión.
2. El **consentimiento** (*consent*) del cliente para compartir sus datos: el banco sabe mucho de ella, pero eso no autoriza a mandarlo todo.
3. Un **archivo diario** o una liquidación mensual que cuadra lo cobrado por el banco contra lo emitido por la aseguradora. Si no cuadran, alguien cree estar asegurado y no lo está.

Cómo funciona el préstamo del lado del banco está en el [capítulo 4 de Cómo funciona un banco](https://aaramirez.github.io/banca/04-el-credito-de-punta-a-punta.html). El paso a paso de la venta lo sigue este laboratorio.

> **Laboratorio interactivo: La hipoteca de la clienta: de la oferta en la app a la póliza en el core**
>
> Avanza paso a paso desde la oferta del banco hasta la primera liquidación. En cada paso mira qué sistema actúa, qué dato viaja y quién cobra qué.
>
> Se usa en la página: https://aaramirez.github.io/seguros/08-canales-y-distribucion.html#08-lab-2

## Afinidad y masivos: el seguro en la factura del teléfono

Un canal de **afinidad** (*affinity*) usa la relación que una empresa ya tiene con sus clientes: la tienda que vende un televisor ofrece la garantía extendida, la aerolínea el seguro del viaje, la operadora de teléfono el seguro contra robo del equipo. Son seguros **masivos** (*mass-market insurance*): mucha gente, primas pequeñas, pocas preguntas.

Lo que los hace funcionar es el cobro. La prima de 3 o 4 dólares al mes viaja en la factura o en la compra, así que no hay que cobrarla por separado. La aseguradora suele emitir una **póliza colectiva** (*group policy* o *master policy*): la empresa es el **tomador** (*policyholder*, quien contrata) y cada cliente queda como asegurado con un certificado. Las altas y bajas llegan en archivos en lote, a veces llamados **bordereaux** (listados de la cartera).

El riesgo de este canal es vender sin que el cliente se entere: una casilla ya marcada, un cargo de pocos dólares en la factura que nadie lee. Por eso muchas normas exigen aceptación explícita y la posibilidad de cancelar fácil.

## Venta directa y digital

En la **venta directa** (*direct-to-consumer*) no hay intermediario: el portal, la app o el teléfono de la aseguradora. El **comparador** (*aggregator* o *price comparison website*) sí es un intermediario, aunque sea una pantalla: Florencia vio tres precios (684, 712 y 745 dólares de prima neta) y ComparaFácil cobra por llevar el cliente. En su póliza de auto, esa comisión son 102,60 dólares, el 15 % de los 684.

Para que un comparador muestre un precio en pantalla, el **motor de tarifas** (*rating engine*) de la aseguradora recibe los datos y responde en menos de 300 milisegundos; el de Seguros Ejemplo atiende unas 35 000 cotizaciones al día. Si tarda, el comparador muestra la oferta de otra. Qué calcula ese motor es el [capítulo 6](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html).

El **seguro embebido** (*embedded insurance*) va un paso más allá: el seguro está dentro de la compra de otra cosa, sin salir de ella. Quien compra un auto, un viaje o un teléfono lo agrega con un toque porque la plataforma del vendedor llama a la API de la aseguradora y emite en el momento. La tarjeta que Florencia vio en la app del banco es un caso: la venta ocurre dentro de la hipoteca, no en el sitio de la aseguradora.

### Práctica (en la terminal): Simula el comparador: quién gana la venta

Vas a ver cómo cambia el ganador según el precio, el tiempo de respuesta y la comisión. Solo necesitas Python.

1. Crea un archivo `comparador.py` con este código.

```
ofertas = [
    # aseguradora, prima neta, comisión del comparador, respuesta en ms
    ("Seguros Ejemplo", 684.00, 0.15, 240),
    ("Aseguradora B",   712.00, 0.12, 180),
    ("Aseguradora C",   745.00, 0.18, 280),
]
LIMITE_MS = 300

vivas = [o for o in ofertas if o[3] <= LIMITE_MS]
for nombre, prima, comision, ms in sorted(vivas, key=lambda o: o[1]):
    print(f"{nombre:16s} prima {prima:7.2f}  comisión {prima * comision:6.2f}  le queda {prima * (1 - comision):7.2f}  ({ms} ms)")
for nombre, prima, comision, ms in ofertas:
    if ms > LIMITE_MS:
        print(f"{nombre}: no aparece, respondió en {ms} ms")
```

2. Ejecútalo.

```
# Windows (PowerShell)
python comparador.py

# macOS y Linux
python3 comparador.py
```

3. Cambia el tiempo de Seguros Ejemplo a `350` y vuelve a ejecutar; luego ponlo en `240` y cambia su comisión a `0.20`.

**Qué observar:** si la respuesta pasa del límite, la mejor oferta desaparece de la pantalla. Subir la comisión no cambia el precio que ve la clienta, pero deja menos a la aseguradora: con 20 % le quedan 547,20 en lugar de 581,40. Los nombres y el límite de 300 ms son los del ejemplo; las otras dos ofertas son inventadas salvo sus precios.

## Comisiones, sobrecomisiones y el costo de adquisición

La **comisión** es lo que el intermediario cobra por cada venta o por cada renovación, casi siempre un porcentaje de la prima. La **sobrecomisión** (*override* o *contingent commission*) es un pago extra por volumen o por calidad: si el corredor supera una meta o sus clientes tienen pocos siniestros. A todo lo que cuesta conseguir y mantener la venta (comisiones, sobrecomisiones, publicidad, el comparador, los sistemas de venta) se lo llama **costo de adquisición** (*acquisition cost*).

El cliente paga ese costo dentro de la prima. En la del auto de Florencia:

| Parte de los 684,00 | Dólares | % |
|---|---|---|
| Siniestros esperados | 410,40 | 60 % |
| Gastos de administración | 95,76 | 14 % |
| Adquisición (comisión de ComparaFácil) | 102,60 | 15 % |
| Margen | 75,24 | 11 % |

*Diagrama: **De qué está hecha la prima del auto.** Una sola barra de 684 dólares partida en cuatro. El canal es el 15 % de este producto; en el hogar vendido por el banco es el 25 %. El impuesto del 10 % se suma aparte y no forma parte de la prima.* ([ver el diagrama](https://aaramirez.github.io/seguros/08-canales-y-distribucion.html#08-diagrama-4))

En el conjunto de Seguros Ejemplo, la adquisición y las comisiones suman **52,8 millones**, el 22 % de la prima devengada retenida (240 millones). Con los siniestros (62,5 %) y los gastos de administración (14 %) forman el **índice combinado** (*combined ratio*) del 98,5 %: por cada 100 de prima, 98,50 se van y queda un resultado técnico de 1,50 (el [capítulo 1](https://aaramirez.github.io/seguros/01-que-es-el-seguro.html) lo presenta). Un punto de adquisición vale 2,4 millones.

La trampa de pensar solo en el costo: el canal más barato puede ser el que peor retiene, o el que trae más siniestros. El laboratorio permite mover la mezcla y ver las tres cosas juntas. Las cifras por canal son **simuladas** y se eligieron para que la mezcla de 2028 reproduzca los totales de la compañía.

> **Laboratorio interactivo: Mezcla de canales: costo, retención y ganancia**
>
> Mueve cuánto vende cada canal y observa el costo de adquisición, la **siniestralidad** (*loss ratio*, la parte de la prima que se va en pagar siniestros), cuánta prima sigue en cartera después de cinco años y el resultado técnico.
>
> Los pesos se ajustan para sumar 100 %. Cifras por canal simuladas: la mezcla de 2028 reproduce la compañía (índice combinado 98,5 %). Prima devengada retenida: 240 millones. Administración: 14 % en todos.
>
> Se usa en la página: https://aaramirez.github.io/seguros/08-canales-y-distribucion.html#08-lab-1

## Conducta de mercado: vender lo que el cliente necesita y explicarlo bien

La **conducta de mercado** (*market conduct*) es cómo se comporta el que vende. El problema de base es la **asimetría de información**: el vendedor entiende la póliza y el cliente no. Con una comisión de por medio, hay un **conflicto de interés** (*conflict of interest*): vender lo que más paga o lo que más sirve. La **IAIS** (*International Association of Insurance Supervisors*, asociación internacional de supervisores de seguros) lo trata en dos de sus **ICP** (*Insurance Core Principles*, principios básicos de seguros): el **ICP 18**, sobre los intermediarios, y el **ICP 19**, sobre la conducta de negocios, que pide evitar o gestionar esos conflictos. En la Unión Europea, la directiva de distribución de seguros o **IDD** (*Insurance Distribution Directive*) exige, entre otras cosas, que en los seguros de no vida se entregue antes de contratar un documento corto y comparable con lo que se cubre y lo que no; la [EIOPA](https://www.eiopa.europa.eu/browse/regulation-and-policy/insurance-distribution-directive-idd_en) (*European Insurance and Occupational Pensions Authority*, autoridad europea de seguros y pensiones de jubilación) reúne sus guías. En el Reino Unido, el regulador financiero, la **FCA** (*Financial Conduct Authority*, autoridad de conducta financiera), fijó el [Consumer Duty](https://www.fca.org.uk/firms/consumer-duty), que obliga a buscar buenos resultados para el cliente.

Una venta correcta deja un rastro, y el sistema lo guarda:

1. **Qué se necesita:** preguntas sobre la casa, la deuda, lo que ya tiene.
2. **Qué se ofrece:** la cobertura que responde a eso, con sus exclusiones y su deducible.
3. **Cómo se explica:** documento corto, precio total, comisión cuando la norma la exige.
4. **Que aceptó:** consentimiento con fecha y versión de los documentos.
5. **Que puede arrepentirse:** muchas leyes dan un plazo de desistimiento.

*Diagrama: **Una venta que se puede defender.** Cinco pasos en fila, cada uno con la evidencia que queda guardada. Si un reclamo llega dos años después, la aseguradora responde con la evidencia, no con la memoria del vendedor.* ([ver el diagrama](https://aaramirez.github.io/seguros/08-canales-y-distribucion.html#08-diagrama-5))

Un ejemplo incómodo: en el hogar de Florencia el banco gana 49,50 al año. No hay nada malo en ello si ella sabe que puede elegir otra aseguradora, entiende que el terremoto tiene un deducible del 2 % de la suma del edificio (2 200) y el precio es claro. El problema aparece cuando la pantalla sugiere que sin ese seguro no hay hipoteca y no es cierto.

### Práctica (en el navegador): Lee cómo define una ley al agente y al corredor

Vas a buscar en el texto oficial de una norma las diferencias entre intermediarios.

1. Abre el [Real decreto-ley 3/2020 en el BOE](https://www.boe.es/buscar/act.php?id=BOE-A-2020-1651) (*Boletín Oficial del Estado*, el diario oficial de España). Es el Real decreto-ley 3/2020 de España, como ejemplo; no es la ley del país del caso.
2. Con la búsqueda de tu navegador (Ctrl+F, o Cmd+F en macOS) busca «Son corredores de seguros» y lee la definición.
3. Busca «contrato de agencia» y mira cómo se define a los agentes y a los operadores de banca-seguros.
4. Anota en dos columnas: a quién representa cada uno y qué debe informar al cliente.

**Qué observar:** la palabra clave del corredor es «independiente»; la del agente, el contrato con la aseguradora. En tu país los nombres pueden cambiar, pero la pregunta es la misma: ¿quién le paga a la persona que me está recomendando este seguro, y a quién representa?

> **Un caso real.** Una aseguradora mediana de la región vendía el seguro de hogar junto con los créditos de un banco y notó que muchas pólizas no llegaban a existir: el banco cobraba la prima, pero el archivo diario de altas fallaba en silencio cuando faltaba un dato de la vivienda. Lo descubrió con un reclamo. Desde entonces compara cada mañana lo cobrado contra lo emitido y devuelve al banco cada caso que no cuadra.

> **En la práctica.** Si vendes, explica primero qué no cubre. Si estás en finanzas, mira comisiones por canal junto con la retención y la siniestralidad, no solas. Si estás en tecnología, los puntos frágiles son las conexiones con bancos, comparadores y comercios: tiempos de respuesta, datos incompletos, duplicados y la conciliación diaria. Si estás en cumplimiento, pide la evidencia de cada venta, no solo la póliza.

Los canales a fondo, con sus modelos de compensación, su regulación y su tecnología, están en [Canales y distribución de seguros](https://aaramirez.github.io/distribucion-de-seguros/temario.html); quién atiende al asegurado después de la venta, en el [capítulo siguiente](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html).

**Lo que te llevas:** el canal decide el costo, la calidad de la venta y quién es dueño de la relación con el cliente.

### Pruébate

- **¿A quién representa un agente y a quién un corredor?**
  Respuesta: El agente, a la aseguradora con la que tiene contrato; el corredor, al cliente, con asesoramiento independiente.
- **¿Cuánto cuesta el desgravamen el primer mes y por qué baja después?**
  Respuesta: 105 000 × 0,035 % = 36,75. Baja porque se calcula sobre el saldo, que se va reduciendo.
- **¿Qué significa que Banco Ejemplo sea beneficiario preferente?**
  Respuesta: Que si hay un siniestro de la casa, el banco cobra primero, hasta lo que se le deba.
- **¿Por qué un comparador rápido importa?**
  Respuesta: Si la aseguradora tarda más que el límite, su precio no aparece y pierde la venta aunque sea el más barato.
- **¿Por qué el canal más barato no siempre es el mejor?**
  Respuesta: Porque puede tener menos retención o más siniestros; hay que mirar las tres cosas juntas.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué requisitos pide el supervisor de tu país para ser corredor o agente de seguros?
   Pista: busca «registro de intermediarios de seguros» y el nombre del país.
2. ¿Qué es un MGA (*managing general agent*) y qué tareas puede hacer en nombre de una aseguradora?
   Pista: busca «managing general agent».
3. ¿En qué países está prohibido o limitado que el banco obligue a contratar el seguro con su aseguradora?
   Pista: busca «venta atada» o «tying» junto a «bancaseguros».
4. ¿Cómo se calcula el valor de vida de un cliente (*customer lifetime value*)?
   Pista: busca «valor de vida del cliente seguros».
5. ¿Qué son los costos de adquisición diferidos o *DAC* (*deferred acquisition costs*) y por qué figuran como un activo?
   Pista: busca «deferred acquisition costs insurance».

### Para saber más

- [IAIS: principios básicos de seguros (ICP 18 y 19), en inglés](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma
- [EIOPA: directiva de distribución de seguros (inglés)](https://www.eiopa.europa.eu/browse/regulation-and-policy/insurance-distribution-directive-idd_en) · norma
- [BOE: Real decreto-ley 3/2020, distribución de seguros](https://www.boe.es/buscar/act.php?id=BOE-A-2020-1651) · norma
- [FCA: Consumer Duty (inglés)](https://www.fca.org.uk/firms/consumer-duty) · referencia
- [Swiss Re Institute: informes sigma sobre el mercado de seguros (inglés)](https://www.swissre.com/institute/research/sigma-research.html) · lectura
