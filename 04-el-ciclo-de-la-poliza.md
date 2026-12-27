---
titulo: "El ciclo de la póliza: de la cotización a la renovación"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 04 de 16"
url: https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El ciclo de la póliza: de la cotización a la renovación

*Un martes de agosto Florencia cambia de auto y el sistema tiene que saber qué decía su póliza el día anterior, qué dice hoy y cuánto cuesta la diferencia. Este capítulo recorre la vida de una póliza, de la cotización a la renovación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html.

Martes 15 de agosto de 2028. Florencia recibe las llaves de un **SUV 2027** que vale **24 000 dólares** y entrega el sedán. En la app escribe: «Cambié de auto». Unos minutos después tiene un documento nuevo y un mensaje: pagará **104,84 dólares** más, una sola vez, junto con la cuota de septiembre.

Para que eso ocurra sin errores, el sistema tiene que contestar tres preguntas. ¿Qué cubría la póliza **ayer**, por si hay un reclamo por algo que pasó ayer? ¿Qué cubre **desde hoy**? ¿Y cuánto vale la diferencia por el tiempo que queda? Responderlas es el trabajo de todo este capítulo.

> **Imagínalo así.** Una póliza es como el expediente de un inquilino: no se borra la página vieja cuando cambia algo. Se agrega una hoja nueva con fecha. Si alguien pregunta qué se acordaba en marzo, se abre la hoja de marzo.

*Diagrama: **El ciclo de una póliza.** Cotizar, suscribir, emitir, cobrar, cambiar (endoso) y al final renovar, no renovar o cancelar. Bajo cada etapa, el área que la atiende y el sistema donde queda escrita: el principal es el *core* (*policy administration system*, PAS, sistema de administración de pólizas). Los cambios y el cobro ocurren muchas veces durante la vigencia.* ([ver el diagrama](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html#04-diagrama-1))

## La póliza como contrato

La **póliza** (*insurance policy*) es el contrato por el que una aseguradora se obliga a pagar si ocurre un hecho incierto, a cambio de una **prima** (*premium*), que es su precio. Estas son sus piezas, con las de Florencia:

| Pieza | Qué es | En el auto de Florencia |
|---|---|---|
| **Tomador** (*policyholder*) | Quien contrata y paga | Florencia |
| **Asegurado** (*insured*) | La persona o bien protegido por el contrato | Florencia como conductora y dueña |
| **Beneficiario** (*beneficiary*) | Quien recibe el pago | Ella; en daños a terceros, el dinero va al afectado |
| **Objeto asegurado** (*insured object*) | Lo que se asegura | El sedán 2023, valorado en 16 000 |
| **Coberturas** (*coverages*) | Los hechos por los que se paga | Daños propios, daños a terceros, robo y lesiones |
| **Suma asegurada** (*sum insured*) | El máximo que se paga | El valor del auto; 50 000 en responsabilidad civil |
| **Deducible** (*deductible*) | Lo que paga el asegurado antes | 300 en daños propios |
| **Vigencia** (*policy period*) | Desde cuándo hasta cuándo | 15-1-2028 00:00 al 15-1-2029 00:00 |

La **responsabilidad civil** es el deber de pagar el daño que causas a otros. La vigencia de Florencia dura **366 días** porque 2028 es bisiesto.

Los papeles no siempre son la misma persona. En su seguro de salud, el tomador es **Farmacias Ejemplo** (firma Leticia Valdés, por intermedio de la corredora **Ivonne Echeverría**) y Florencia es la titular asegurada. En el de hogar, ella es tomadora, pero **Banco Ejemplo** es **beneficiario preferente** (*loss payee*): si el apartamento se destruye, el banco cobra primero lo que se le debe. En el de vida, la beneficiaria es su madre.

*Diagrama: **Quién es quién en una póliza.** A la izquierda, quien contrata y paga; en el centro, la póliza con su objeto y coberturas; a la derecha, quién recibe el dinero. Debajo, los tres ejemplos de Florencia: en cada póliza los papeles se reparten distinto.* ([ver el diagrama](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html#04-diagrama-2))

## Condiciones generales, particulares y anexos

Una póliza no es un solo papel. Son tres capas, de lo común a lo particular.

| Documento | Qué dice | Quién lo cambia |
|---|---|---|
| **Condiciones generales** (*general conditions*) | Las reglas de ese producto para todos: coberturas, **exclusiones** (lo que no se paga), cómo avisar un siniestro, plazos | El área técnica; en muchos países el supervisor las registra o revisa |
| **Condiciones particulares** (*declarations*) | Los datos de **esta** póliza: tomador, auto, sumas, deducible, prima, vigencia | El sistema al emitir o cambiar |
| **Anexos** y **endosos** (*riders*, *endorsements*) | Lo que se agrega o modifica después | Un cambio aceptado durante la vigencia |

Cuando las particulares o un anexo dicen algo distinto de las generales, lo normal es que mande lo más específico, pero la regla exacta la pone el contrato y la ley de cada país. Las exclusiones se leen antes de firmar, no después del choque: en daños propios suelen excluirse, por ejemplo, el desgaste normal o conducir sin licencia.

*Diagrama: **Las capas de la póliza.** Abajo, las condiciones generales comunes a miles de pólizas. Encima, las particulares de Florencia. Arriba, el endoso de agosto, que modifica el auto y la prima sin borrar lo anterior.* ([ver el diagrama](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html#04-diagrama-3))

## Cotizar y suscribir

**Cotizar** (*quoting*) es dar un precio para un riesgo descrito. **Suscribir** (*underwriting*) es decidir si la aseguradora acepta ese riesgo y con qué condiciones. Van juntos, pero no son lo mismo: se puede dar un precio y luego no aceptar el riesgo.

El 8 de enero el motor de tarifas responde a ComparaFácil con **684,00** de prima neta. Ese número ya trae cuatro partes: 410,40 de siniestros esperados, 95,76 de gastos de administración, 102,60 de comisión para el comparador y 75,24 de margen. El impuesto del 10 % va aparte: el total es **752,40**.

Las reglas de suscripción dan cuatro respuestas posibles:

- **Aceptar** tal como está (el caso del sedán de Florencia).
- **Aceptar con condiciones**: más deducible o una exclusión.
- **Derivar** a una persona: datos que no cuadran o sumas grandes.
- **Rechazar**.

Para decidir, la aseguradora depende de lo que le cuenta el cliente. Si alguien oculta un dato importante (un daño previo, que el auto se usa para repartir), el contrato o la ley pueden permitir negar el pago. Cómo se calcula el precio y cómo funciona el motor de reglas es tema de [Tarificación y suscripción](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html).

## Emitir: el número y el momento en que nace la cobertura

**Emitir** (*issuance*) es convertir una cotización aceptada en un contrato: el core crea el registro, asigna un **número de póliza** único (`AU-2028-104733`), genera las condiciones particulares y el certificado, y avisa a facturación para que arme las cuotas.

Hay dos fechas que no conviene confundir: cuándo se **firma** o acepta el contrato y desde cuándo hay **cobertura** (*cover* o *coverage start*). Florencia acepta esa noche, pero su cobertura empieza el **15 de enero a las 00:00**. Un choque el 14 no estaría cubierto por esta póliza. Muchas reglas exigen, además, que la prima (o la primera cuota) esté pagada para que la cobertura empiece; eso depende del contrato y la ley.

*Diagrama: **De la cotización a la póliza.** ① Florencia pide precio. ② El comparador consulta el motor de tarifas. ③ Recibe 684,00 más impuesto. ④ Ella acepta. ⑤ Las reglas de suscripción aprueban. ⑥ El core emite la póliza. ⑦ Facturación arma 12 cuotas de 62,70. ⑧ Ella recibe sus documentos.* ([ver el diagrama](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html#04-diagrama-4))

> **Laboratorio interactivo: La póliza de Florencia, etapa por etapa**
>
> Recorre las etapas de su seguro de auto y mira qué documento se genera, qué cambia en la póliza, qué sistema actúa y qué ven ella, el corredor y la aseguradora.
>
> Las versiones nunca se borran: la tabla muestra lo que el core recuerda en cada etapa.
>
> Se usa en la página: https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html#04-lab-1

## Cobrar la prima: contado, cuotas y suspensión

La prima se puede pagar de **contado** (todo al inicio) o en **cuotas** (*installments*). Florencia elige 12 cuotas de **62,70** con **débito automático** de su cuenta de Banco Ejemplo: 12 × 62,70 = 752,40. La primera cae el 15 de enero y las demás el día 15 de cada mes.

Facturación no sabe solo cobrar: sabe qué hacer cuando no llega el dinero. Una práctica común es dar un **plazo de gracia** (*grace period*), después **suspender** la cobertura y, si la deuda sigue, **anular** la póliza. En este curso, como ejemplo, Seguros Ejemplo da 15 días de gracia, suspende desde el día 16 y anula a los 60 días. Los plazos y sus efectos cambian según el país y el contrato, y el asegurado debe ser avisado.

*Diagrama: **Si la cuota no llega.** Ejemplo del curso: una cuota vence el 15 de abril. Hasta el 30 hay gracia y la cobertura sigue; desde el 1 de mayo queda suspendida; a los 60 días la póliza se anula. Pagar antes de la anulación reactiva la cobertura, pero no cubre lo que pasó mientras estaba suspendida.* ([ver el diagrama](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html#04-diagrama-5))

La distinción que sostiene todo lo demás es **prima devengada** y **no devengada** (*earned* y *unearned premium*). La aseguradora se «gana» la prima día a día. El 1 de abril, por mucho que hayas pagado, parte de tu prima todavía corresponde a protección que no has recibido.

## Endosos: cambiar a mitad de vigencia

Un **endoso** (*endorsement*) es el documento que modifica una póliza vigente: cambiar el auto, la dirección, la suma asegurada o el beneficiario. No reemplaza la póliza: agrega una **versión** con su fecha de efecto.

Cuando el cambio altera el riesgo, la aseguradora recalcula el precio. La regla más usada es la **prorrata** (*pro rata*): se cobra o devuelve la diferencia de primas anuales por la fracción de año que queda.

> diferencia = (prima nueva − prima anterior) × días que quedan ÷ días de la vigencia

El 15 de agosto quedan **153 de 366 días**. La prima anual del SUV es **912,00**:

| Cuenta | Resultado |
|---|---|
| (912,00 − 684,00) × 153 ÷ 366 | 95,31 |
| Impuesto del 10 % | 9,53 |
| **Total a cobrar** | **104,84** |

Ese mismo día Florencia activa la app de manejo, que más adelante le dará un descuento. El cobro llega de una sola vez con la cuota de septiembre (62,70 + 104,84 = 167,54); las cuotas siguientes vuelven a 62,70. Si el auto nuevo costara menos, la diferencia saldría negativa y se **devolvería** o se descontaría de cuotas futuras.

*Diagrama: **El endoso, paso a paso.** Se lee de arriba abajo. ① La app envía los datos del SUV al motor de tarifas; ② el motor entrega la nueva prima anual al *core*; ③ el *core* crea la versión con efecto el 15 de agosto y calcula la prorrata; ④ Florencia recibe su documento y la diferencia; ⑤ facturación anota el cargo; ⑥ y ⑦, con la cuota de septiembre, Banco Ejemplo debita todo junto. A la derecha, las dos fechas. Simplificado: entre los sistemas hay más mensajes.* ([ver el diagrama](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html#04-diagrama-7))

> **Laboratorio interactivo: Cambio a mitad de año: prorrata**
>
> Mueve la fecha del cambio y la nueva prima anual y mira el cobro o la devolución. También puedes ver qué pasaría si cancelara la póliza ese día.
>
> Vigencia del 15-1-2028 al 15-1-2029 (366 días). Prima anterior 684,00 netos; impuesto 10 %. La cancelación supone la regla de prorrata del curso y 12 cuotas de 62,70 cobradas el día 15.
>
> Se usa en la página: https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html#04-lab-2

### Práctica (en el navegador): Calcula la prorrata en una hoja de cálculo

En una hoja de cálculo (LibreOffice Calc, Excel o Google Sheets, con datos inventados) vas a rehacer el endoso.

1. En `A1` escribe la fecha de inicio `=FECHA(2028;1;15)`, en `A2` la de fin `=FECHA(2029;1;15)` y en `A3` la del cambio `=FECHA(2028;8;15)`. En inglés la función es `DATE` y se separa con comas.
2. En `A4` pon los días de vigencia `=A2-A1`; en `A5` los días que quedan `=A2-A3`.
3. En `A6` calcula `=(912-684)*A5/A4` y en `A7` suma el 10 % de impuesto: `=A6*1,1` (usa punto decimal si tu hoja está en inglés).
4. Cambia la fecha del cambio a `=FECHA(2028;2;15)` y compara.

**Qué observar:** `A4` da 366 y `A5` da 153, y los montos son 95,31 y 104,84 (con dos decimales). Si el cambio es en febrero, quedan muchos más días y la diferencia es mayor: el tiempo que queda pesa tanto como el salto de prima.

### Práctica (en la terminal): Pregúntale a una póliza qué decía cualquier día

Vas a guardar versiones con dos fechas: **desde cuándo vale** (efecto) y **cuándo se registró**. A esto se le llama modelo **bitemporal**. Solo necesitas Python 3.

1. Guarda este programa como `versiones.py`.

```
from datetime import date

# (registrado, efecto, auto, prima neta anual)
versiones = [
    (date(2028, 1, 8),  date(2028, 1, 15), "sedán 2023", 684.00),
    (date(2028, 8, 15), date(2028, 8, 15), "SUV 2027",   912.00),
]

def que_decia(dia, sabiendo_el):
    conocidas = [v for v in versiones if v[0] <= sabiendo_el and v[1] <= dia]
    if not conocidas:
        return "sin cobertura"
    v = max(conocidas, key=lambda v: (v[1], v[0]))
    return f"{v[2]} a {v[3]:.2f}"

hoy = date(2028, 12, 31)
for dia in (date(2028, 1, 14), date(2028, 3, 1), date(2028, 8, 14), date(2028, 8, 16)):
    print(dia, "->", que_decia(dia, hoy))
```

2. Ejecútalo.

```
# Windows
python versiones.py

# macOS y Linux
python3 versiones.py
```

3. Cambia la fecha de registro del SUV a `date(2028, 8, 17)`, como si el cambio se hubiera cargado tarde. Luego compara `que_decia(date(2028, 8, 16), date(2028, 8, 16))` con `que_decia(date(2028, 8, 16), hoy)`.

**Qué observar:** el 14 de enero no hay cobertura; en marzo y el 14 de agosto vale el sedán; el 16 de agosto, el SUV. Con la carga tardía, el sistema «sabía» el 16 de agosto que había un sedán y hoy sabe que ese día ya regía el SUV. Guardar las dos fechas permite explicar por qué se pagó o se cobró algo antes de la corrección.

## Renovar, no renovar o cancelar

Cuando termina la vigencia, la póliza puede tener tres finales:

- **Renovar** (*renewal*): empieza una vigencia nueva, con su precio y a veces con condiciones nuevas.
- **No renovar**: una de las partes decide no seguir, con el aviso que exija el contrato.
- **Cancelar** (*cancellation*): termina antes de tiempo, por decisión del cliente, por falta de pago o por otra causa prevista.

Seguros Ejemplo renueva unas **1 400 pólizas por día** en el lote nocturno. En el auto de Florencia, el precio del 15 de enero de 2029 sube **6 %** por el costo de los repuestos y baja **8 %** por la app de manejo: 912,00 × 1,06 × 0,92 = **889,38** de prima neta. La nueva vigencia va del 15-1-2029 al 15-1-2030. En este curso, Seguros Ejemplo le avisa el precio un mes antes para que pueda decidir.

Si el cliente cancela, la aseguradora devuelve la **prima no consumida**: lo pagado menos lo devengado hasta ese día. Con la regla de prorrata del curso, si Florencia cancelara el 15 de agosto sin haber hecho el endoso, con 213 días transcurridos y 8 cuotas pagadas (501,60), se habrían devengado 752,40 × 213 ÷ 366 = 437,87 y le devolverían **63,73**. Otros contratos usan una **tabla de corto plazo** (*short-rate*), que retiene más cuando el cliente es quien cancela; si hubo un siniestro, además, las reglas pueden cambiar.

*Diagrama: **La prima en la línea del tiempo.** Los 366 días de la vigencia: la parte devengada crece hasta el 15 de agosto (213 días); quedan 153. La franja superior muestra el cambio de prima: 684 antes y 912 después, solo sobre los días que quedan.* ([ver el diagrama](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html#04-diagrama-6))

## Lo que ve cada parte en cada etapa

La misma póliza se mira desde tres lugares distintos:

| Etapa | La clienta ve | El corredor ve (si lo hay) | La aseguradora ve |
|---|---|---|---|
| Cotizar | Precio y coberturas en pantalla | Comparativa y su comisión | Datos del riesgo y la tarifa usada |
| Suscribir | «Aceptado» o una pregunta más | El motivo de una derivación | Reglas aplicadas y su versión |
| Emitir | Póliza y certificado | La póliza en su cartera | Registro, número y asiento |
| Cobrar | Cuotas y recibos | Cobros pendientes | Mora y prima devengada |
| Endoso | Documento nuevo y diferencia | El cambio y su comisión | Versiones con fecha de efecto |
| Renovar o cancelar | Nuevo precio o devolución | Avisos para retener al cliente | Retención, cancelaciones y motivos |

En el auto de Florencia no hay corredor: llegó por ComparaFácil. En el colectivo de salud, la corredora Ivonne ve lo que Farmacias le encargó. La privacidad manda que cada uno vea solo lo que le toca: la empresa no debería ver los diagnósticos de sus empleados.

> **En la práctica.** Un error típico: el cambio de auto se carga días después de la llamada del cliente y el sistema cobra desde la fecha de carga, no desde la del cambio. Si atiendes a un cliente, pregunta siempre la **fecha de efecto** y repítela. Si trabajas con reportes, aclara si cuentas pólizas emitidas en el mes o pólizas vigentes: no es lo mismo. Si trabajas en sistemas, una cancelación o un endoso que se reprocesa dos veces cobra dos veces: cada operación necesita una clave que impida duplicarla. Cómo lo resuelve el sistema central está en [El core de seguros](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html).

**Lo que te llevas:** una póliza es un contrato vivo. Cada cambio deja una versión nueva con su fecha, y el sistema tiene que saber qué decía la póliza cualquier día de su vida. El siniestro que pone a prueba esas fechas llega en [Siniestros](https://aaramirez.github.io/seguros/07-siniestros.html).

### Pruébate

- **¿Por qué el choque del 14 de enero no estaría cubierto por la póliza de Florencia?**
  Respuesta: Porque la cobertura empieza el 15 de enero a las 00:00, aunque ella haya aceptado antes.
- **¿Qué diferencia hay entre tomador, asegurado y beneficiario?**
  Respuesta: El tomador contrata y paga; el asegurado es la persona o bien protegido; el beneficiario recibe el pago. Pueden ser personas distintas, como en el colectivo de salud o el hogar con banco.
- **¿Por qué el endoso de agosto cuesta 104,84 y no 228?**
  Respuesta: 228 es la diferencia anual; solo quedan 153 de 366 días, así que se cobra 95,31 más 9,53 de impuesto.
- **¿Qué es la prima no devengada?**
  Respuesta: La parte de la prima que corresponde a protección que todavía no se ha dado; es la base de las devoluciones.
- **¿En qué se diferencian las condiciones generales de las particulares?**
  Respuesta: Las generales son las reglas del producto para todos; las particulares, los datos de esta póliza.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué pasa en tu país si se deja de pagar una cuota de un seguro: hay plazo de gracia obligatorio?
   Pista: busca «plazo de gracia póliza de seguro» y el nombre de tu país.
2. ¿Qué plazo y qué efectos fija la ley de tu país ante la reticencia (nulidad del contrato, reducción de la indemnización)?
   Pista: busca «reticencia o falsedad en la declaración del riesgo».
3. ¿Qué es el derecho de retracto en los seguros contratados en línea?
   Pista: busca «derecho de desistimiento seguro contratado a distancia».
4. ¿Cómo se guarda la firma electrónica de un contrato para que sirva como prueba?
   Pista: busca «firma electrónica simple y avanzada».

### Para saber más

- [Insurance Information Institute: glosario de seguros (inglés)](https://www.iii.org/resource-center/iii-glossary) · referencia
- [Insurance Information Institute: entender los deducibles (inglés)](https://www.iii.org/article/understanding-your-insurance-deductibles) · lectura
- [ACORD: estándares de la industria (inglés)](https://www.acord.org/standards-architecture) · estándar
- [IAIS: principios básicos de seguros, ICP (inglés)](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma
