---
titulo: "Reservas e inversiones: el dinero que se guarda para pagar"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 11 de 16"
url: https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Reservas e inversiones: el dinero que se guarda para pagar

*De los 900 millones de dólares del balance de Seguros Ejemplo, 640 son dinero que debe a sus asegurados. Este capítulo muestra qué hay dentro de esa cifra, cómo se estima lo que todavía no se sabe y dónde se invierte mientras llega el momento de pagar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html.

Miércoles 31 de mayo de 2028, cierre de mes en Seguros Ejemplo. **Marisela Rengel**, la actuaria jefa, tiene que decir cuánto debe la compañía. Hay deudas que ya tienen nombre y monto: el choque de **Florencia Achával**, del 9 de mayo, sigue abierto, el taller terminó el 26 y el pago de 2 570 dólares sale el 2 de junio. Hay deudas que nadie conoce todavía: alguien se fracturó ayer y avisará la semana que viene. Y hay primas cobradas por un servicio que aún no se ha prestado: Florencia pagó por un año de protección y apenas han pasado cuatro meses y medio.

Ninguna de esas tres cosas es un gasto que se pueda dejar para después. La aseguradora cobró primero, así que ahora guarda. A ese dinero guardado se le llama **reservas técnicas** (*technical provisions*, provisiones técnicas en muchos países).

> **Imagínalo así.** Es como un organizador de viajes que cobra por adelantado las excursiones de todo el año. El dinero está en su cuenta, pero no es suyo: una parte corresponde a viajes que todavía no ocurren, otra a reembolsos que ya le pidieron y otra a reclamos que van a llegar aunque todavía nadie haya llamado. Si se lo gasta como ganancia, el día que haya que cumplir no le alcanza.

## El balance de una aseguradora: las reservas son su deuda con los asegurados

El **balance** (*balance sheet*) es la foto de un día: a la izquierda lo que la compañía tiene (**activos**, *assets*) y a la derecha lo que debe (**pasivos**, *liabilities*) y lo que queda para los dueños (**patrimonio**, *equity*). Los dos lados suman lo mismo. Este es el de Seguros Ejemplo (simulado, millones de dólares):

| Activos |  | Pasivos y patrimonio |  |
|---|---|---|---|
| Inversiones | 600 | Reservas técnicas | 640 |
| Efectivo | 40 | Otros pasivos | 80 |
| Primas por cobrar | 90 | Patrimonio | 180 |
| Parte del reaseguro en las reservas | 70 |  |  |
| Otros | 100 |  |  |
| **Total** | **900** | **Total** | **900** |

*Diagrama: **El balance de Seguros Ejemplo en dos columnas.** A la izquierda, en qué está puesto el dinero; a la derecha, de quién es. Las reservas técnicas ocupan 640 de los 900: siete de cada diez dólares del balance están comprometidos con los asegurados. El patrimonio, 180, es lo único que es de los dueños.* ([ver el diagrama](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html#11-diagrama-1))

Las reservas técnicas de Seguros Ejemplo se reparten en tres grandes bloques: **vida 380**, **siniestros pendientes 160** (de ellos, 45 por siniestros que nadie ha avisado) y **prima no devengada 100**. Una parte de lo que debe la cubrirán los reaseguradores, y por eso aparecen como activo 70 millones: es lo que la compañía espera recuperar de ellos, como verás en [Reaseguro](https://aaramirez.github.io/seguros/10-reaseguro.html).

Esto explica una frase que desconcierta a quien llega de otra industria: una aseguradora puede tener mucho dinero en el banco y en bonos y no ser rica. La mayor parte está apartada.

## Prima no devengada: la parte del año que todavía no se ha consumido

La prima se cobra por un periodo de protección. A medida que pasan los días, la aseguradora **gana** (*earns*) la prima; lo que falta por ganar es la **prima no devengada** (*unearned premium reserve*, UPR). Si Florencia cancelara hoy, esa es, en términos generales, la parte que habría que devolverle (menos lo que digan las condiciones).

Su póliza de auto, `AU-2028-104733`, tiene una prima neta de 684,00 dólares (sin impuesto) y cubre del 15 de enero de 2028 al 15 de enero de 2029: 366 días, porque 2028 es bisiesto. Del 15 de enero al 31 de mayo han corrido 138 días. Así que la compañía ha ganado 257,90 y todavía guarda **426,10**. El reparto es por días, a lo que se llama **prorrata temporis** (en proporción al tiempo).

*Diagrama: **La prima de Florencia al cierre del 31 de mayo.** La barra es el año de cobertura. La parte de la izquierda ya se ganó (257,90); la de la derecha es reserva de prima no devengada (426,10). Cada día que pasa la frontera se corre un poco hacia la derecha.* ([ver el diagrama](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html#11-diagrama-2))

La distinción tiene consecuencias. Las **primas emitidas** (*written premiums*) son lo que se vendió en el periodo; las **primas devengadas** (*earned premiums*), lo que corresponde al servicio ya prestado. Los indicadores técnicos comparan siniestros con primas devengadas, no con las emitidas: de lo contrario, una campaña de ventas en diciembre haría parecer barato el año. Mientras tanto, las comisiones ya se pagaron, así que una compañía que crece rápido suele ver peores números al principio. Muchas normas permiten diferir parte de ese costo y repartirlo en el año; la forma exacta depende de la norma que aplique.

Prueba con varias pólizas y distintas fechas de cierre.

> **Laboratorio interactivo: Prima devengada: cuánto ya se ganó y cuánto sigue guardado**
>
> Agrega pólizas anuales en distintos meses de 2028 y mueve la fecha de cierre. Cada línea de tiempo se parte en lo devengado y lo que todavía es reserva.
>
> Cada póliza empieza el día 1 del mes elegido (la de Florencia, el 15 de enero de 2028), dura un año y la prima se reparte por días. No se consideran endosos ni cancelaciones.
>
> Se usa en la página: https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html#11-lab-1

### Práctica (en el navegador): Reparte la prima en una hoja de cálculo

En Google Sheets, LibreOffice Calc o Excel vas a calcular la prima no devengada de tres pólizas inventadas. Usa solo datos de ejemplo.

1. Escribe en una fila las columnas Póliza, Inicio, Fin, Prima y Cierre. En la primera fila pon la de Florencia: inicio `15/01/2028`, fin `15/01/2029`, prima `684`, cierre `31/05/2028`.
2. Agrega una columna Días transcurridos con `=MAX(0; MIN(E2+1; C2) - B2)` (en Excel en inglés, los argumentos se separan con comas). El `+1` cuenta el día del cierre completo.
3. En Devengada escribe `=D2 * F2 / (C2 - B2)` y en No devengada, `=D2 - G2`.
4. Inventa dos pólizas más que empiecen en marzo y en mayo y cambia la fecha de cierre a `31/12/2028`.

**Qué observar:** con los datos de Florencia deben salir 138 días, 257,90 devengada y 426,10 no devengada. Al cierre de diciembre casi todo su año está ganado, mientras que una póliza vendida en mayo todavía tiene meses guardados. La reserva no depende de cuánto cobraste, sino de cuánto tiempo falta.

## Siniestros pendientes y los que ya ocurrieron pero nadie avisó (IBNR)

Cuando ocurre un siniestro nace una deuda, aunque todavía no se sepa cuánto. Seguros Ejemplo la separa en dos:

- **Avisados y pendientes** (*reported but not settled*, RBNS). Hay un expediente, un número y una **reserva del caso** (*case reserve*): lo que el ajustador cree que costará. La de Florencia empezó en 1 500 (un costo medio automático), subió con el presupuesto del taller (2 350) y con un daño oculto (2 980) y terminó en la factura de 2 870. Cómo se mueve está en [Siniestros](https://aaramirez.github.io/seguros/07-siniestros.html).
- **Ocurridos y no avisados** (**IBNR**, *Incurred But Not Reported*). El choque de anoche que se avisará el lunes, la cirugía que la clínica facturará en dos meses, la demanda por un daño a terceros que llega años después. No hay expediente, pero la deuda existe. Se estima con la experiencia del pasado.

Del total de 160 millones de siniestros pendientes, Marisela estima que **45** son IBNR. Los otros 115 tienen expediente.

*Diagrama: **La vida de un siniestro y las dos reservas.** La línea de tiempo corre hacia la derecha: ocurre, se avisa, se ajusta y se paga. Antes del aviso, la deuda vive en la reserva IBNR; entre el aviso y el pago, en la reserva del caso. Abajo, los 160 millones de Seguros Ejemplo repartidos entre ambas.* ([ver el diagrama](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html#11-diagrama-3))

El tiempo entre ocurrir y avisar, y entre avisar y pagar, depende del ramo. En autos, un golpe se conoce en días y se paga en semanas; en responsabilidad civil o en salud complementaria, pueden pasar meses o años. Cuanto más largo el ramo, más pesa la estimación y menos pesan los expedientes. La reserva no es un depósito aparte en el banco con el nombre de cada siniestro: es una estimación contable de cuánto se debe, que la respaldan las inversiones de toda la compañía.

Si la estimación se queda corta, el costo aparece después como una pérdida de un año que ya se había cerrado. Si se pasa, la compañía esconde ganancia. Por eso el supervisor y los auditores la revisan, y por eso lo firma un actuario.

## Reservas de vida: la promesa que crece con los años

En un seguro de vida temporal con **prima nivelada** (*level premium*, la misma cuota todos los años) pasa algo curioso: el riesgo de morir sube con la edad, pero la cuota no. Al principio la persona paga más de lo que cuesta protegerla ese año; más adelante, menos. La aseguradora guarda el excedente de los primeros años para pagar el faltante de los últimos. Eso es la **reserva matemática** (*mathematical reserve*).

*Diagrama: **Por qué la reserva de vida crece.** La línea horizontal es la prima que se cobra cada año; la curva, lo que cuesta el riesgo de ese año, que sube con la edad. Mientras la prima está por encima de la curva, sobra dinero que se guarda (relleno de la izquierda); cuando la curva la cruza, se usa lo guardado.* ([ver el diagrama](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html#11-diagrama-4))

Florencia contrató el 18 de marzo de 2028 un seguro de vida temporal de 80 000 a 20 años, por 168,00 al año. Su reserva es pequeña el primer año y crece mientras la póliza avanza. Lo que la aseguradora debe, visto desde el lado de la póliza, es el valor de lo que espera pagar menos lo que espera cobrar todavía.

En un seguro con ahorro o en una renta, la reserva es aún más grande, porque incluye el ahorro acumulado. Por eso vida concentra **380 de los 640 millones**: son promesas de diez, veinte o treinta años. Además, dependen de supuestos que envejecen despacio, como cuánto vivirá la gente, cuántos dejarán de pagar y qué rendirán las inversiones.

## Cómo se estiman, en una idea: el pasado dice cómo se desarrollan los siniestros

Los siniestros de un año no se conocen de golpe: se van pagando. Los actuarios ordenan los pagos en una tabla llamada **triángulo de desarrollo** (*loss development triangle*): cada fila es un año en que ocurrieron los siniestros y cada columna, cuántos años han pasado desde entonces. Los años viejos tienen la fila completa; el último, solo el primer dato. De ahí sale la forma de triángulo.

*Diagrama: **El triángulo de desarrollo, en miles de dólares (cifras simuladas).** Las casillas pintadas son pagos acumulados que ya ocurrieron; las punteadas están por llenar. Se mira cuánto creció la fila de un año viejo de una columna a la siguiente y se supone que los años nuevos se comportarán parecido.* ([ver el diagrama](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html#11-diagrama-5))

La idea es esa: si los siniestros de 2025 crecieron cierta proporción entre su primer y su segundo año, los de 2027 harán algo parecido. El método más usado con esta idea se llama **chain ladder** (la «escalera encadenada»). Tiene límites que conviene conocer: se equivoca si cambia algo de fondo (el costo de los repuestos, una ley nueva, un equipo de siniestros que paga más rápido). Los triángulos, los errores de estimación y los métodos alternativos se practican en [Ciencia de datos actuariales](https://aaramirez.github.io/actuaria/temario.html).

## Las inversiones que respaldan las reservas: bonos, plazos y el calce

La aseguradora no deja el dinero quieto. Lo invierte y la ganancia de esas inversiones ayuda a pagar siniestros y a dar utilidad. Seguros Ejemplo tiene **600 millones invertidos** (bonos 480, depósitos a plazo 60, acciones e inmuebles 60) que rinden 4,5 % al año, **27 millones**. Compara con el resultado técnico del año, 3,6: la mayor parte de la utilidad llega por las inversiones.

Invierte sobre todo en bonos porque prometen fechas y montos, como los pasivos. Además, los supervisores suelen limitar en qué puede invertir una aseguradora y cuánto en cada cosa, para que una caída de la bolsa no deje sin dinero a los asegurados.

La clave es el **calce de activos y pasivos** (*asset-liability matching*, ALM): que el dinero vuelva cuando haya que pagarlo. Se mide, entre otras cosas, con la **duración** (*duration*), que dice a cuántos años en promedio están los flujos y, con ello, cuánto cambia su valor si cambian las tasas de interés. Las reservas de vida son largas; las de autos, cortas.

Si un activo y un pasivo tienen la misma duración, un cambio de tasas mueve a ambos de forma parecida. Si no, uno se mueve más que el otro y la diferencia la absorbe el patrimonio. Es lo que el laboratorio te deja descubrir.

> **Laboratorio interactivo: Calce: elige plazos e invierte las reservas**
>
> Decide a cuántos años invertir el dinero que respalda las reservas de vida y las de daños. Luego mueve las tasas de interés y mira qué pasa con el patrimonio.
>
> Modelo simulado: 380 millones de reservas de vida con duración 10 años y 260 de daños (prima no devengada y siniestros pendientes) con duración 1,5; las respaldan 380 para vida y 260 para daños (220 invertidos más 40 de efectivo). Todo se valora a una tasa de partida de 4,5 %, y cada bloque como un único pago en el año de su duración. El patrimonio de partida es 180. Es la mirada de valor económico; la contable puede mostrar otra cosa.
>
> Se usa en la página: https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html#11-lab-2

## De qué sistemas salen los datos de reservas

La reserva no la calcula un solo programa. Junta datos de varios:

- El ***core*** de pólizas (ver [El core de seguros](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html)) dice qué pólizas hay, con qué prima, vigencia y coberturas. De ahí sale la prima no devengada.
- El sistema de **siniestros** tiene cada expediente, sus reservas de caso y sus pagos.
- El sistema de **reaseguro** dice qué parte de cada siniestro y cada prima cede la compañía.
- El **almacén de datos** (*data warehouse*) guarda las fotos de cada cierre y arma los triángulos.
- El **motor actuarial** (modelos en programas especializados, hojas de cálculo o código) estima IBNR y reservas de vida.
- La **contabilidad** anota el resultado en el libro mayor.

*Diagrama: **Del dato al balance en un cierre.** Se lee de arriba abajo. ① Core, siniestros y reaseguro entregan datos a la fecha de corte. ② El almacén los junta y arma triángulos y listas. ③ El motor actuarial estima. ④ Contabilidad registra el asiento de reservas. A la derecha, el cuadre: los totales tienen que coincidir en cada salto.* ([ver el diagrama](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html#11-diagrama-6))

La mitad del trabajo es **cuadrar** (*reconciliation*): que los pagos del sistema de siniestros sean los mismos que salieron de tesorería y están en contabilidad, que las primas del triángulo sumen las del core, que ningún siniestro se cuente dos veces. Un pago registrado en contabilidad sin cerrar el expediente infla la reserva; un expediente cerrado sin pago la deja corta.

### Práctica (en la terminal): Cuadra un sistema de siniestros con contabilidad

Vas a escribir un programa pequeño que encuentra diferencias entre dos listas de pagos. Necesitas Python 3; crea un entorno virtual (no hay que instalar paquetes).

```
# Windows (PowerShell)
python -m venv cuadre
cuadre\Scripts\Activate.ps1

# macOS y Linux
python3 -m venv cuadre
source cuadre/bin/activate
```

Guarda este programa como `cuadre.py`:

```
siniestros = {"SIN-1": 2570, "SIN-2": 900, "SIN-3": 410, "SIN-4": 3000}
contabilidad = {"SIN-1": 2570, "SIN-2": 950, "SIN-3": 410, "SIN-5": 120}

total_s = sum(siniestros.values())
total_c = sum(contabilidad.values())
print("siniestros:", total_s, " contabilidad:", total_c, " diferencia:", total_s - total_c)
for numero in sorted(siniestros.keys() | contabilidad.keys()):
    s = siniestros.get(numero, 0)
    c = contabilidad.get(numero, 0)
    if s != c:
        print(f"{numero}: siniestros {s}, contabilidad {c}")
```

Ejecútalo:

```
python cuadre.py
```

1. Mira la diferencia total y la lista de casos.
2. Cambia la línea de contabilidad por `contabilidad = {"SIN-1": 2670, "SIN-2": 800, "SIN-3": 410, "SIN-4": 3000}` y vuelve a ejecutar: los totales coinciden, con dos errores que se compensan (+100 y −100).

**Qué observar:** con el paso 2 el total cuadra y sigue habiendo dos errores. Por eso se cuadra caso por caso, no solo por el total.

> **Un caso real.** Es frecuente que una aseguradora de la región vea crecer una reserva sin que aumenten los avisos y descubra que la causa está en una integración: un documento corregido que llega por segunda vez puede abrir un expediente nuevo en lugar de actualizar el anterior. Cada registro es válido por separado, así que los controles de formato no lo ven; se encuentra cuadrando por el número del documento de origen.

> **En la práctica.** Si trabajas en siniestros, la reserva que escribes en un expediente llega al balance y al supervisor: actualízala cuando cambia la información y no la dejes en el valor automático. Si trabajas en tecnología, guarda para cada cierre la fecha de corte, la versión de cada modelo y el conteo de registros por etapa, para poder reproducir la cifra un año después. Si trabajas en finanzas, pregunta siempre qué parte de una utilidad viene de haber liberado reservas de años anteriores.

La reserva a fondo, con sus demostraciones, está en tres sitios: [Teoría del riesgo, cap. 10](https://aaramirez.github.io/mate-teoria-del-riesgo/10-reservas-estocasticas.html) para los triángulos y su incertidumbre; [Matemática actuarial, cap. 10](https://aaramirez.github.io/mate-matematica-actuarial/10-reservas-matematicas.html) para las reservas de vida; y [Matemática del riesgo financiero, cap. 16](https://aaramirez.github.io/mate-riesgo-financiero/16-liquidez-y-balance.html) para brechas, duración y valor económico.

**Lo que te llevas:** una aseguradora no es dueña de la mayoría de su dinero: lo guarda para pagar, y su solidez depende de estimarlo bien e invertirlo con calce.

### Pruébate

- **¿Por qué la prima que Florencia ya pagó no es toda ganancia el día que la paga?**
  Respuesta: Porque cubre un año de riesgo. Mientras no pasen los días, la parte que falta es prima no devengada: una deuda de servicio que la aseguradora guarda como reserva.
- **¿Qué diferencia hay entre una reserva de caso y el IBNR?**
  Respuesta: La reserva de caso es de un siniestro avisado, con expediente; el IBNR es la estimación de los que ya ocurrieron y nadie ha avisado.
- **Seguros Ejemplo tiene 160 millones de siniestros pendientes y 45 de IBNR. ¿Cuánto tiene expediente?**
  Respuesta: 115 millones.
- **¿Por qué la reserva de un seguro de vida con cuota fija crece en los primeros años?**
  Respuesta: Porque la cuota supera el costo del riesgo de esos años y el excedente se guarda para cuando el costo supere la cuota.
- **¿Qué pasa con el patrimonio si las reservas son largas, las inversiones cortas y las tasas bajan?**
  Respuesta: El pasivo sube más que el activo y el patrimonio cae; además, al vencer las inversiones cortas se reinvierte a tasas menores.
- **¿Por qué una aseguradora que crece rápido puede mostrar malos números el primer año?**
  Respuesta: Porque paga comisiones y gastos al vender, mientras la prima se gana a lo largo del año.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué límites de inversión impone el supervisor de seguros de tu país a las aseguradoras?
   Pista: busca «inversiones admisibles reservas técnicas aseguradoras» y el nombre del país.
2. ¿Qué es la reserva de estabilización o de riesgos catastróficos y en qué países existe?
   Pista: busca «reserva catastrófica seguros».
3. ¿Qué método se conoce como Bornhuetter-Ferguson y cuándo se prefiere al chain ladder?
   Pista: busca «Bornhuetter Ferguson reservas».
4. ¿Qué es la convexidad de un bono y por qué acompaña a la duración?
   Pista: busca «convexidad de un bono».
5. ¿Qué pasó con las aseguradoras de vida de Japón cuando las tasas cayeron en los años noventa?
   Pista: busca «negative spread Japanese life insurers».

### Para saber más

- [IFRS Foundation: NIIF 17, contratos de seguro (inglés)](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-17-insurance-contracts/) · norma
- [IAIS: principios básicos de seguros (inglés)](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma
- [EIOPA: Solvencia II (inglés)](https://www.eiopa.europa.eu/browse/regulation-and-policy/solvency-ii_en) · norma
- [Ciencia de datos actuariales](https://aaramirez.github.io/actuaria/temario.html) · curso
