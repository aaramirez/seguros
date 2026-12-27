---
titulo: "Insurtech: qué cambió y qué no"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 16 de 16"
url: https://aaramirez.github.io/seguros/16-insurtech.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Insurtech: qué cambió y qué no

*Cotizar en segundos, comprar un seguro dentro de la compra de un pasaje, pagar según cómo manejas o cobrar porque llovió demasiado. Este capítulo separa lo que la tecnología cambió de lo que sigue igual, con resultados públicos, y cierra el curso siguiendo el año de Florencia por toda la aseguradora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/16-insurtech.html.

Lunes 15 de enero de 2029. Empieza a regir la renovación del seguro de auto de Florencia: 889,38 de prima neta, que le avisaron un mes antes. Sube 6 % por el costo de los repuestos y baja 8 % porque activó la app de manejo. Lo que la hizo posible es tecnología de la que se presume en el mundo **insurtech** (de *insurance*, seguro, y *technology*): un teléfono que mide, un motor que recalcula y una app que avisa. Lo que la hizo necesaria es más antiguo: la prima tiene que alcanzar para los siniestros.

> **Imagínalo así.** Cambiar la cocina de un restaurante no cambia que el plato tenga que costar más de lo que cuestan los ingredientes. La cocina nueva sirve más rápido y gasta menos gas; la cuenta sigue siendo la cuenta.

## Qué es una insurtech: la aseguradora nueva, el proveedor de tecnología y el canal digital

La palabra cubre tres negocios que no se parecen:

- La **aseguradora digital** (*digital insurer*): toma el riesgo, tiene licencia y capital, y trabaja sobre todo por app y web.
- El **proveedor de tecnología** (*insurance technology vendor*): vende software o datos a las aseguradoras (un sistema central, un motor de tarifas, un lector de documentos).
- El **canal digital** (*digital channel*): vende pólizas de otros, como un comparador o una tienda en línea, y cobra comisión.

*Diagrama: **Tres cosas distintas con un mismo nombre.** Las tres preguntas de la izquierda las separan: quién carga con el riesgo, quién necesita licencia y de qué vive cada una.* ([ver el diagrama](https://aaramirez.github.io/seguros/16-insurtech.html#16-diagrama-1))

Para saber qué es una insurtech concreta, pregunta quién paga si mañana hay un terremoto.

## Aseguradoras digitales: ejemplos del mercado como Lemonade y Root, y lo que enseñan sus resultados

Dos empresas de Estados Unidos que cotizan en bolsa publican sus cuentas, así que se pueden mirar sin adivinar. **Lemonade** (fundada en 2015) empezó con seguros de vivienda por app y hoy vende varios ramos; **Root** (también 2015) se dedica a autos y tarifica sobre todo por cómo maneja cada persona, medido con el teléfono.

Las cifras salen de sus informes anuales de 2025, el formulario **10-K** que cada una presenta a la **SEC** (*Securities and Exchange Commission*, la comisión de valores de Estados Unidos):

| Dato (2025) | Lemonade | Root |
|---|---|---|
| Clientes o pólizas al cierre | 2 984 513 clientes | 481 869 pólizas |
| Primas ganadas brutas (M USD) | 1 050,8 | 1 466,0 |
| Siniestralidad bruta | 64 % (73 % en 2024) | 58,0 % sin gastos de ajuste (7,1 % más) |
| Ventas y mercadeo (M USD) | 224,4 | 174,8 |
| Resultado neto (M USD) | −165,5 | +40,3 |
| Pérdidas acumuladas (M USD) | 1 464,3 | 1 641,6 |

Ojo con comparar: cada una define la siniestralidad a su manera. Root ganó dinero por segundo año seguido (30,9 millones en 2024), con un **índice combinado** (*combined ratio*, siniestros y gastos sobre primas) neto de 98,2 %; en 2023 había sido 133,2 %. Lemonade sigue en pérdidas, aunque menores que las de 2024 (202,2 millones).

*Diagrama: **Resultados publicados.** La siniestralidad de ambas bajó, que es lo que más importa. Debajo, el resultado neto. Las cifras son de sus informes a la autoridad bursátil de Estados Unidos.* ([ver el diagrama](https://aaramirez.github.io/seguros/16-insurtech.html#16-diagrama-2))

Tres lecciones. Vender rápido no es ganar: comprar clientes cuesta, y la pérdida llega antes que la ganancia. La siniestralidad manda: ambas tardaron años en bajarla. Y el cliente viejo sale mejor que el nuevo: Root informa que las primas de renovación suelen tener menor siniestralidad que las del primer periodo.

> **Laboratorio interactivo: Crecer o ganar: una insurtech multiplica sus ventas cada año**
>
> Parte con 5 millones de prima y una siniestralidad de clientes nuevos 10 puntos más alta que la de los que renuevan. Gasta 3 millones fijos y 10 % de la prima en administrar; retiene el 80 % de los clientes. Mueve el crecimiento, la siniestralidad, la adquisición y la **cuota parte** (*quota share*: el reasegurador se queda un porcentaje de cada prima y de cada siniestro, a cambio de una comisión), y mira cuánto capital hay que poner antes de ganar.
>
> Se usa en la página: https://aaramirez.github.io/seguros/16-insurtech.html#16-lab-2

Con los valores iniciales la empresa no gana en ninguno de los 8 años, y cuanto más crece, más capital pide: cada cliente nuevo trae un costo de adquisición y una siniestralidad peor. Con crecimiento de 1,3 por año, el capital cae a una fracción y las pérdidas se achican. Con siniestralidad de 55 % y adquisición de 25 %, el cuarto año ya gana. La cuota parte baja el capital necesario a costa de margen; Lemonade dice usar contratos proporcionales justamente para pedir menos capital. Sobre el reaseguro, mira el [capítulo de reaseguro](https://aaramirez.github.io/seguros/10-reaseguro.html).

## Seguro embebido: la cobertura dentro de la compra del pasaje, el teléfono o el auto

> **Imagínalo así.** Al comprar un electrodoméstico, el vendedor ofrece la garantía extendida en la misma caja. No saliste a buscarla: estaba ahí cuando la podías querer.

El **seguro embebido** (*embedded insurance*) se ofrece dentro de otra compra: el seguro de viaje al pagar el pasaje, el de pantalla al comprar el teléfono. La tienda no es la aseguradora: llama a la aseguradora por una **API** (*Application Programming Interface*, una puerta por donde un programa le pide algo a otro). El seguro de hogar que Florencia aceptó en la app de Banco Ejemplo, el 1 de marzo, es un caso cercano: **bancaseguros** (*bancassurance*).

*Diagrama: **El seguro dentro de la compra.** Siete pasos entre la clienta y el sistema de pólizas. La tienda solo muestra y cobra comisión; la promesa la hace la aseguradora.* ([ver el diagrama](https://aaramirez.github.io/seguros/16-insurtech.html#16-diagrama-3))

La facilidad tiene un riesgo: comprar sin entender qué cubre. Por eso la **conducta de mercado** (*market conduct*) exige casillas sin marcar, información clara y poder desistir.

## Pago por uso y telemática: el seguro que mide cómo manejas

La **telemática** (*telematics*) usa sensores del auto o del teléfono para medir el manejo. De ahí salen dos productos: **paga como manejas** (**PHYD**, *pay how you drive*) y **paga según cuánto usas** (**PAYD**, *pay as you drive*, o por kilómetro).

Seguros Ejemplo ofrece su app de manejo desde julio de 2025; empezó con 10 000 usuarios. Florencia la activó el 15 de agosto de 2028, al cambiar de auto, y en la renovación obtuvo el −8 %. El descuento llega al renovar y no cada día porque el puntaje necesita semanas de datos para ser estable. La cuenta completa del puntaje, con datos simulados, está en [Aprendizaje automático, cap. 15 «Series de tiempo y sensores: telemática»](https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html).

Quien se apunta suele ser quien cree manejar bien: que los usuarios de la app choquen menos no prueba que la app los haga manejar mejor. Y los datos de ubicación son delicados: hay que decir para qué se usan y cuánto se guardan.

## Seguros paramétricos: pagar cuando la lluvia o el sismo cruzan un umbral

> **Imagínalo así.** Una apuesta con el vecino: «si el río pasa de la marca roja, me das cien». Nadie mide lo que se mojó tu sótano: se mira la marca.

El **seguro paramétrico** (*parametric insurance*) paga un monto fijado de antemano cuando un **índice** (*index*, un dato oficial: lluvia, viento, magnitud de un sismo) cruza un umbral. No hay peritaje, así que el pago puede ser rápido y barato de administrar. Su costo es el **riesgo base** (*basis risk*): la diferencia entre lo que dice el índice y lo que perdiste.

*Diagrama: **Indemnizar o pagar por índice.** Arriba, el camino clásico. Abajo, el paramétrico. Las dos cajas de abajo son el riesgo base.* ([ver el diagrama](https://aaramirez.github.io/seguros/16-insurtech.html#16-diagrama-4))

Un ejemplo público es el **CCRIF** (*Caribbean Catastrophe Risk Insurance Facility*, mecanismo de seguro contra riesgos de catástrofe del Caribe), un fondo de riesgo compartido creado en 2007 para gobiernos del Caribe y Centroamérica: según su propio sitio, ha hecho 83 pagos por 500 millones de dólares, todos en menos de 14 días desde el evento.

> **Laboratorio interactivo: Seguro paramétrico: fija el umbral de lluvia y el pago, y lanza cien años**
>
> La finca pierde dinero si la lluvia máxima de 3 días pasa de 150 mm en ella (no en la estación). El seguro paga según la estación. Todo es simulado. Cambia el umbral, el pago y la distancia a la estación.
>
> Se usa en la página: https://aaramirez.github.io/seguros/16-insurtech.html#16-lab-1

Con el umbral en 150 mm y la estación a 15 km, hay pagos sin pérdida y pérdidas sin pago. Acercar la estación reduce ambos; bajar el umbral paga más a menudo, sube la prima y aumenta los pagos sin daño.

### Práctica (en la terminal): Mira cuántas veces habría pagado un umbral de lluvia en un lugar real

Con datos históricos públicos de Open-Meteo, sin registro, y solo la biblioteca estándar de Python.

1. Guarda esto como `lluvia.py`; el comando para ejecutarlo está debajo del programa.

```
import json
import urllib.request

LAT, LON = 10.5, -66.9      # cambia por el lugar que quieras
url = ("https://archive-api.open-meteo.com/v1/archive"
       f"?latitude={LAT}&longitude={LON}&start_date=1995-01-01&end_date=2024-12-31"
       "&daily=precipitation_sum&timezone=auto")
datos = json.load(urllib.request.urlopen(url))["daily"]

por_ano = {}
dias = datos["precipitation_sum"]
for i in range(2, len(dias)):
    tres = sum(x or 0 for x in dias[i-2:i+1])
    ano = datos["time"][i][:4]
    por_ano[ano] = max(por_ano.get(ano, 0), tres)

valores = sorted(por_ano.values())
print(f"{len(valores)} años, mediana {valores[len(valores)//2]:.0f} mm, máximo {valores[-1]:.0f} mm")
for umbral in (60, 90, 120, 150):
    n = sum(v >= umbral for v in valores)
    print(f"umbral {umbral:3} mm: habría pagado en {n} de {len(valores)} años")
```

```
# Windows
python lluvia.py

# macOS y Linux
python3 lluvia.py
```

2. Cambia las coordenadas por un lugar muy lluvioso y otro seco.

**Qué observar:** para las coordenadas del ejemplo, la mediana del máximo de 3 días ronda los 75 mm; 60 mm habría pagado en 22 de 30 años y 120 mm en 1. Un umbral que sirve en un sitio no sirve en otro. Estos datos vienen de un modelo de reconstrucción del clima, no de tu pluviómetro: la diferencia es otro riesgo base.

## Plataformas en la nube, APIs y ecosistemas de socios

La mayor parte del cambio no se ve: la **nube** (*cloud*, servidores de otro que se alquilan según el uso), las API, y los **ecosistemas** (*ecosystems*, redes de socios que venden o prestan servicios juntos). Una aseguradora puede cotizar para un banco, un comercio y un concesionario con el mismo motor.

*Diagrama: **Una puerta y muchos socios.** Cada socio entra por la misma puerta, que controla quién es y cuánto puede pedir, y reparte hacia los sistemas de siempre.* ([ver el diagrama](https://aaramirez.github.io/seguros/16-insurtech.html#16-diagrama-5))

La **inteligencia artificial generativa** (*generative AI*) se suma a esta capa: lee documentos, resume siniestros, redacta respuestas. Se equivoca con seguridad, así que un humano revisa lo que decide dinero o cobertura. El estándar de datos de **ACORD** (*Association for Cooperative Operations Research and Development*, la organización que define formatos comunes para los datos de seguros) ayuda a que socios y aseguradoras hablen el mismo idioma, y los sistemas centrales o **core** (*core systems*, donde se emiten y guardan las pólizas) del mercado (Guidewire, Duck Creek, Sapiens) publican API para ello. El *core* a fondo está en [Core de seguros](https://aaramirez.github.io/core-de-seguros/temario.html), y los canales, en [Canales y distribución de seguros](https://aaramirez.github.io/distribucion-de-seguros/temario.html).

## Lo que no cambia: la siniestralidad, el capital y el supervisor

> **Imagínalo así.** Puedes pedir el taxi por app y pagarlo con el teléfono, pero el auto necesita gasolina, frenos y licencia igual que antes.

- **La siniestralidad**: si los siniestros más los gastos pasan de la prima, el negocio técnico pierde dinero, se cotice en 300 milisegundos o en tres días.
- **El capital**: la promesa de pagar mañana exige un colchón hoy. Crecer consume capital. El detalle está en [Solvencia e IFRS 17](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html).
- **El supervisor**: la licencia, las reservas, el trato justo y los datos personales valen igual para una app. La Superintendencia de Seguros no mira si la interfaz es bonita.
- **La confianza**: se juega en el siniestro. Una app que cobra rápido y paga lento pierde clientes.

## La aseguradora del curso de punta a punta: el año de la clienta por todos los sistemas

En un año, Florencia no vio «sistemas»: vio una app, un taller y un correo. Por detrás pasó por casi toda la aseguradora.

*Diagrama: **El año de Florencia.** Nueve momentos, del colectivo de salud a la renovación.* ([ver el diagrama](https://aaramirez.github.io/seguros/16-insurtech.html#16-diagrama-6))

> **Laboratorio interactivo: El año de la clienta: recorre cada momento y mira qué área, sistema y regla actuaron**
>
> Toca un momento o pulsa «Siguiente momento». Las etiquetas de abajo se encienden con los sistemas que ya trabajaron en su año.
>
> Sistemas que ya han actuado (resaltado: los de este momento):
>
> Se usa en la página: https://aaramirez.github.io/seguros/16-insurtech.html#16-lab-3

Los sistemas que más se repiten son el **core de pólizas** (*policy administration system*, el que guarda cada póliza y sus versiones) y **facturación**: la póliza es el hilo que une todo. Los capítulos [La aseguradora por dentro](https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html), [El core de seguros](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html) y [Datos y analítica](https://aaramirez.github.io/seguros/14-datos-y-analitica.html) muestran el resto del mapa.

> **En la práctica.** Antes de comprar tecnología, una aseguradora escribe qué número quiere mover (días de pago, costo por cotización, siniestralidad) y cómo lo medirá. Si no puede decirlo, el proyecto es un adorno.

> **Un caso real.** Una empresa de telecomunicaciones de la región quiso vender seguro de equipos en la factura mensual. El proyecto técnico fue corto. Lo largo fue decidir quién atendía el reclamo, cómo se explicaba lo que no cubría y cómo se devolvía el dinero al dar de baja el servicio. El canal digital no resuelve eso solo.

**Lo que te llevas:** la tecnología cambia cómo se vende, se cotiza y se paga un seguro; no cambia que la prima tiene que alcanzar para los siniestros.

### Pruébate

- **¿Cuál de las tres insurtech carga con el riesgo?**
  Respuesta: La aseguradora digital, que necesita licencia y capital.
- **¿Por qué no se comparan sin más las siniestralidades de Lemonade y Root?**
  Respuesta: Porque cada una la define distinto: la de Root que se cita aquí no incluye los gastos de ajuste.
- **¿Por qué crecer muy rápido puede empeorar los números?**
  Respuesta: Los clientes nuevos cuestan adquirirlos y suelen tener más siniestros, y el capital hay que ponerlo antes de ganar.
- **¿Qué es el riesgo base?**
  Respuesta: La diferencia entre lo que dice el índice y lo que perdiste: pagos sin daño o daños sin pago.
- **¿Por qué el descuento telemático se aplica al renovar?**
  Respuesta: Porque el puntaje necesita semanas de datos para ser estable.
- **¿Qué reglas siguen intactas?**
  Respuesta: Que la prima alcance para siniestros y gastos, el capital y la supervisión.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un bono catastrófico y en qué se parece a un paramétrico?
   Pista: busca «catastrophe bond parametric trigger».
2. ¿Qué licencia pide tu país para vender seguros desde una tienda en línea?
3. ¿Qué es un «sandbox» regulatorio?
   Pista: busca «regulatory sandbox insurance supervisor».
4. ¿Qué datos del teléfono usa una app de manejo y cuáles podrías negarle?

### Para saber más

- [Lemonade: relaciones con inversionistas, con su informe 10-K de 2025 (inglés)](https://investor.lemonade.com/financials/sec-filings/default.aspx) · informes oficiales
- [Root: sitio corporativo, con acceso a relaciones con inversionistas y su informe 10-K de 2025 (inglés)](https://inc.joinroot.com/) · sitio oficial
- [CCRIF SPC, fondo paramétrico del Caribe y Centroamérica (inglés)](https://www.ccrif.org) · organismo
- [Open-Meteo: datos históricos del clima (inglés)](https://open-meteo.com/en/docs/historical-weather-api) · herramienta
- [Ciencia de datos actuariales: telemática y seguros paramétricos](https://aaramirez.github.io/actuaria/temario.html) · curso
