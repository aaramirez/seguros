---
titulo: "Tarificación y suscripción: ponerle precio al riesgo y decidir si se acepta"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 06 de 16"
url: https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tarificación y suscripción: ponerle precio al riesgo y decidir si se acepta

*Sábado por la noche. Florencia pide el precio de un seguro para su sedán en un comparador y en menos de un segundo aparecen tres ofertas. Este capítulo abre la de Seguros Ejemplo: de dónde sale el 684,00, quién decidió que se podía aceptar y qué límites tiene esa máquina.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html.

Sábado 8 de enero de 2028, de noche. Florencia Achával, jefa de logística de Farmacias Ejemplo, abre ComparaFácil, un comparador de seguros en línea, y escribe los datos de su sedán 2023, valorado en 16 000 dólares. Aparecen tres ofertas: 745, 712 y **684,00** de prima neta anual. La tercera es de Seguros Ejemplo. Ella la elige.

Detrás de ese número trabajó el **motor de tarifas**, que respondió en menos de 300 milisegundos, y una pregunta que nadie vio: ¿queremos asegurar a esta persona con este auto? Marisela Rengel, la actuaria jefa, lo resume así: «Primero decidimos si el riesgo entra, y después cuánto cuesta que entre. Y las dos cosas están escritas».

> **Imagínalo así.** Un prestamista del barrio no le presta igual a todos. Mira quién es, en qué trabaja, si devolvió la última vez y para qué quiere la plata, y según eso decide dos cosas: si presta y a qué interés. A quien ve más riesgo le cobra más o le pide garantía; a quien ve muy riesgoso le dice que no. La aseguradora hace lo mismo con el seguro: **suscribe** (decide si acepta) y **tarifica** (pone el precio).

## Factores de riesgo: edad, zona, uso del auto, construcción de la casa, salud y siniestros previos

Un **factor de riesgo** (*risk factor* o *rating factor*) es un dato que, visto en muchas pólizas, se asocia con tener más o menos siniestros, o con que cuesten más. No dice qué le pasará a una persona: dice cómo se comportan, en promedio, los que se parecen a ella.

| Ramo | Factores habituales |
|---|---|
| Autos | Edad del conductor, zona donde circula, uso (particular, trabajo, transporte por app), valor y modelo del auto, siniestros previos |
| Hogar | Valor de reconstrucción, año y tipo de construcción, zona sísmica o inundable, protecciones |
| Salud | Edad, enfermedades declaradas, plan y red elegidos |
| Vida | Edad, salud, hábitos como fumar, suma asegurada, ocupación |

Los factores se combinan con dos medidas: la **frecuencia** (*frequency*, cuántos siniestros por póliza al año) y la **severidad** (*severity*, cuánto cuesta en promedio cada uno). Su producto es lo que se espera pagar por póliza, la **prima pura** (*pure premium* o *risk premium*). En el caso de Florencia, de ejemplo, una frecuencia de 0,12 por una severidad de 3 420 dan 410,40.

## La tarifa: la prima base y los factores que la suben o la bajan

La **tarifa** (*rating plan* o *tariff*) es la receta que convierte los datos de una persona en un precio. La forma más común empieza en una **prima base** y la multiplica por un factor por cada característica:

prima neta = prima base × factor de edad × factor de zona × factor de uso × factor del auto × factor de siniestros previos

Un factor de 1,00 no cambia nada; 1,25 sube un 25 % y 0,85 baja un 15 %. Para Florencia, con 37 años, en una zona urbana corriente, uso particular y sin siniestros, todos los factores son 1,00 salvo el del auto: un sedán de 16 000 tiene 1,14. Con una base de 600, la cuenta da 600 × 1,14 = **684,00**. (Las bases y factores de este curso son ilustrativos.)

El precio no es solo lo que se espera pagar. La prima neta de Florencia se reparte así:

*Diagrama: **Lo que hay dentro de 684,00.** De los 684,00, 410,40 cubren los siniestros esperados, 95,76 los gastos, 102,60 la comisión de ComparaFácil y 75,24 quedan de margen. El impuesto se suma aparte y da el total de 752,40.* ([ver el diagrama](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html#06-diagrama-1))

Como gastos, comisión y margen se calculan sobre la prima final, se despeja: prima = prima pura ÷ (1 − 14 % − 15 % − 11 %) = 410,40 ÷ 0,60 = 684,00. A esto se le llama **cargar** la prima. La práctica actuarial (cómo se estiman las frecuencias y severidades con modelos) está en [Ciencia de datos actuariales](https://aaramirez.github.io/actuaria/temario.html).

### Práctica (en la terminal): Tu propio motor de tarifas en Python

Vas a escribir la tarifa del capítulo y una regla de aceptación, y a medir cuánto tarda. Necesitas Python 3. Guarda este programa como `tarifa.py`:

```
import time

BASE = 600
AUTO = lambda valor: 1.14 + (valor - 16000) / 8000 * 0.38
SINIESTROS = {0: 1.00, 1: 1.20, 2: 1.50, 3: 1.90}

def cotizar(valor, siniestros=0, edad=1.00, zona=1.00, uso=1.00):
    if siniestros >= 4:
        return None, "rechazada"
    prima = BASE * edad * zona * uso * AUTO(valor) * SINIESTROS[min(siniestros, 3)]
    decision = "a suscriptor" if siniestros >= 2 or valor > 40000 else "aceptada"
    return round(prima, 2), decision

print(cotizar(16000))
print(cotizar(24000))

inicio = time.perf_counter()
for _ in range(100000):
    cotizar(16000)
print(f"100 000 cotizaciones en {time.perf_counter() - inicio:.2f} s")
```

Ejecútalo:

```
# Windows
python tarifa.py

# macOS y Linux
python3 tarifa.py
```

1. Comprueba que la primera línea da la prima de Florencia y la segunda la de su SUV.
2. Agrega una línea para un conductor de 20 años (factor de edad 1,60) en una zona de alto robo (1,25).
3. Calcula cuántas cotizaciones por segundo hace tu computadora con el tiempo medido.

**Qué observar:** el cálculo es baratísimo: millones de multiplicaciones caben en un segundo. Los 300 ms de un motor real se gastan en recibir los datos, validarlos y pedir información externa, no en multiplicar.

## El motor de tarifas: responder una cotización en milisegundos para la web, el corredor y el comparador

El **motor de tarifas** (*rating engine*) es el programa que recibe los datos y devuelve el precio. Lo usan la web, la app, el portal de los corredores y los comparadores, para que todos obtengan el mismo número con los mismos datos. Se conecta por **API** (*Application Programming Interface*, interfaz de programación de aplicaciones: una puerta para que un programa pida cosas a otro): el comparador envía una solicitud y recibe una respuesta.

Seguros Ejemplo atiende unas **35 000 cotizaciones por día**, es decir unas 0,4 por segundo en promedio, con picos mucho mayores. Su objetivo es responder en **menos de 300 ms**, porque el comparador no espera: quien tarde demasiado no aparece en la lista.

*Diagrama: **Una cotización en milisegundos.** El tiempo corre hacia abajo. La solicitud entra por el API, el motor pide los datos externos, aplica la tarifa y las reglas y devuelve el precio. Los tiempos son de ejemplo; fíjate que la consulta externa es la parte más lenta.* ([ver el diagrama](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html#06-diagrama-2))

Tres detalles lo hacen posible: las tablas de la tarifa se cargan en memoria, las consultas externas tienen un tiempo máximo (con un valor por defecto si no responden) y cada cotización se guarda con la **versión de la tarifa** usada, para poder explicar un año después por qué costó eso.

## Las reglas de suscripción: aceptar, rechazar, pedir más datos o pasar a un suscriptor

**Suscribir** (*underwriting*) es decidir si se acepta un riesgo y en qué condiciones. El **suscriptor** (*underwriter*) es la persona que lo decide cuando no alcanza una regla. La mayor parte de las solicitudes simples las decide un **motor de reglas** (*rules engine*), que aplica condiciones como «si X, entonces Y» y da uno de cuatro resultados:

- **Aceptar:** se emite sola.
- **Rechazar:** fuera de lo que la compañía quiere asegurar.
- **Pedir más datos:** falta una foto, una inspección, un examen.
- **Pasar a un suscriptor:** hay algo fuera de lo normal que una persona debe mirar.

*Diagrama: **El árbol de decisión.** Las preguntas van en orden: datos completos, reglas de rechazo, señales fuera de lo normal. Solo si pasa las tres se emite sin intervención.* ([ver el diagrama](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html#06-diagrama-3))

Con Florencia el camino fue el de abajo: datos completos, ninguna regla de rechazo, nada raro, emisión automática. La vida la contrató de otra forma, pero con la misma idea. El sábado 18 de marzo de 2028, a las 21:30, pidió desde la app un seguro de vida temporal a 20 años por 80 000 dólares, contestó un cuestionario de salud y en **4 minutos** tenía la aprobación y una prima de 168,00 al año (14,00 al mes), con su madre como beneficiaria. No hubo suscriptor porque sus respuestas no activaron ninguna regla y la suma estaba en el rango que se aprueba solo.

*Diagrama: **Vida por la app en 4 minutos.** El cuestionario consume casi todo el tiempo; el motor contesta al instante y el *core* (el sistema que administra las pólizas) emite la póliza.* ([ver el diagrama](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html#06-diagrama-6))

En los siguientes laboratorios cotizas a cinco conductores y después ajustas cuánto se automatiza.

> **Laboratorio interactivo: Cotiza a cinco conductores**
>
> Elige un conductor y cambia su edad, zona, uso, valor del auto y siniestros previos. Observa cómo cada factor mueve la prima y qué combinación dispara una revisión manual o un rechazo.
>
> Base de 600 dólares. Todos los factores y reglas son ilustrativos; el impuesto del 10 % va aparte.
>
> Se usa en la página: https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html#06-lab-1

> **Laboratorio interactivo: Cuánto se automatiza**
>
> Mueve el umbral hasta el que se acepta solo, el umbral desde el que se rechaza y el número de suscriptores. Mira qué parte se emite sola, cuánto tarda el resto y cuánto riesgo malo se cuela. Los datos son simulados.
>
> 200 solicitudes por día, simuladas. El puntaje va de 0 a 100 (más alto, más riesgo). Supuesto: el suscriptor detecta y frena 7 de cada 10 solicitudes malas y rechaza por error 1 de cada 20 buenas.
>
> Se usa en la página: https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html#06-lab-2

Ese intercambio es la razón de fondo. Abrir más la puerta acelera la venta y abarata la operación, pero deja entrar solicitudes que un suscriptor habría frenado. Cerrarla protege la **siniestralidad** (*loss ratio*, la parte de la prima que se va en pagar siniestros) y llena la bandeja de casos, y el cliente con prisa se va a otra oferta.

## Datos externos: buró, registros de vehículos, mapas de riesgo y telemática

El motor no se fía solo de lo que el cliente teclea:

- **Buró de crédito** (*credit bureau*): en algunos países se permite usar información de crédito para tarificar; en otros está prohibido o limitado.
- **Registro de vehículos:** confirma marca, modelo, año y si el auto figura como robado.
- **Mapas de riesgo** (*hazard maps*): dicen si una casa está en zona inundable o sísmica. Para el hogar de Florencia importa el terremoto.
- **Telemática** (*telematics*): un teléfono o un equipo en el auto mide cómo se maneja (frenadas, velocidad, horario). Desde julio de 2025 Seguros Ejemplo tiene una app de manejo; cuando Florencia cambió a la SUV la activó, y en la renovación de enero de 2029 le dio un 8 % de descuento. Cómo se convierten esos datos en una señal de riesgo está en [Aprendizaje automático, sensores y telemática](https://aaramirez.github.io/aprendizaje-estadistico/15-sensores-y-telematica.html).

*Diagrama: **Datos que alimentan el motor.** Cada fuente entra con su permiso, su costo y su calidad. Si una fuente falla, el motor debe saber qué hacer: usar un valor por defecto, pedir el dato al cliente o mandar el caso a un suscriptor.* ([ver el diagrama](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html#06-diagrama-4))

## Lo que la ley no deja usar y por qué el precio también se gobierna

Un dato puede predecir y aun así no poder usarse. En la Unión Europea, el Tribunal de Justicia resolvió en 2011 (caso *Test-Achats*) que desde el **21 de diciembre de 2012** las primas y prestaciones deben ser iguales para hombres y mujeres. Cada país fija sus propias reglas sobre qué características están protegidas, y hay un problema adicional: un dato permitido puede funcionar como **sustituto** (*proxy*) de uno prohibido, por ejemplo una zona que coincide con un grupo de personas. Por eso no basta con borrar la columna.

También importa **cómo** se cambia el precio. En el Reino Unido, la **FCA** (*Financial Conduct Authority*, autoridad de conducta financiera) prohibió desde el 1 de enero de 2022 cobrarle en la renovación a un cliente de hogar o auto más de lo que pagaría como cliente nuevo; la práctica de subir el precio cada año a quien no se va se conocía como *price walking*.

Por eso la tarifa se **gobierna**: alguien la propone, otro la revisa, se registra ante el supervisor cuando la norma lo pide, se prueba con datos, se publica con versión y fecha, y después se vigila.

*Diagrama: **La tarifa como proceso.** Las seis etapas forman un ciclo. La vigilancia mira la siniestralidad y también si algún grupo sale perjudicado sin justificación, y devuelve el resultado a quien propone.* ([ver el diagrama](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html#06-diagrama-5))

La tarifa y la suscripción a fondo (variables, modelos, reglas, pruebas y despliegue) están en [Tarificación y suscripción](https://aaramirez.github.io/tarificacion-y-suscripcion/temario.html). La matemática de fondo: Teoría del riesgo, [cap. 8 «Primas a priori: tarificación con modelos lineales generalizados»](https://aaramirez.github.io/mate-teoria-del-riesgo/08-primas-a-priori-con-glm.html) y [cap. 9 «Teoría de la credibilidad y sistemas *bonus-malus*»](https://aaramirez.github.io/mate-teoria-del-riesgo/09-teoria-de-la-credibilidad.html); en ellos verás cómo se estiman los factores y cómo el historial de cada uno corrige el precio.

> **En la práctica.** Si un cliente pregunta «¿por qué me cobran esto?», la respuesta está en la cotización guardada: versión de la tarifa, datos usados y reglas que se activaron. Si no se puede reconstruir, el sistema está incompleto. Y antes de sumar un dato nuevo al motor, pregunta si la ley lo permite, si es de calidad y si se lo puedes explicar al cliente.

> **Un caso real.** Una aseguradora mediana de la región amplió la emisión automática para ganar ventas en comparadores. Las ventas subieron, y meses después la siniestralidad de un tramo de autos de alto valor también. No había una regla que mandara esos casos a revisión: agregarla redujo un poco la automatización, pero cortó la pérdida. El umbral se revisa desde entonces con los datos de siniestros de cada trimestre.

**Lo que te llevas:** tarificar es cobrar a cada uno según su riesgo; suscribir es decidir a quién aceptar: los dos se escriben como reglas que un motor aplica igual a todos.

### Pruébate

- **Con prima base 600 y un factor de auto de 1,14, ¿cuánto paga quien tiene todo lo demás en 1,00?**
  Respuesta: 600 × 1,14 = 684,00.
- **Si la prima pura es 410,40 y gastos, comisión y margen suman 40 % de la prima, ¿cuál es la prima neta?**
  Respuesta: 410,40 ÷ (1 − 0,40) = 684,00.
- **¿Qué cuatro resultados puede dar un motor de reglas de suscripción?**
  Respuesta: Aceptar, rechazar, pedir más datos o pasar a un suscriptor.
- **¿Por qué se guarda la versión de la tarifa con cada cotización?**
  Respuesta: Para poder reconstruir y explicar el precio después, aunque la tarifa haya cambiado.
- **¿Qué es un dato sustituto (*proxy*)?**
  Respuesta: Un dato permitido que se comporta como uno prohibido porque está muy relacionado con él.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un modelo lineal generalizado, en una idea?
   Pista: busca «GLM seguros tarificación».
2. ¿Qué significa «latencia» de un sistema y por qué se mide con percentiles?
   Pista: busca «percentil 99 latencia».
3. ¿Qué es la selección adversa y cómo la combate una tarifa?
   Pista: busca «selección adversa seguros».
4. ¿Cómo se calcula la suma asegurada de reconstrucción de una casa?
   Pista: busca «valor de reconstrucción vs valor de mercado».
5. ¿Qué dice la ley de tu país sobre usar la edad o la zona en el precio de un seguro?
   Pista: busca la norma de tu supervisor de seguros.

### Para saber más

- [Tribunal de Justicia de la UE: sentencia Test-Achats, comunicado (inglés, PDF)](https://curia.europa.eu/jcms/upload/docs/application/pdf/2011-03/cp110012en.pdf) · norma
- [FCA: medidas contra la penalidad por fidelidad en hogar y auto (inglés)](https://www.fca.org.uk/news/press-releases/fca-confirms-measures-protect-customers-loyalty-penalty-home-and-motor-insurance-markets) · caso
- [Open Policy Agent: un motor de reglas de código abierto (inglés)](https://www.openpolicyagent.org/) · herramienta
- [Documentación de Python: el módulo time](https://docs.python.org/es/3/library/time.html) · referencia
