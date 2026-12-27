---
titulo: "Datos y analítica en una aseguradora"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 14 de 16"
url: https://aaramirez.github.io/seguros/14-datos-y-analitica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Datos y analítica en una aseguradora

*Tobías Olivares, científico de datos del área actuarial, tiene un año de Seguros Ejemplo en tablas: 520 mil pólizas, sus siniestros y una renovación que vence el lunes, la de Florencia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/14-datos-y-analitica.html.

Jueves 11 de enero de 2029. **Tobías Olivares**, científico de datos del área actuarial, cierra las cifras de 2028 y prepara la lista de pólizas que vencen en las próximas semanas. Entre ellas está la de auto de **Florencia Achával**, que se renueva el lunes 15. Su ficha cuenta un año: el choque del 9 de mayo, el cambio de auto del 15 de agosto y una app de manejo activada ese mismo día.

Tobías tiene dos preguntas, una sobre el pasado y otra sobre el futuro: ¿cómo le fue a la compañía? y ¿quién está por irse? Para las dos necesita datos que salen de sistemas distintos y que tienen que coincidir.

> **Imagínalo así.** Una aseguradora es como un médico que atiende a miles de pacientes a la vez y no puede recordar a ninguno. La historia clínica es su base de datos: si le falta una visita o se mezclan dos personas, el diagnóstico sale mal. Y para comparar pacientes hay que saber cuánto tiempo estuvo cada uno en observación.

## Los datos del seguro: pólizas, exposición, primas, siniestros y clientes

Casi todo sale de cinco familias de tablas:

*Diagrama: **Las tablas básicas.** Un cliente tiene pólizas; cada póliza cambia en el tiempo, con una versión por cada **endoso** (*endorsement*, un cambio al contrato ya vigente) y sus coberturas; los siniestros cuelgan de la versión vigente el día del hecho, con su reserva y sus pagos. Las flechas indican «uno tiene muchos».* ([ver el diagrama](https://aaramirez.github.io/seguros/14-datos-y-analitica.html#14-diagrama-1))

- **Clientes:** quién es el tomador, el asegurado y el beneficiario.
- **Pólizas y versiones:** el contrato y cada cambio, con fecha de inicio y fin. El **core** (*core system*, el sistema central de pólizas) guarda lo que decía la póliza cualquier día, algo que se vio en [El ciclo de la póliza](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html).
- **Primas:** lo que se emitió y lo que se cobró.
- **Siniestros:** fecha del hecho, fecha de aviso, reserva, pagos y **recobros** (*recoveries*, lo que la aseguradora recupera de un tercero) ([Siniestros](https://aaramirez.github.io/seguros/07-siniestros.html)).
- **Catálogos:** ramos, canales, regiones y productos.

La pieza que distingue al seguro es la **exposición** (*exposure*): cuánto riesgo estuvo cubierto y cuánto tiempo. Se mide en **pólizas-año** (*policy-years*): una póliza que estuvo medio año cuenta 0,5. Para comparar siniestros entre carteras hay que dividir entre la exposición; si no, una cartera nueva parece muy buena solo porque lleva tres meses.

Mira el caso de Florencia. Su póliza va del 15 de enero de 2028 al 15 de enero de 2029 (366 días, porque 2028 es bisiesto) y en agosto cambió de auto. En 2028 estuvo cubierta 352 días: 213 con el sedán (prima de 684) y 139 con el SUV (912). Exposición: 352 ÷ 366 = **0,96 pólizas-año**.

## Indicadores del negocio: primas emitidas y devengadas, siniestralidad, frecuencia, severidad, retención y persistencia

Las **primas emitidas** (*written premiums*) son lo que se vendió en el período. Las **primas devengadas** (*earned premiums*) son la parte que ya se ganó porque el tiempo de cobertura pasó. De los 912 del auto nuevo de Florencia, lo que corresponde a enero de 2029 todavía no está ganado: es prima no devengada, una reserva (se ve en [Reservas e inversiones](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html)).

*Diagrama: **Prima devengada de una póliza con cambio a mitad de año.** La barra roja es el sedán y la verde el SUV. En 2028 se devengan 398,07 + 346,36 = **744,43** dólares, no los 912 de la prima nueva ni los 684 de la original.* ([ver el diagrama](https://aaramirez.github.io/seguros/14-datos-y-analitica.html#14-diagrama-2))

En Seguros Ejemplo, 2028 fue así (cifras simuladas, millones de dólares):

| Indicador | Cómo se calcula | 2028 |
|---|---|---|
| Primas emitidas brutas | Todo lo vendido | 300 |
| Primas retenidas | Emitidas − cedidas al reaseguro (50) | 250 |
| Prima devengada retenida | La parte ganada de las retenidas | **240** |
| **Siniestralidad** (*loss ratio*) | Siniestros incurridos 150 ÷ 240 | **62,5 %** |
| Gastos de adquisición | 52,8 ÷ 240 | 22 % |
| Gastos de administración | 33,6 ÷ 240 | 14 % |
| **Índice combinado** (*combined ratio*) | La suma de las tres | **98,5 %** |

Bajo el 100 %, el negocio técnico gana: aquí 3,6 millones antes de sumar las inversiones.

Dos indicadores explican de dónde viene la siniestralidad:

- **Frecuencia** (*frequency*): siniestros ÷ pólizas-año.
- **Severidad** (*severity*): costo total ÷ número de siniestros.

Multiplicadas dan el costo esperado por póliza-año, o **prima pura** (*pure premium*). Un segmento de ejemplo con 1 000 pólizas-año, 120 siniestros y costo medio de 1 500 tiene frecuencia del 12 %, severidad de 1 500 y prima pura de 180. Si la frecuencia sube, hay más choques; si sube la severidad, cada uno cuesta más (repuestos, por ejemplo): la causa del 6 % de aumento que verá Florencia en su renovación.

La **retención** (*retention*) es la parte de las pólizas que vencen y se renuevan. La **persistencia** (*persistency*), más usada en vida, es la parte de las pólizas que siguen vigentes después de un tiempo (un año, cinco años).

## El almacén de datos y el lago: fotografías de la cartera y la historia de cada póliza

El *core* está hecho para atender una póliza a la vez, no para recorrer medio millón. Por eso los datos se copian a otro lugar:

- El **lago de datos** (*data lake*) guarda lo que llega tal como llega, incluidos documentos, fotos y señales de la app.
- El **almacén de datos** (*data warehouse*) guarda datos limpios, con definiciones acordadas y tablas preparadas para consultar.

*Diagrama: **De los sistemas a los tableros.** La copia se hace después del cierre nocturno del *core*. Si se hace antes, faltan las pólizas del día y el total no cuadra: el mismo error del [laboratorio del reporte regulatorio](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html).* ([ver el diagrama](https://aaramirez.github.io/seguros/14-datos-y-analitica.html#14-diagrama-3))

Dos costumbres que el seguro necesita:

- **Fotografías** (*snapshots*): cada fin de mes se guarda cómo estaba la cartera. Así puedes decir cuántas pólizas había el 30 de junio aunque después se hayan cambiado.
- **Historia**: en lugar de sobrescribir, cada cambio agrega una fila con fecha de inicio y de fin, como las versiones de la póliza. Sin ella, el siniestro de mayo se asociaría al SUV que Florencia compró en agosto.

Las reglas de integración y las herramientas generales están en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html). Para intercambiar datos entre empresas del sector existe **ACORD** (*Association for Cooperative Operations Research and Development*, asociación para la investigación y el desarrollo de operaciones cooperativas), una organización que define estándares de datos y formularios de seguros.

## Analítica por área: comercial, suscripción, siniestros, finanzas y servicio

El mismo dato se mira distinto según la pregunta:

| Área | Preguntas | Indicadores |
|---|---|---|
| **Comercial** | ¿Qué canal trae buen negocio? | Primas, costo de adquisición, siniestralidad por canal |
| **Suscripción** | ¿Qué riesgos estamos aceptando? | Mezcla de la cartera, frecuencia por segmento |
| **Siniestros** | ¿Cuánto tardamos y cuánto cuesta? | Tiempo de ciclo, costo medio, reapertura, recobros |
| **Finanzas** | ¿Cuánto ganamos y cuánto reservamos? | Devengado, combinado, cuadre con contabilidad |
| **Servicio** | ¿Quién está insatisfecho? | Contactos repetidos, reclamos, retención |

La analítica tiene niveles: **descriptiva** (qué pasó), **diagnóstica** (por qué), **predictiva** (qué pasará) y **prescriptiva** (qué hacer). Un tablero suele ser lo primero; los modelos de la sección siguiente, lo tercero.

> **Laboratorio interactivo: Tablero de la cartera**
>
> Filtra la cartera por ramo, canal y región, y mira primas, siniestralidad y renovación. Después siembra errores de datos, de uno en uno, y observa cuánto se desvían las cifras y si el total lo delata.
>
> Siembra errores de datos y compara con el tablero limpio:
>
> Se usa en la página: https://aaramirez.github.io/seguros/14-datos-y-analitica.html#14-lab-1

### Práctica (en la terminal): Calcula exposición y siniestralidad en una cartera sintética

Vas a generar 5 000 pólizas y sus siniestros, calcular frecuencia y severidad por canal, y ensuciar los datos. Necesitas Python 3 y la biblioteca pandas.

```
# Windows (PowerShell)
python -m venv cartera
cartera\Scripts\Activate.ps1
python -m pip install pandas numpy

# macOS y Linux
python3 -m venv cartera
source cartera/bin/activate
python -m pip install pandas numpy
```

Guarda este programa como `cartera.py`:

```
import numpy as np
import pandas as pd

rng = np.random.default_rng(2028)
INICIO, FIN = pd.Timestamp("2028-01-01"), pd.Timestamp("2028-12-31")

# 1. Pólizas sintéticas de auto, cada una de un año
n = 5000
polizas = pd.DataFrame({
    "poliza": range(1, n + 1),
    "canal": rng.choice(["corredores", "banco", "agentes", "digital"], n, p=[.45, .25, .2, .1]),
    "desde": INICIO + pd.to_timedelta(rng.integers(-365, 366, n), unit="D"),
    "prima": rng.normal(750, 90, n).round(2),
})
polizas["hasta"] = polizas["desde"] + pd.DateOffset(years=1)

# 2. Exposición en 2028: la parte del año de cada póliza que cae dentro
dias = (polizas["hasta"].clip(upper=FIN + pd.Timedelta(days=1))
        - polizas["desde"].clip(lower=INICIO)).dt.days.clip(lower=0)
dur = (polizas["hasta"] - polizas["desde"]).dt.days
polizas["exposicion"] = dias / dur
polizas["devengada"] = polizas["prima"] * polizas["exposicion"]

# 3. Siniestros: en promedio 30 por cada 100 pólizas-año, costo medio 1 500
cuantos = rng.poisson(0.30 * polizas["exposicion"])
siniestros = pd.DataFrame({"poliza": np.repeat(polizas["poliza"].to_numpy(), cuantos)})
siniestros["monto"] = rng.gamma(2, 750, len(siniestros)).round(2)

def indicadores(pol, sin):
    cruce = sin.merge(pol[["poliza", "canal"]], on="poliza", how="left", indicator=True)
    s = cruce[cruce["_merge"] == "both"].groupby("canal")["monto"].agg(["count", "sum"])
    t = pol.groupby("canal")[["exposicion", "devengada"]].sum().join(s)
    t["frecuencia_%"] = 100 * t["count"] / t["exposicion"]
    t["severidad"] = t["sum"] / t["count"]
    t["siniestralidad_%"] = 100 * t["sum"] / t["devengada"]
    huerfanos = (cruce["_merge"] == "left_only").sum()
    total = 100 * sin["monto"].sum() / pol["devengada"].sum()
    return t[["exposicion", "devengada", "frecuencia_%", "severidad", "siniestralidad_%"]], huerfanos, total

tabla, huerfanos, total = indicadores(polizas, siniestros)
print(tabla.round(1).to_string())
print("siniestros sin póliza:", huerfanos, "| siniestralidad total:", round(total, 1), "%")

# 4. Ahora ensucia los datos
sucios = siniestros.copy()
sucios.loc[sucios.sample(frac=0.05, random_state=1).index, "poliza"] += 100000
sucios = pd.concat([sucios, sucios.sample(frac=0.02, random_state=2)])
tabla2, huerfanos2, total2 = indicadores(polizas, sucios)
print("\ncon errores")
print(tabla2.round(1).to_string())
print("siniestros sin póliza:", huerfanos2, "| repetidos:", sucios.duplicated().sum(),
      "| siniestralidad total:", round(total2, 1), "%")
```

Ejecútalo:

```
python cartera.py
```

1. Anota la siniestralidad total con datos limpios y con errores.
2. Cambia `frac=0.05` por `frac=0.20` y vuelve a correrlo.

**Qué observar:** los siniestros sin póliza desaparecen del cruce por canal, así que casi todos los canales parecen mejores de lo que son (alguno puede subir porque los repetidos lo compensan), mientras el total, que suma todos los montos, sube. Con `frac=0.20` las dos vistas se separan mucho más. Contar huérfanos y repetidos en cada carga es un control barato.

## Modelos que predicen: siniestro, abandono, venta cruzada y valor del cliente

Un **modelo** (*model*) es una fórmula aprendida de casos pasados que estima algo de un caso nuevo. En una aseguradora hay cuatro muy comunes:

| Modelo | Pregunta | Para qué sirve |
|---|---|---|
| Probabilidad de siniestro | ¿Cuánto costará este riesgo? | Tarifa y suscripción |
| **Abandono** (*churn*) | ¿Se irá al renovar? | A quién contactar |
| **Venta cruzada** (*cross-sell*) | ¿Qué otro seguro le sirve? | Ofrecer hogar a quien tiene auto |
| **Valor del cliente** (*customer lifetime value*) | ¿Cuánto aportará en años? | Priorizar retención |

El abandono es un buen ejemplo de que el modelo no basta. Puntúa la renovación de Florencia, pero alguien decide qué hacer con el puntaje, y la compañía tiene que medir si el contacto sirvió.

*Diagrama: **Del puntaje a la acción.** El modelo puntúa, una regla decide, se actúa, se anota el resultado y se aprende. El grupo al que no se contacta es el que dice cuánto habría pasado sin hacer nada.* ([ver el diagrama](https://aaramirez.github.io/seguros/14-datos-y-analitica.html#14-diagrama-4))

> **Laboratorio interactivo: ¿Quién se va?**
>
> Mueve el umbral de un modelo de abandono y los supuestos de la campaña. Mira a cuántos llamarías, cuántos se habrían quedado igual, cuántos retienes y si el dinero alcanza.
>
> Se usa en la página: https://aaramirez.github.io/seguros/14-datos-y-analitica.html#14-lab-2

Cuidado con lo que el modelo puede usar. Un precio o una oferta que perjudica a un grupo protegido es ilegal aunque el dato ayude a predecir, y las reglas se vieron en [Tarificación y suscripción](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html). Cómo se construyen y evalúan estos modelos está en Datos e IA: por ejemplo, en [Aprendizaje automático](https://aaramirez.github.io/aprendizaje-estadistico/temario.html), con [clasificación](https://aaramirez.github.io/aprendizaje-estadistico/03-clasificacion.html) y [métricas](https://aaramirez.github.io/aprendizaje-estadistico/05-metricas.html).

## Calidad de datos: la póliza sin cliente, el siniestro sin póliza y el número que no cuadra con contabilidad

La **calidad de datos** (*data quality*) se revisa en varias dimensiones: que no falte nada (completitud), que no esté dos veces (unicidad), que respete el formato y las reglas (validez) y que sea consistente entre sistemas. Tres problemas clásicos:

- **La póliza sin cliente:** una migración dejó pólizas apuntando a un cliente que no existe. La app no puede mostrarlas y la renovación falla.
- **El siniestro sin póliza:** se abre el caso con un número mal escrito. El costo no se asigna a ningún ramo y la siniestralidad del canal parece mejor.
- **El número que no cuadra con contabilidad:** el tablero dice 242 de prima devengada y contabilidad 240. Alguien tiene que explicar los 2.

El siniestro de Florencia enseña un caso más fino. Seguros Ejemplo pagó 2 570 al taller, cobró 2 870 a Seguros del Valle y le devolvió los 300 del deducible: el costo neto es cero. Si el recobro no está enlazado con el número de siniestro `SIN-2028-031542`, el tablero muestra 2 570 de costo donde no lo hay.

La defensa son reglas automáticas en cada carga (llaves, rangos, fechas en orden), un responsable por dato y la **conciliación** (*reconciliation*) diaria contra el libro mayor (*General Ledger*, GL). Contar registros en cada etapa detecta pérdidas y duplicados antes de que lleguen a una decisión.

## IA generativa en seguros: leer documentos, resumir siniestros y asistir al suscriptor, con sus límites

La **IA generativa** (*generative AI*) produce texto a partir de instrucciones y documentos; los modelos que la mueven se llaman **modelos de lenguaje grandes** (*large language models*, **LLM**). En una aseguradora ayuda con trabajo de leer y escribir:

- Leer un parte, un presupuesto de taller o un informe médico y extraer campos.
- Resumir un expediente de siniestro antes de que lo tome un ajustador.
- Sugerir a un suscriptor qué pregunta falta en una solicitud de empresa.
- Responder dudas del personal con el manual de coberturas como fuente.

*Diagrama: **El asistente propone, la persona decide.** El asistente extrae y resume citando de qué documento sale cada dato; el ajustador verifica antes de que entre al sistema, y queda registrado qué propuso y qué cambió.* ([ver el diagrama](https://aaramirez.github.io/seguros/14-datos-y-analitica.html#14-diagrama-5))

Los límites son concretos. Un LLM puede **inventar** (*hallucination*) un dato con tono seguro, leer mal una cifra en una foto o seguir una instrucción escondida en un documento ajeno. Los datos de salud exigen controlar dónde se procesan. Y la ley empieza a mirar: el reglamento europeo de IA clasifica como de **alto riesgo** los sistemas para evaluar riesgo y fijar precios de personas en seguros de vida y salud. Las reglas de uso responsable están en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html), y el funcionamiento de estos modelos en [IA generativa](https://aaramirez.github.io/ia-generativa/temario.html).

> **Un caso real.** En una aseguradora mediana de la región, el modelo de abandono parecía un éxito: casi todos los contactados renovaban. Luego compararon con clientes parecidos a los que nadie llamó y la diferencia era pequeña: el equipo había llamado sobre todo a gente que se iba a quedar. Desde entonces reservan un grupo sin contacto en cada campaña.

> **En la práctica.** Antes de creer un indicador, pregunta: ¿cuál es el numerador, el denominador y la fecha de corte?, ¿es bruto o neto de reaseguro?, ¿cuadra con contabilidad? Si trabajas en una oficina o en atención, cada campo que llenas (canal, placa, número de siniestro) termina en un tablero.

**Lo que te llevas:** en seguros todo indicador se mide contra la exposición y solo vale si cuadra con contabilidad.

### Pruébate

- **¿Cuántas pólizas-año aporta en 2028 la póliza de Florencia?**
  Respuesta: 352 ÷ 366 = 0,96.
- **¿Cuál es la diferencia entre prima emitida y devengada?**
  Respuesta: La emitida es lo vendido; la devengada es la parte del tiempo de cobertura que ya pasó.
- **Con 150 de siniestros, 240 de prima devengada retenida y 36 % de gastos, ¿cuál es el índice combinado?**
  Respuesta: 62,5 % + 36 % = 98,5 %.
- **¿Por qué una foto de fin de mes es útil si el *core* ya tiene los datos?**
  Respuesta: Porque el *core* muestra el presente; la foto conserva cómo estaba la cartera ese día.
- **Un modelo de abandono acierta mucho. ¿Basta para saber que la campaña sirve?**
  Respuesta: No: hay que comparar con un grupo sin contacto.
- **¿Qué tiene que hacer una persona antes de que un dato extraído por IA entre al sistema?**
  Respuesta: Comprobarlo contra el documento de origen.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un modelo lineal generalizado (GLM) y por qué se usa tanto para frecuencia y severidad?
   Pista: busca «GLM frecuencia severidad seguros».
2. ¿Qué significa la forma «triángulo de siniestros» y qué fechas usa?
   Pista: busca «loss development triangle».
3. ¿Qué es un catálogo de datos y quién lo mantiene?
   Pista: busca «data catalog data governance insurance».
4. ¿Cómo se estima, cliente por cliente, el efecto incremental (*uplift*) de una llamada, y no solo la probabilidad de que se vaya?
   Pista: busca «uplift modeling».
5. ¿Qué es la inyección de instrucciones (*prompt injection*) en un asistente que lee documentos?
   Pista: busca «OWASP prompt injection».

### Para saber más

- [pandas: cómo empezar (inglés)](https://pandas.pydata.org/docs/getting_started/index.html) · referencia
- [ACORD: estándares de datos para seguros (inglés)](https://www.acord.org/standards-architecture/acord-data-standards) · norma
- [EIOPA: opinión sobre gobierno y gestión de riesgos de la IA (inglés)](https://www.eiopa.europa.eu/publications/opinion-artificial-intelligence-governance-and-risk-management_en) · norma
- [Reglamento europeo de IA, anexo III: usos de alto riesgo (inglés)](https://artificialintelligenceact.eu/annex/3/) · norma
