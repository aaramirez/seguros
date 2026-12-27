---
titulo: "Reaseguro: el seguro de las aseguradoras"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 10 de 16"
url: https://aaramirez.github.io/seguros/10-reaseguro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Reaseguro: el seguro de las aseguradoras

*Noviembre de 2028: una planta de Laboratorios Ejemplo pide un seguro de incendio por 20 millones de dólares, mucho más de lo que Seguros Ejemplo quiere arriesgar en un solo edificio. Y el 1 de enero vence el contrato que la protege de un terremoto. Este capítulo reparte el riesgo y sigue las cuentas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/10-reaseguro.html.

Martes 14 de noviembre de 2028. En la oficina de **Marisela Rengel**, actuaria jefa de Seguros Ejemplo, hay dos carpetas. En la primera, una solicitud: la planta de **Laboratorios Ejemplo**, proveedor de Farmacias Ejemplo, quiere asegurarse contra incendio por **20 millones de dólares**. En la segunda, el calendario de la renovación: el 1 de enero vence el reaseguro de la compañía. Florencia, que desde su puesto de logística depende de esa planta para surtir sus sucursales, no sabe nada de esto. Pero si la planta se quema, quiere que alguien pague.

El patrimonio de Seguros Ejemplo es de 180 millones. Un incendio total de esa planta se comería una décima parte de golpe. Marisela no va a rechazar el negocio ni a quedarse con todo: va a **reasegurarlo**.

*Diagrama: **Quién le asegura a quién.** El asegurado paga prima a la aseguradora, que cede parte al reasegurador; el reasegurador también se protege con otros (la retrocesión). El cliente solo tiene contrato con su aseguradora: si el reasegurador no paga, ella sigue debiendo al asegurado.* ([ver el diagrama](https://aaramirez.github.io/seguros/10-reaseguro.html#10-diagrama-1))

## La analogía del que presta y le pide a un amigo que le comparta el riesgo

Imagina que le prestas 1 000 dólares a un conocido. Si no te los devuelve, te duele. Entonces un amigo te dice: «pongo 800 de esos 1 000; si paga, me das mi parte de los intereses; si no paga, pierdo yo también». Sigues siendo tú quien firmó el préstamo y quien responde, pero tu riesgo máximo bajó a 200.

> **Imagínalo así.** El **reaseguro** (*reinsurance*) es el seguro que compra una aseguradora. Quien lo vende es el **reasegurador** (*reinsurer*); quien lo compra es la **cedente** (*cedant* o *ceding insurer*), porque «cede» parte del riesgo. La parte que se queda es su **retención** (*retention*).

El cliente no contrata al reasegurador ni se entera. La póliza de Laboratorios Ejemplo es con Seguros Ejemplo por los 20 millones completos.

## Para qué sirve: aguantar catástrofes, suscribir riesgos grandes y estabilizar el resultado

Las aseguradoras ganan cuando los siniestros son previsibles. El reaseguro existe para lo que no lo es:

1. **Aguantar una catástrofe.** Un terremoto no toca una casa, toca miles a la vez. Seguros Ejemplo asegura 125 000 hogares y también empresas en la misma ciudad.
2. **Suscribir riesgos grandes** que solos serían demasiado: la planta, un hospital, un centro comercial.
3. **Estabilizar el resultado.** Un año sin grandes siniestros y otro con dos pesan distinto si parte se cedió.
4. **Aliviar capital:** con menos riesgo retenido, el supervisor exige menos, como se ve en [Solvencia e IFRS 17](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html).

El precio es obvio: **se cede prima**. De las primas emitidas de 300 millones de 2028, Seguros Ejemplo cede 50 y retiene 250. En los años buenos el reasegurador se lleva parte de la ganancia; en los malos devuelve.

## Proporcional y no proporcional

Hay dos grandes formas de repartir.

### Proporcional: cuota parte y excedente

En el reaseguro **proporcional** (*proportional*) se reparten la prima y cada siniestro **en la misma proporción**.

- **Cuota parte** (*quota share*): la cedente entrega un porcentaje fijo de cada póliza, por ejemplo el 40 %. Recibe de vuelta una **comisión de reaseguro** (*ceding commission*) que ayuda a cubrir sus gastos de venta.
- **Excedente** (*surplus*): la cedente fija una retención en dinero, llamada **línea** (*line*), y el contrato toma lo que sobra, hasta un número de líneas. El porcentaje cambia de riesgo en riesgo.

El excedente de incendio de Seguros Ejemplo tiene **retención de 2 millones y 9 líneas**: capacidad de 2 + 9 × 2 = **20 millones**. Un riesgo de 1 millón se queda entero en casa. Un riesgo de 12 millones se reparte 2/12 (16,7 %) para la cedente y 10/12 para el reaseguro, y en esa misma proporción van la prima y los siniestros.

*Diagrama: **Tres riesgos con el excedente de 2 M y 9 líneas.** Cada barra es la suma asegurada; la parte de la izquierda la retiene Seguros Ejemplo y el resto va al contrato. Con cuota parte, todas las barras tendrían el mismo porcentaje; con excedente, los riesgos grandes ceden mucho más que los chicos.* ([ver el diagrama](https://aaramirez.github.io/seguros/10-reaseguro.html#10-diagrama-2))

En **vida**, Seguros Ejemplo usa un excedente con retención de **150 000 por vida**. La póliza temporal de 80 000 de Florencia se queda entera. Si alguien contratara 400 000, los reaseguradores tomarían 250 000.

### Práctica (en el navegador): Un excedente en una hoja de cálculo

En una hoja de cálculo en línea, reparte seis riesgos entre la cedente y el excedente de 2 millones y 9 líneas.

1. En la fila 1 pon los encabezados de las columnas A a E: riesgo, suma en millones, retenida, cedida y sin cubrir. En las filas 2 a 7 escribe seis riesgos, con la suma en la columna B: 1, 2, 6, 12, 20 y 30.
2. En F1 escribe «Retención» y en G1, el número 2.
3. En C2 (parte retenida) escribe `=SI(B2<=$G$1;1;$G$1/B2)`.
4. En D2 (parte cedida al contrato) escribe `=(MIN(B2;10*$G$1)-MIN(B2;$G$1))/B2`.
5. En E2 (parte sin cubrir, para facultativo) escribe `=MAX(B2-10*$G$1;0)/B2`. Copia las tres fórmulas hasta la fila 7 y comprueba que C + D + E = 1. En una hoja en inglés, `SI` es `IF` y los argumentos se separan con comas.
6. Cambia G1 de 2 a 3 (retención 3 M, capacidad 30 M).

**Qué observar:** con la retención en 2, la fila de 30 M tiene una tercera parte fuera del contrato. Al subirla a 3 esa parte desaparece porque la capacidad crece a 30 M, pero la cedente retiene más en todos los riesgos de más de 2 M: en el de 12 M pasa de 16,7 % a 25 %.

### No proporcional: exceso de pérdida

En el reaseguro **no proporcional** (*non-proportional*) la prima no se reparte como el riesgo: el reasegurador cobra un precio por pagar solo lo que **pase de cierto monto**.

- **Exceso de pérdida** (*excess of loss*, XL): paga la parte de un siniestro que supera una **prioridad** o retención, hasta un límite. Se escribe «500 000 xs 250 000»: paga hasta 500 000 *en exceso de* 250 000.
- **Por riesgo:** la regla se aplica a cada póliza o siniestro por separado. En autos, Seguros Ejemplo tiene un XL de 500 000 xs 250 000: ante un daño a terceros de 900 000, se queda con 250 000, el reasegurador paga 500 000 y, como el contrato se agota en 750 000, los 150 000 restantes vuelven a ella. El choque de Florencia, de 2 870, ni lo roza.
- **Por evento** (*per event*, catástrofe o **cat XL**): suma **todos los siniestros de un mismo evento**, como un terremoto. La cedente tiene una retención de 15 millones y dos **capas** (*layers*): **35 millones en exceso de 15** (cubre de 15 a 50) y **70 en exceso de 50** (de 50 a 120).

Un ejemplo: un terremoto cuesta 60 millones a Seguros Ejemplo. Ella paga 15, la primera capa paga 35 y la segunda paga 10.

*Diagrama: **La torre de catástrofe de Seguros Ejemplo.** De abajo hacia arriba: la retención de 15 M, la capa de 35 M, la capa de 70 M y lo que quede por encima de 120 M, que vuelve a la compañía. La línea de puntos marca la pérdida de 1 en 200 años (110 M), que cabe dentro de la torre.* ([ver el diagrama](https://aaramirez.github.io/seguros/10-reaseguro.html#10-diagrama-3))

> **Laboratorio interactivo: Arma el programa de reaseguro y lanza un año**
>
> Elige cuota parte, retención de catástrofe, hasta dónde llega la torre y qué contratos compras. Antes de lanzar el terremoto, apuesta cuánto patrimonio queda. Mira cuánto paga cada contrato en un año normal y en uno con terremoto.
>
> Simulado, en millones. Año normal: 180,5 M de siniestros brutos, de los que el excedente recobra 24, autos 1,5 y vida 5. Primas cedidas: excedente 29, autos 3, vida 8 y las capas según su altura (10 con la torre del curso). Primas brutas devengadas 290, gastos 86,4. La cuota parte paga 33 % de comisión. Sin impuestos ni inversiones.
>
> Se usa en la página: https://aaramirez.github.io/seguros/10-reaseguro.html#10-lab-1

Cuando una capa paga, se «gasta», y suele volver a comprarse de inmediato pagando una **prima de reposición** (*reinstatement premium*), proporcional a lo que se usó. Por eso un año de terremoto duele dos veces: la retención y la reposición. Los límites, número de reposiciones y exclusiones van escritos en el contrato.

## Facultativo y automático: el riesgo uno por uno y el contrato para toda la cartera

Los contratos anteriores son **automáticos** u **obligatorios** (*treaty*): todo riesgo que cumpla las condiciones queda cedido sin preguntar. El reasegurador acepta la cartera completa y confía en cómo la cedente suscribe.

El reaseguro **facultativo** (*facultative*) se negocia **riesgo por riesgo**: la cedente ofrece uno en particular y cada reasegurador decide si lo toma. Se usa cuando el riesgo se sale del contrato: una suma mayor que la capacidad de 20 millones, una actividad excluida o un riesgo raro. Toma más tiempo y el precio se cotiza aparte.

*Diagrama: **Qué camino sigue un riesgo de incendio.** ① Llega la solicitud. ② Se revisa si cabe en el contrato automático (actividad y suma). ③ Si cabe, la emisión lo cede sola. ④ Lo que pasa de 20 millones, o está excluido, va a facultativo: hay que conseguir quién lo tome antes de dar cobertura. ⑤ Sin respaldo, no se emite o se emite por menos.* ([ver el diagrama](https://aaramirez.github.io/seguros/10-reaseguro.html#10-diagrama-4))

> **Laboratorio interactivo: Emite el seguro de la planta y mira el reparto**
>
> La planta de Laboratorios Ejemplo pide 20 millones. Antes de emitir, apuesta qué parte de la prima se queda Seguros Ejemplo. Luego cambia la suma asegurada, quema una parte y mira quién paga.
>
> Simulado: prima de 1,5 por mil de la suma; excedente con retención de 2 M y 9 líneas (líder Reaseguros Ejemplo 40 %, otros dos 35 % y 25 %) y comisión del 30 %; lo que pasa de 20 M va a un facultativo con comisión del 20 %. Sin prima de reposición.
>
> Se usa en la página: https://aaramirez.github.io/seguros/10-reaseguro.html#10-lab-2

## El mercado: reaseguradores, corredores de reaseguro y las renovaciones del 1 de enero

Los reaseguradores son pocos comparados con las aseguradoras y operan en todo el mundo: **Swiss Re** y **Munich Re** son ejemplos públicos. Los **corredores de reaseguro** (*reinsurance brokers*) arman el programa de la cedente, lo ofrecen a varios mercados y reparten cada contrato en porcentajes. Uno de ellos fija las condiciones, el **líder** (*lead*), y los demás se suman.

En Seguros Ejemplo, el líder es **Reaseguros Ejemplo**. Una gran parte de los contratos del mundo vence el **31 de diciembre** y se renueva el **1 de enero**, así que el último trimestre es la temporada de Marisela: prepara datos de la cartera, el corredor pide cotizaciones, se negocia el precio y las condiciones, y se firma. En noviembre de 2028, la planta de Laboratorios ya entra en las cifras de la renovación del 1 de enero de 2029.

El otro lado del mercado es el **ciclo**: después de un año de grandes catástrofes, el reaseguro suele encarecerse y las retenciones subir; tras años tranquilos, abaratarse. Además, el reasegurador puede no pagar: por eso se mira su **calificación** (*rating*) y no se pone todo en uno solo. La asociación internacional de supervisores de seguros, la **IAIS** (*International Association of Insurance Supervisors*), pide en su principio básico de seguros (**ICP**, *Insurance Core Principle*) 13, dedicado al reaseguro, que cada cedente tenga un programa acorde con su negocio y su capital, con límites de exposición y control interno.

## La operación: cesiones, cuentas técnicas, bordereaux y recobros al reasegurador

El contrato es la parte corta. La operación se repite miles de veces:

1. **Cesión** (*cession*): al emitir o cambiar una póliza, el sistema de reaseguro aplica las reglas del contrato y anota cuánta prima y cuánto riesgo van a cada reasegurador.
2. **Bordereau** (*bordereaux*, en plural): la lista periódica de pólizas cedidas y siniestros, que se envía al corredor o al reasegurador.
3. **Cuenta técnica** (*technical account*): el estado de cuenta del período. Prima cedida, menos la comisión, menos los siniestros que toca cobrar, es lo que se paga (o se recibe).
4. **Recobro** (*recovery*): cuando hay un siniestro, la cedente pide su parte. Para uno muy grande, el contrato suele permitir pedir el **pago al contado** (*cash call*) sin esperar la cuenta trimestral.

Si la planta se asegura con una prima de 30 000 (número simulado) y el 90 % va al excedente, se ceden 27 000; con una comisión del 30 %, la cuenta de la planta dice que Seguros Ejemplo paga 18 900: 7 560 al líder (40 %), 6 615 a un segundo reasegurador (35 %) y 4 725 a un tercero (25 %). Los porcentajes también son ejemplos.

*Diagrama: **De la póliza a la cuenta técnica.** El *core* avisa la emisión o el siniestro al sistema de reaseguro, que calcula la cesión según el contrato; con las cesiones arma el *bordereau* y la cuenta, los envía al corredor y los reaseguradores, y registra los saldos en contabilidad.* ([ver el diagrama](https://aaramirez.github.io/seguros/10-reaseguro.html#10-diagrama-5))

*Diagrama: **Dónde vive el reaseguro.** A la izquierda, los sistemas que originan datos: el *core* de pólizas y el de siniestros. En el centro, el módulo de reaseguro con los contratos cargados como reglas. A la derecha, quién consume: contabilidad (con IFRS 17, o NIIF 17, la norma internacional de contabilidad de los seguros), el modelo de catástrofe, el supervisor y los reaseguradores.* ([ver el diagrama](https://aaramirez.github.io/seguros/10-reaseguro.html#10-diagrama-6))

Los errores típicos son de datos: una póliza sin código de actividad, un siniestro sin evento asignado o una suma que se cambió en el *core* y no llegó al reaseguro. Cualquiera significa dinero que no se recobra o prima mal cedida. Para que los distintos participantes hablen el mismo idioma existen estándares: **ACORD** (*Association for Cooperative Operations Research and Development*, la asociación que publica estándares de datos del sector) tiene para reaseguro y grandes riesgos mensajes para colocar, liquidar y contabilizar en XML (*Extensible Markup Language*, lenguaje de marcado extensible) y en JSON (*JavaScript Object Notation*, notación de objetos de JavaScript), dos formatos para que un sistema le pase datos a otro. Contablemente, el reaseguro que se compra se registra aparte del seguro que se vende, como se ve con IFRS 17 (la norma internacional de contabilidad de los contratos de seguro, en español NIIF 17) en el capítulo de [solvencia](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html); la parte del reasegurador en las reservas, en [Reservas e inversiones](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html).

## El precio y la modelación de catástrofes

El precio de un exceso de pérdida sale de cuántas veces se espera que una pérdida llegue a la capa, más un margen. Como los terremotos son raros, no bastan los datos propios: se usan **modelos de catástrofe** (*catastrophe models*), que simulan miles de años de eventos sobre las direcciones y tipos de construcción de cada póliza y devuelven una curva de probabilidad de pérdida. De ahí sale la **pérdida máxima probable** (PML, *Probable Maximum Loss*): para Seguros Ejemplo, la pérdida de **1 en 200 años** es 110 millones, es decir, una probabilidad de 0,5 % de que un año la supere.

Estos modelos se consolidaron después del huracán Andrew (Florida, 1992): según el Insurance Information Institute, once aseguradoras de propiedad quedaron insolventes por sus pérdidas, y el reaseguro de catástrofe escaseó.

### Práctica (en la terminal): Simula la capa de catástrofe

Con Python y sin bibliotecas, simula un millón de años de terremotos y mide cuánto recupera el programa. Crea `capas.py` con este contenido.

```
import random

random.seed(2028)
ANOS = 1_000_000
RETENCION, LIMITE = 15, 120          # millones: dos capas, 35 xs 15 y 70 xs 50
x0, alfa = 14.5, 1.5                 # tamaño de un terremoto que daña (simulado)

recobros, peores = [], []
for _ in range(ANOS):
    perdida = 0.0
    if random.random() < 0.10:       # hay un terremoto que daña 1 año de cada 10
        perdida = x0 / random.random() ** (1 / alfa)
    paga = min(max(perdida - RETENCION, 0), LIMITE - RETENCION)
    recobros.append(paga)
    peores.append((perdida, perdida - paga))

brutas = sorted(p[0] for p in peores)
netas = sorted(p[1] for p in peores)
i = int(ANOS * 0.995)                # 1 en 200 años
con_recobro = sum(1 for r in recobros if r > 0)
print(f"Recobro medio al año: {sum(recobros) / ANOS:.2f} M")
print(f"Años con recobro: {con_recobro / ANOS:.1%}")
print(f"Pérdida de 1 en 200: bruta {brutas[i]:.0f} M, neta {netas[i]:.0f} M")
```

```
# Windows
python capas.py

# macOS y Linux
python3 capas.py
```

1. Anota el recobro medio y la pérdida neta de 1 en 200.
2. Cambia `RETENCION` a 30 y vuelve a ejecutar.

**Qué observar:** con retención de 15, el recobro medio ronda 1,9 millones al año y la pérdida de 1 en 200 baja de unos 110 a 15. Con 30, se recobra menos (cerca de 1,0) y la neta sube a 30. El precio de las capas (en el laboratorio, unos 10 millones) es varias veces el recobro medio: se paga por la protección de la cola, no por la ganancia esperada.

Un ejemplo hipotético: en el cierre de un año se descubre que un edificio grande se renovó con una suma mayor, pero el sistema de reaseguro sigue con la anterior: la cesión está por debajo de lo que correspondía y el facultativo del exceso nunca se colocó. Por eso conviene cuadrar cada mes las sumas del *core* contra las cesiones.

> **En la práctica.** Antes de ofrecer una suma grande o una actividad poco común, pregunta si cabe en el contrato automático y cuánto tarda un facultativo. Prometer cobertura antes de tener el respaldo es quedarse con todo el riesgo sin saberlo.

**Lo que te llevas:** el reaseguro recorta los peores años a cambio de parte de la ganancia: la aseguradora se queda con el riesgo que puede aguantar.

La matemática a fondo está en Teoría del riesgo: [El reaseguro: formas y primas](https://aaramirez.github.io/mate-teoria-del-riesgo/11-reaseguro.html), donde verás cómo se calcula la prima de cada forma, y [Modelos de catástrofes](https://aaramirez.github.io/mate-teoria-del-riesgo/17-modelos-de-catastrofes.html), con las curvas de excedencia, el PML y los bonos catastróficos. La práctica con datos está en [Ciencia de datos actuariales](https://aaramirez.github.io/actuaria/temario.html).

### Pruébate

- **¿Quién le paga a Laboratorios Ejemplo si su planta se quema?**
  Respuesta: Seguros Ejemplo, con quien tiene la póliza; ella recobra después a sus reaseguradores.
- **¿Qué diferencia hay entre cuota parte y excedente?**
  Respuesta: En la cuota parte se cede el mismo porcentaje de todo; en el excedente la cedente retiene una línea en dinero y el porcentaje cedido depende del tamaño del riesgo.
- **¿Qué significa «35 millones xs 15 millones»?**
  Respuesta: Que la capa paga lo que pase de 15 millones de un evento, hasta 35 millones (de 15 a 50).
- **¿Cuándo se usa un facultativo?**
  Respuesta: Cuando el riesgo no cabe en el contrato automático: suma mayor que la capacidad, actividad excluida o riesgo inusual.
- **¿Por qué a la compañía un terremoto le puede costar más que la retención?**
  Respuesta: Porque además suele pagar la prima de reposición de las capas usadas y, si la pérdida pasa de 120 millones, el exceso sobre la torre vuelve a ella.
- **¿Qué es un bordereau?**
  Respuesta: La lista periódica de pólizas y siniestros cedidos que se envía al reasegurador o al corredor.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un bono catastrófico y quién lo compra?
   Pista: busca «catastrophe bond» y «transferencia alternativa de riesgos».
2. ¿Cómo puede una misma pérdida volver a un reasegurador por la cadena de retrocesiones (la espiral)?
   Pista: busca «reinsurance spiral retrocession».
3. ¿Qué significa la cláusula de «horas» en un contrato de catástrofe?
   Pista: busca «hours clause catastrophe reinsurance».
4. ¿Qué es un fondo de depósitos retenidos (*funds withheld*)?
   Pista: busca cómo se protege la cedente del riesgo de crédito del reasegurador.
5. ¿Cómo se calcula el «rate on line» de una capa?
   Pista: busca «rate on line reinsurance».

### Para saber más

- [Principios básicos de seguros de la IAIS, ICP 13 reaseguro (inglés)](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma de referencia
- [Estándares ACORD de reaseguro y grandes riesgos (inglés)](https://www.acord.org/standards-architecture/acord-data-standards/global-reinsurance-and-large-commercial-data-standards) · estándar
- [Catástrofes y seguros, Insurance Information Institute (inglés)](https://www.iii.org/article/spotlight-on-catastrophes-insurance-issues) · lectura
- [Sigma, estudios de Swiss Re Institute (inglés)](https://www.swissre.com/institute/research/sigma-research.html) · lectura
