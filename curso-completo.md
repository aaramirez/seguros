# Cómo funciona una aseguradora

> Una aseguradora por dentro, contada para cualquier área: cómo gana dinero quien cobra hoy y paga mañana, los ramos de vida, salud, autos y patrimoniales, las áreas y el mapa de sistemas, el ciclo de la póliza y del siniestro, los canales, el reaseguro, las reservas, la solvencia e IFRS 17, la regulación, los datos, el fraude y las insurtech.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/seguros/

---

# Tabla de contenido

*Los 16 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/temario.html.

## Parte 1 · El negocio del seguro

Qué vende una aseguradora, cómo gana dinero, qué tipos de seguro existen y qué áreas y sistemas la sostienen.

### 01. Qué es el seguro y cómo gana dinero una aseguradora

Muchos pagan poco para que pocos reciban mucho: la mutualización, el ciclo invertido de cobrar antes y pagar después, y las dos fuentes de ganancia.

- La analogía de la vaquita del barrio: juntar dinero para el vecino al que le toque la mala suerte
- Mutualizar y la ley de los grandes números: por qué el azar de uno se vuelve predecible en mil
- El ciclo invertido: cobrar hoy, pagar mañana y lo que la aseguradora hace con el dinero mientras tanto
- De qué está hecha la prima: costo esperado de siniestros, gastos, comisiones, impuestos y utilidad
- Las dos ganancias: el resultado técnico y el financiero, y el índice combinado (*combined ratio*) que todo el mundo mira
- Selección adversa y riesgo moral: lo que el asegurado sabe y la aseguradora no
- Aseguradoras, reaseguradoras, mutuales, corredores y agentes: quién es quién en la industria
- La aseguradora ficticia del curso y su clienta
- La matemática a fondo: Probabilidad, cap. 13 «Sumas de muchas variables: ley de los grandes números y teorema central del límite»; Teoría del riesgo, cap. 3 «Principios de cálculo de primas»

**Laboratorios**

- Tu primera aseguradora: vende cien pólizas de auto, cobra la prima, lanza un año de choques al azar y mira si ganas o pierdes; luego vende diez mil y mira cuánto se estrecha el resultado
- Índice combinado: mueve siniestralidad, gastos, comisiones y tasa de interés de las inversiones, y mira cuándo una aseguradora pierde en lo técnico y aun así gana el año

**Lo que te llevas:** Una aseguradora gana si cobra el precio justo por cada riesgo y si invierte bien el dinero que guarda mientras llega el siniestro.

### 02. Los ramos: vida, salud, autos y patrimoniales

Lo que se asegura en cada ramo, cuánto dura la promesa, cómo se paga el siniestro y por qué cada uno parece una empresa distinta.

- Seguros de personas y seguros de daños: la vida no tiene precio de mercado y la casa sí
- Vida: temporal, vitalicio, con ahorro, rentas y el seguro de desgravamen del crédito
- Salud y accidentes personales: reembolso, red de prestadores, copagos y el gasto médico que sube cada año
- Autos: daños propios, responsabilidad civil, robo y asistencia en el camino; el seguro obligatorio
- Patrimoniales: hogar, incendio, terremoto, empresas, transporte, ingeniería y responsabilidad civil
- Individuales, colectivos y masivos: la póliza de una persona, la de una empresa y la que se vende con un crédito o una factura
- Ramos largos y ramos cortos: cuánto tarda un siniestro en conocerse y pagarse
- Fianzas, microseguros y seguros paramétricos en una sección

**Laboratorios**

- Arma la cobertura: elige un ramo, agrega coberturas, deducible y suma asegurada, y mira qué paga y qué no en cinco siniestros de ejemplo
- Ramo largo o corto: compara un año de pólizas de autos y uno de responsabilidad civil, y mira cuántos años tardan en avisarse y pagarse sus siniestros

**Lo que te llevas:** Cada ramo cambia el horizonte de la promesa: meses en autos, décadas en vida, y con él cambian el precio, la reserva y los sistemas.

### 03. La aseguradora por dentro: áreas y mapa de sistemas

Quién hace qué en una aseguradora y la arquitectura tecnológica de punta a punta: de la cotización en el portal al pago del siniestro y al asiento contable.

- Las áreas: técnica, actuarial, suscripción, comercial, siniestros, operaciones, finanzas, reaseguro, tecnología, riesgo y cumplimiento
- El mapa de sistemas en capas: canales, tarificación y suscripción, *core* de pólizas, facturación y cobranza, siniestros, reaseguro, contabilidad y datos
- La póliza como el dato que todos comparten, y el producto configurado una sola vez
- Lo que se construye, lo que se compra y lo que se terceriza (ejemplos del mercado como Guidewire, Duck Creek y Sapiens)
- Las conexiones hacia afuera: corredores, bancos, talleres, clínicas, reaseguradores, burós y el supervisor
- En línea y en lote: la cotización en milisegundos y el cierre del mes
- Las tres líneas de defensa: el negocio, riesgo y cumplimiento, y la auditoría interna
- La clienta del curso y el viaje de su póliza por los sistemas

**Laboratorios**

- Mapa de sistemas: haz clic en cada sistema y mira quién lo usa, qué datos recibe y a quién se los entrega; luego apaga uno y mira qué procesos se detienen
- Ocho momentos de la clienta: elige uno (cotizar, emitir, pagar la cuota, chocar, cambiar de auto, renovar…) y mira qué áreas y sistemas recorre y en qué orden

**Lo que te llevas:** Ningún proceso de seguros vive en un solo sistema: la póliza es el hilo que los une y cada área responde por un tramo.

## Parte 2 · La póliza y el siniestro

El ciclo completo de una póliza, de la cotización a la renovación, y los tres componentes tecnológicos que lo sostienen.

### 04. El ciclo de la póliza: de la cotización a la renovación

Cotizar, suscribir, emitir, cobrar, cambiar, renovar o cancelar: cada etapa, su dueño y lo que queda registrado.

- La póliza como contrato: tomador, asegurado, beneficiario, objeto, coberturas, suma asegurada, deducible y vigencia
- Las condiciones generales, las particulares y los anexos: qué dice cada papel
- Cotizar y suscribir: el precio y la decisión de aceptar el riesgo
- Emitir: el número de póliza, los documentos y el momento en que nace la cobertura
- Cobrar la prima: contado, en cuotas y la póliza que se suspende por falta de pago
- Endosos: cambiar el auto, la dirección o la suma asegurada a mitad de vigencia
- Renovar, no renovar o cancelar, y la devolución de prima no consumida
- Lo que ve la clienta, lo que ve el corredor y lo que ve la aseguradora en cada etapa

**Laboratorios**

- La póliza de la clienta: recorre su seguro de auto etapa por etapa y mira qué documento se genera, qué cambia en la póliza y qué sistema actúa en cada una
- Cambio a mitad de año: la clienta cambia de auto en el mes siete; mueve la fecha del cambio y la nueva prima, y mira el cobro o la devolución por prorrata

**Lo que te llevas:** Una póliza es un contrato vivo: cada cambio deja una versión nueva con su fecha, y el sistema tiene que saber qué decía la póliza cualquier día de su vida.

### 05. El *core* de seguros: el sistema que administra las pólizas

El sistema donde vive cada póliza: el producto configurable, la emisión, los endosos, las renovaciones y la cobranza de las primas.

- Qué hace el *core*: productos, pólizas, versiones, primas, documentos y la cartera vigente
- El sistema de administración de pólizas (PAS) y el de facturación y cobranza: dos piezas que van juntas
- El configurador: lanzar un producto nuevo sin programar
- Los procesos nocturnos: renovaciones del día, cuotas vencidas y pólizas que se anulan
- Cómo se conecta con los canales, con siniestros, con reaseguro y con contabilidad
- Sistemas heredados, migraciones de cartera y la modernización del *core*
- El *core* a fondo está en Core de seguros

**Laboratorios**

- Producto en el configurador: crea un seguro de hogar eligiendo coberturas, deducibles y reglas, y mira cómo queda la cotización y la póliza sin escribir código
- Noche del *core*: avanza un día y mira qué pólizas se renuevan, qué cuotas vencen y cuáles se anulan, en qué orden y qué avisos salen

**Lo que te llevas:** El *core* es la fuente de verdad de la póliza: los canales la piden, siniestros la consulta y contabilidad la registra.

### 06. Tarificación y suscripción: ponerle precio al riesgo y decidir si se acepta

Cuánto cobrar a cada cliente según su riesgo y a quién asegurar, cómo lo decide un motor en milisegundos y cuándo pasa a una persona.

- La analogía del prestamista que mira a quién le presta y a qué tasa
- Factores de riesgo: edad, zona, uso del auto, construcción de la casa, salud y siniestros previos
- La tarifa: la prima base y los factores que la suben o la bajan (la práctica, en Ciencia de datos actuariales)
- El motor de tarifas: responder una cotización en milisegundos para la web, el corredor y el comparador
- Las reglas de suscripción: aceptar, rechazar, pedir más datos o pasar a un suscriptor
- Datos externos: buró, registros de vehículos, mapas de riesgo y telemática
- Lo que la ley no deja usar y por qué el precio también se gobierna
- La tarifa y la suscripción a fondo están en Tarificación y suscripción
- La matemática a fondo: Teoría del riesgo, cap. 8 «Primas a priori: tarificación con modelos lineales generalizados»; Teoría del riesgo, cap. 9 «Teoría de la credibilidad y sistemas *bonus-malus*»

**Laboratorios**

- Cotiza a cinco conductores: cambia edad, zona, auto y siniestros previos, y mira cómo cada factor mueve la prima y cuál dispara una revisión manual
- Cuánto se automatiza: mueve los umbrales de las reglas de suscripción y mira qué parte de las solicitudes se emite sola, cuánto tarda el resto y cuánto riesgo malo se cuela

**Lo que te llevas:** Tarificar es cobrar a cada uno según su riesgo; suscribir es decidir a quién aceptar: los dos se escriben como reglas que un motor aplica igual a todos.

### 07. Siniestros: el momento de cumplir la promesa

Del aviso del choque al pago del taller: cómo se abre, se ajusta, se reserva y se paga un siniestro, y por qué ahí se juega la reputación de la aseguradora.

- El siniestro como «momento de la verdad»: lo único que el cliente recuerda de su seguro
- El aviso: teléfono, app, corredor o taller, y los datos mínimos para abrir el caso
- Cobertura y ajuste: ¿está cubierto?, ¿cuánto vale el daño?, el perito y el ajustador
- La reserva del caso: lo que se cree que costará, y por qué cambia en el camino
- Proveedores: talleres, grúas, clínicas y abogados, y el pago directo o por reembolso
- Recobros, salvamentos y la otra aseguradora
- Indicadores: tiempo de ciclo, costo medio, satisfacción y reclamos
- El siniestro a fondo está en Siniestros

**Laboratorios**

- El choque de la clienta: sigue su siniestro del aviso al pago, decide en cada paso (cubrir, ajustar, reservar, pagar al taller) y mira cuánto tarda y cuánto cuesta
- Reserva que se mueve: el presupuesto del taller cambia tres veces; mira cómo se ajusta la reserva del caso y qué pasa con el resultado del mes

**Lo que te llevas:** Un siniestro bien atendido vale más que cualquier campaña de ventas: se mide en días, en costo y en la confianza que deja.

## Parte 3 · Llegar al cliente

Por dónde se venden los seguros, quién cobra qué en el camino y cómo se atiende al asegurado durante toda la vigencia.

### 08. Canales y distribución: agentes, corredores, bancos y la venta digital

Pocos compran un seguro solos: el agente, el corredor, el banco, el comercio y la app que lo venden, y la comisión que los mueve.

- Por qué el seguro se vende y no se compra: la necesidad que nadie siente hasta que es tarde
- Agentes y corredores: a quién representa cada uno y qué hace por el cliente
- Bancaseguros: el seguro que viene con la hipoteca, el crédito o la tarjeta
- Afinidad y masivos: el seguro en la factura del teléfono, la tienda o la aerolínea
- Venta directa y digital: el portal, la app, el comparador y el seguro embebido (*embedded insurance*)
- Comisiones, sobrecomisiones y el costo de adquisición en la prima
- Conducta de mercado: vender lo que el cliente necesita y explicarlo bien
- Los canales a fondo están en Canales y distribución de seguros

**Laboratorios**

- Mezcla de canales: mueve cuánto vende cada canal y mira el costo de adquisición, la retención y la ganancia de la cartera
- La hipoteca de la clienta: sigue el seguro de hogar que le vende su banco, desde la oferta en la app del banco hasta la póliza en el *core* de la aseguradora, y mira quién cobra qué

**Lo que te llevas:** El canal decide el costo, la calidad de la venta y quién es dueño de la relación con el cliente.

### 09. Servicio al asegurado: atención, reclamos y retención

Lo que pasa entre la venta y el siniestro: consultas, cambios, quejas, el defensor del asegurado y la renovación que se gana o se pierde.

- El cliente que casi nunca escribe: por qué cada contacto cuenta el doble
- Autogestión: certificados, pagos y cambios en el portal y la app
- El centro de contacto, la mensajería y la asistencia de 24 horas (cómo funciona por dentro está en Cómo funciona un call center)
- Quejas, reclamos, el defensor del asegurado y los plazos que fija el supervisor
- Retención: por qué se va un cliente, la oferta de renovación y la persistencia en vida
- La vista única del cliente: todas sus pólizas, cuotas y siniestros en una pantalla
- Indicadores: tiempo de respuesta, resolución al primer contacto, satisfacción y tasa de renovación

**Laboratorios**

- Viaje de servicio: la clienta necesita un certificado, cambiar su cuenta de débito y reclamar un cobro; elige el canal para cada cosa y mira cuánto tarda y cuánto le cuesta a la aseguradora
- Quién se va: mueve el aumento de prima de renovación, los siniestros mal atendidos y los contactos sin resolver, y mira cuánta cartera se pierde al año

**Lo que te llevas:** Retener a un asegurado cuesta menos que conseguir uno nuevo, y se gana en cada contacto, no solo en el siniestro.

## Parte 4 · El dinero, el riesgo y las reglas

Qué parte del riesgo se cede, cuánto se guarda para lo que se debe, cuánto capital hace falta y quién vigila que la promesa se cumpla.

### 10. Reaseguro: el seguro de las aseguradoras

Cómo una aseguradora reparte su riesgo con otras más grandes para aguantar un terremoto o un siniestro gigante, y qué sistemas llevan esas cuentas.

- La analogía del que presta y le pide a un amigo que le comparta el riesgo
- Para qué sirve: aguantar catástrofes, suscribir riesgos grandes y estabilizar el resultado
- Proporcional: cuota parte y excedente; no proporcional: exceso de pérdida y por evento
- Facultativo y automático: el riesgo uno por uno y el contrato para toda la cartera
- El mercado: reaseguradores, corredores de reaseguro y las renovaciones del 1 de enero
- La operación: cesiones, cuentas técnicas, *bordereaux* y recobros al reasegurador
- El precio y la modelación de catástrofes en una línea (la práctica, en Ciencia de datos actuariales)
- La matemática a fondo: Teoría del riesgo, cap. 11 «El reaseguro: formas y primas»; Teoría del riesgo, cap. 17 «Modelos de catástrofes: curvas de excedencia, PML y bonos catastróficos»

**Laboratorios**

- Programa de reaseguro: elige cuota parte, retención y capas de exceso de pérdida, y mira cuánto paga cada reasegurador en un año normal y en uno con terremoto
- Cesión de una póliza: emite un seguro de incendio grande y mira cómo se reparte la prima y el riesgo entre la aseguradora y sus reaseguradores

**Lo que te llevas:** El reaseguro recorta los peores años a cambio de parte de la ganancia: la aseguradora se queda con el riesgo que puede aguantar.

### 11. Reservas e inversiones: el dinero que se guarda para pagar

La mayor parte del balance de una aseguradora es dinero que debe: las reservas técnicas, cómo se estiman a nivel de idea y dónde se invierten mientras tanto.

- El balance de una aseguradora: las reservas son su deuda con los asegurados
- Prima no devengada: la parte del año que todavía no se ha consumido
- Siniestros pendientes y los que ya ocurrieron pero nadie avisó (IBNR)
- Reservas de vida: la promesa que crece con los años
- Cómo se estiman, en una idea: el pasado dice cómo se desarrollan los siniestros (la práctica con triángulos, en Ciencia de datos actuariales)
- Las inversiones que respaldan las reservas: bonos, plazos y el calce de activos con pasivos
- De qué sistemas salen los datos de reservas y por qué cuadrarlos con contabilidad es la mitad del trabajo
- La matemática a fondo: Teoría del riesgo, cap. 10 «Reservas estocásticas: triángulos, *chain ladder*, Mack y *bootstrap*»; Matemática actuarial, cap. 10 «Reservas matemáticas»; Matemática del riesgo financiero, cap. 16 «Riesgo de liquidez y de tasa en el balance: brechas, duración y valor económico»

**Laboratorios**

- Prima devengada: emite pólizas en distintos meses y mira, mes a mes, qué parte de la prima ya se ganó y qué parte sigue siendo reserva
- Calce: elige en qué plazos invertir las reservas de vida y de autos, y mira qué pasa con la aseguradora si las tasas de interés suben o bajan

**Lo que te llevas:** Una aseguradora no es dueña de la mayoría de su dinero: lo guarda para pagar, y su solidez depende de estimarlo bien e invertirlo con calce.

### 12. Solvencia e IFRS 17: el capital para el año malo y la nueva forma de contar la ganancia

Cuánto capital debe tener una aseguradora para no quebrar en un año malo, y cómo la norma IFRS 17 cambió la forma de reportar sus resultados y sus sistemas.

- Capital: el colchón que paga cuando las reservas no alcanzan
- Del margen fijo al capital por riesgo: la idea de Solvencia II y de los modelos regionales que la siguen
- Los riesgos que suman capital: suscripción, mercado, crédito, operacional y catástrofe
- El índice de solvencia y lo que hace el supervisor cuando baja
- IFRS 17 a nivel de idea: la ganancia del contrato se reconoce a lo largo de su vida, no al vender
- El margen de servicio contractual (CSM) y la ganancia que se libera con el tiempo, sin fórmulas
- Por qué IFRS 17 obligó a rehacer los datos: contratos agrupados, flujos proyectados y un subledger nuevo
- La matemática a fondo: Teoría del riesgo, cap. 12 «La solvencia del asegurador y la retención óptima»; Teoría del riesgo, cap. 18 «Métodos de medición de riesgo: valor en riesgo y pérdida máxima»; Teoría del riesgo, cap. 20 «Agregación del capital de solvencia: módulos, correlaciones y diversificación»
- La matemática a fondo: Matemática actuarial, cap. 20 «La medición de contratos según NIIF 17 (IFRS 17): flujos de cumplimiento y margen de servicio contractual»

**Laboratorios**

- Índice de solvencia: mueve el tamaño de la cartera, el reaseguro y la mezcla de inversiones, y mira el capital requerido, el disponible y cuándo se enciende la alerta del supervisor
- Ganancia al vender o a lo largo del tiempo: emite un seguro de vida a diez años y compara la ganancia de cada año con la contabilidad anterior y con IFRS 17

**Lo que te llevas:** El capital es lo que separa una promesa creíble de una apuesta, e IFRS 17 obliga a contar la ganancia del seguro al ritmo en que se cumple.

### 13. Regulación y cumplimiento: quién vigila a las aseguradoras

Por qué el seguro es una industria supervisada, qué exige el supervisor y cómo cada regla termina en un proceso, un dato y un reporte.

- Por qué se regula: se cobra hoy por una promesa de mañana y el cliente no puede verificarla
- El supervisor de seguros y los principios básicos de la IAIS como referencia internacional
- Licencias, registro de productos y tarifas, y la autorización para operar cada ramo
- Conducta de mercado: transparencia, venta adecuada, plazos de pago y trato justo
- Prevención de lavado en seguros de vida y ahorro (a fondo en Prevención de lavado y sanciones)
- Reportes regulatorios: qué se envía, cada cuánto y de qué sistemas salen los datos
- Tecnología regulada: continuidad, proveedores críticos, nube, ciberseguridad y datos personales (a fondo en Protección de datos)

**Laboratorios**

- Del dato al reporte: sigue un indicador regulatorio desde la póliza en el *core* hasta el archivo que recibe el supervisor, y encuentra dónde se rompe
- ¿Cumple este producto?: revisa la ficha de un seguro nuevo contra una lista de requisitos de transparencia y venta, y mira qué falla y qué tendría que cambiar

**Lo que te llevas:** En seguros cada regla del supervisor termina en un dato que algún sistema tiene que producir, a tiempo y sin contradicciones.

## Parte 5 · Datos, fraude e innovación

Lo que una aseguradora aprende de sus datos, cómo se defiende del que engaña y qué cambiaron de verdad las insurtech.

### 14. Datos y analítica en una aseguradora

Las tablas que salen de los sistemas, los indicadores que todos miran y lo que se puede predecir: quién va a tener un siniestro, quién se va y quién compraría más.

- Los datos del seguro: pólizas, exposición, primas, siniestros y clientes
- Indicadores del negocio: primas emitidas y devengadas, siniestralidad, frecuencia, severidad, retención y persistencia
- El almacén de datos y el lago: fotografías de la cartera y la historia de cada póliza
- Analítica por área: comercial, suscripción, siniestros, finanzas y servicio
- Modelos que predicen: siniestro, abandono, venta cruzada y valor del cliente (los modelos por dentro están en Datos e IA)
- Calidad de datos: la póliza sin cliente, el siniestro sin póliza y el número que no cuadra con contabilidad
- IA generativa en seguros: leer documentos, resumir siniestros y asistir al suscriptor, con sus límites

**Laboratorios**

- Tablero de la cartera: filtra por ramo, canal y región y mira primas, siniestralidad y retención; luego siembra errores de datos y mira cuánto se desvían
- ¿Quién se va?: mueve el umbral de un modelo de abandono y mira a cuántos clientes llamarías, cuántos se habrían ido igual y cuántos retienes

**Lo que te llevas:** En seguros todo indicador se mide contra la exposición y solo vale si cuadra con contabilidad.

### 15. Fraude en seguros: del choque inventado a la red organizada

Los tipos de fraude, cómo se detectan con reglas, modelos y redes de relaciones, y el equilibrio entre frenar al que engaña y no maltratar al honesto.

- Oportunista y organizado: inflar un daño frente a montar choques en serie
- Fraude en la venta: datos falsos, preexistencias ocultas y pólizas compradas después del siniestro
- Fraude en el siniestro: el daño viejo, la factura inflada, el taller o la clínica cómplice
- Fraude interno y de canal: el empleado, el agente o el proveedor
- Cómo se detecta: reglas, puntajes, análisis de redes y unidades de investigación
- Bases compartidas entre aseguradoras y lo que permite la ley
- Falsos positivos: el costo de tratar como sospechoso a un cliente honesto (la plataforma de siniestros está en Siniestros)
- A fondo: Aprendizaje automático, cap. 13 «Grafos y redes para detectar fraude»

**Laboratorios**

- Red de fraude: mira cien siniestros conectados por teléfono, dirección, taller y testigos, y encuentra el grupo que choca siempre entre sí
- Umbral de sospecha: mueve el puntaje que manda un siniestro a investigación y mira fraudes detenidos, clientes honestos demorados y ahorro neto

**Lo que te llevas:** El fraude en seguros se esconde en las relaciones: se detecta conectando datos y se mide por lo que ahorra y por lo que molesta.

### 16. Insurtech: qué cambió y qué no

Las aseguradoras digitales, el seguro embebido, el pago por uso, los paramétricos y la IA: qué cambiaron en la industria y qué reglas del seguro siguen intactas.

- Qué es una insurtech: la aseguradora nueva, el proveedor de tecnología y el canal digital
- Aseguradoras digitales: ejemplos del mercado como Lemonade y Root, y lo que enseñan sus resultados
- Seguro embebido: la cobertura dentro de la compra del pasaje, el teléfono o el auto
- Pago por uso y telemática: el seguro que mide cómo manejas
- Seguros paramétricos: pagar cuando la lluvia o el sismo cruzan un umbral
- Plataformas en la nube, APIs y ecosistemas de socios
- Lo que no cambia: la siniestralidad, el capital y el supervisor
- La aseguradora del curso de punta a punta: el año de la clienta por todos los sistemas

**Laboratorios**

- Seguro paramétrico: fija el umbral de lluvia y el pago, lanza años simulados y mira cuándo paga sin pérdida real y cuándo hay pérdida sin pago
- Crecer o ganar: una insurtech duplica sus ventas cada año con prima baja; mueve la siniestralidad y el gasto de adquisición y mira cuánto capital consume antes de ganar
- El año de la clienta: recorre todos sus momentos del curso y mira cada sistema, área y regla que actuó

**Lo que te llevas:** La tecnología cambia cómo se vende, se cotiza y se paga un seguro; no cambia que la prima tiene que alcanzar para los siniestros.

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

---

# Los ramos: vida, salud, autos y patrimoniales

*Florencia tiene cuatro seguros y cada uno promete algo distinto, por distinto tiempo y de distinta manera. Este capítulo los recorre y muestra por qué una misma aseguradora parece cuatro empresas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/02-ramos-y-productos.html.

Domingo 19 de marzo de 2028. Florencia ordena su correo y junta lo que ha contratado desde enero: la póliza de su auto, la del apartamento que compró el 1 de marzo, el certificado del seguro de salud de Farmacias Ejemplo y, desde anoche, un seguro de vida que contrató en la app en cuatro minutos. Además, con la hipoteca viene un seguro de desgravamen.

Todos se llaman «seguro». Pero el del auto dura un año, el de vida veinte; el de salud paga a una clínica; el del hogar paga por un terremoto, y en el desgravamen el dinero no le llega a ella. En el lenguaje del sector, cada familia es un **ramo** (*line of business* o *LOB*, línea de negocio).

## Seguros de personas y seguros de daños: la vida no tiene precio de mercado y la casa sí

La primera gran división no es por producto, sino por qué se asegura:

- Los **seguros de personas** (*life and health insurance*) cubren la vida, la salud o la integridad de una persona.
- Los **seguros de daños** o **generales** (*non-life* o *property and casualty*, **P&C**, propiedad y responsabilidad) cubren cosas y el dinero que puedes tener que pagar a otros.

La diferencia de fondo: tu casa tiene un precio (lo que cuesta reconstruirla), así que el seguro de daños paga **lo que se perdió** y no más. A eso se le llama **principio de indemnización** (*indemnity principle*): el seguro repone, no enriquece. La vida no tiene precio de mercado, así que en los seguros de vida se acuerda de antemano una cifra, la **suma asegurada** (*sum insured*), que se paga completa si ocurre el hecho.

> **Imagínalo así.** Un seguro de daños es como el mecánico que repara lo que se rompió y te cobra lo que costó. Un seguro de vida es como un sobre sellado: se pactó antes cuánto lleva adentro, y si llega el momento se entrega entero, sin discutir cuánto valía la persona.

En Seguros Ejemplo, de cada 100 dólares de prima emitida en 2028, 35 son de autos, 25 de vida, 20 de salud y 20 de patrimoniales.

*Diagrama: **El árbol de ramos de Seguros Ejemplo.** Primero se separan personas y daños; debajo, los ramos con su prima emitida de 2028 en millones de dólares (simuladas, total 300).* ([ver el diagrama](https://aaramirez.github.io/seguros/02-ramos-y-productos.html#02-diagrama-1))

Esta división no es solo teórica. En muchos países las aseguradoras de vida y las generales necesitan licencias y capital separados, y eso se refleja en los sistemas: cada ramo suele tener sus propias reglas de producto, sus propias **reservas** (*reserves*, el dinero apartado para lo que se deberá pagar) y a veces su propio sistema de pólizas.

## Vida: temporal, vitalicio, con ahorro, rentas y el seguro de desgravamen del crédito

El seguro de vida es el de la promesa más larga. Los tipos principales:

- **Temporal** (*term life*): cubre un número de años. Si la persona muere en ese tiempo, se paga; si no, se termina. Es el más barato por dólar de cobertura. El de Florencia: **80 000** dólares a 20 años, **168,00 al año** (14,00 al mes), con su madre como **beneficiaria** (*beneficiary*, quien recibe el dinero).
- **Vitalicio** o de vida entera (*whole life*): cubre toda la vida, así que algún día se paga con certeza. Cuesta mucho más.
- **Con ahorro**: **dotal** (*endowment*), que paga a un plazo, o **vida universal** (*universal life*), permanente y flexible. Además de proteger, acumulan un fondo que la persona puede recibir en vida; la prima tiene una parte de riesgo y otra de ahorro.
- **Renta** (*annuity*): al revés del seguro de muerte. La aseguradora paga una cantidad cada mes mientras la persona viva. Protege del riesgo de **vivir demasiado** y quedarse sin dinero.
- **Desgravamen** (*credit life*): si el deudor muere, el seguro paga lo que falta del crédito. El de Florencia cuesta 0,035 % del saldo cada mes: sobre 105 000 de hipoteca, **36,75** el primer mes, y baja a medida que paga. El beneficiario es el banco.

*Diagrama: **Cuánto dura cada promesa de vida.** Cada fila es un producto sobre una línea de años. La barra marca cuándo hay cobertura; el círculo, cuándo se paga. En el desgravamen la barra se angosta porque la deuda baja.* ([ver el diagrama](https://aaramirez.github.io/seguros/02-ramos-y-productos.html#02-diagrama-2))

En el vitalicio, el ahorro y las rentas, la aseguradora guarda dinero durante décadas, así que las **reservas** y las inversiones pesan mucho más que en autos. Sus sistemas deben recordar condiciones pactadas hace veinte o cuarenta años, incluso de productos que ya no se venden. Por eso las aseguradoras de vida suelen arrastrar *cores* (sistemas centrales de pólizas) antiguos (lo verás en [El *core* de seguros](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html)).

Que el contrato de Florencia se apruebe en cuatro minutos depende de un cuestionario de salud y de un motor de reglas que acepta, rechaza o pide más datos. Lo detalla [Tarificación y suscripción](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html).

## Salud y accidentes personales: reembolso, red de prestadores, copagos y el gasto médico que sube cada año

El seguro de salud paga gastos médicos. A diferencia del de vida, se usa muchas veces al año. Funciona de dos maneras, que suelen convivir en la misma póliza:

- **Red de prestadores** (*provider network*): médicos y clínicas con convenio. El paciente paga su parte y la aseguradora paga directo al prestador.
- **Reembolso** (*reimbursement*): el paciente va donde quiere, paga y luego envía la factura para que le devuelvan una parte.

La parte que paga el asegurado toma tres formas: el **deducible** (lo que pone primero, cada año), el **coaseguro** (un porcentaje del resto) y el **copago** (*copayment*, una cantidad fija por visita).

El colectivo de Farmacias Ejemplo cubre hasta **50 000 dólares** por persona y año, con un deducible de 150 al año y un coaseguro de **10 % en la red** y **20 % por reembolso**. Si la primera cuenta del año de Florencia fuera una cirugía de 8 000 en la red, ella pagaría 150 de deducible más el 10 % de 7 850, es decir 935; la aseguradora, 7 065. La prima es de **95 dólares al mes** por persona titular; la empresa paga el 80 % y Florencia, 19.

*Diagrama: **Dos formas de pagar una consulta.** Arriba, en la red: la clínica pide la autorización, la paciente paga su parte y la aseguradora paga a la clínica. Abajo, por reembolso: la paciente paga todo y luego reclama con la factura.* ([ver el diagrama](https://aaramirez.github.io/seguros/02-ramos-y-productos.html#02-diagrama-3))

El problema de fondo es que el gasto médico sube cada año, más que el resto de los precios: nuevas tecnologías, tratamientos más largos, más consultas. Si la prima no sube al mismo ritmo, el ramo pierde. Por eso salud tiene equipos que revisan autorizaciones, negocian tarifas con la red y miran los datos de cada prestador.

Los **accidentes personales** (*personal accident*) son un seguro más simple: paga una suma si un accidente causa muerte o invalidez, o los gastos de curarse. A menudo se vende en paquete con otros seguros.

En los sistemas, salud es el ramo de los **muchos movimientos**: verificar cobertura en la puerta de la clínica, autorizar en minutos y procesar miles de facturas. Los prestadores suelen conectarse por un portal o por una interfaz de programación de aplicaciones (*API*, *application programming interface*) para pedir la autorización.

## Autos: daños propios, responsabilidad civil, robo y asistencia en el camino; el seguro obligatorio

Seguros Ejemplo ofrece en autos cuatro coberturas:

| Cobertura | Qué paga | Ejemplo |
|---|---|---|
| **Daños propios** (*own damage*) | Reparar tu auto por un choque u otro daño, menos el deducible | Te chocas contra un poste |
| **Daños a terceros** (*third-party property damage*) | Lo que causes a las cosas de otros, hasta un límite | Rayas el auto de otra persona |
| **Robo** (*theft*) | El auto o sus partes robadas | Desaparece del estacionamiento |
| **Lesiones** (*bodily injury*) | Gastos y daños por personas heridas | Atropellas a un peatón |

Las dos de terceros forman la **responsabilidad civil** (*third-party liability*): la obligación de pagar el daño que causas a otro. La **asistencia en el camino** (*roadside assistance*) no paga daños: manda una grúa o una batería, a veces desde una empresa externa.

Florencia contrató el paquete con **deducible de 300** en daños propios y **50 000** de responsabilidad civil.

*Diagrama: **Un choque y sus coberturas.** En el centro, tu auto. Cada flecha muestra quién resulta afectado y qué cobertura responde.* ([ver el diagrama](https://aaramirez.github.io/seguros/02-ramos-y-productos.html#02-diagrama-4))

En muchos países existe un **seguro obligatorio** de responsabilidad civil o de lesiones para circular (en Colombia y Perú se llama SOAT, Seguro Obligatorio de Accidentes de Tránsito): protege a las víctimas aunque el causante no tenga dinero. Los montos, las coberturas y quién puede venderlo los fija cada ley.

Autos es un ramo de **muchos siniestros y conocidos rápido**: el aviso llega por la app en minutos, el taller manda presupuesto y la factura se paga en semanas. Por eso es donde más automatización hay: fotos analizadas, talleres en red, pagos directos.

## Patrimoniales: hogar, incendio, terremoto, empresas, transporte, ingeniería y responsabilidad civil

Los **seguros patrimoniales** (*property and liability*) cubren bienes y obligaciones que no son de un auto:

| Producto | Qué cubre |
|---|---|
| **Hogar** | La estructura y el contenido de una vivienda |
| **Incendio** | Edificios y bienes por fuego y, según la póliza, otros riesgos |
| **Terremoto** | Daños por sismo; suele tener un deducible en porcentaje |
| **Empresas** (multirriesgo) | Bienes y **lucro cesante** (*business interruption*), lo que se deja de ganar mientras no se opera |
| **Transporte** (*marine* o *cargo*) | Mercancía en camino, por mar, aire o tierra |
| **Ingeniería** | Obras en construcción y montaje de maquinaria |
| **Responsabilidad civil** (*liability*) | Lo que una empresa o profesional debe pagar por daños a terceros |

El seguro de hogar de Florencia asegura el **edificio en 110 000** dólares (su valor de reconstrucción, no el precio de mercado ni el terreno) y el **contenido en 12 000**, contra incendio, terremoto y daños por agua, con un deducible de terremoto del 2 % de la suma asegurada del edificio. La prima es de **198,00 al año** (16,50 al mes, cobrada con la cuota de la hipoteca) y Banco Ejemplo es **beneficiario preferente**: si la casa se destruye, cobra primero lo que se le debe.

¿Qué pasa si se declara menos de lo que vale? Muchas pólizas aplican la **regla proporcional** (*average clause*): si aseguras la mitad, te pagan la mitad de cada daño, aunque sea pequeño. Se llama **infraseguro** (*underinsurance*).

Los patrimoniales tienen un riesgo que los demás casi no: la **catástrofe**. Un terremoto golpea miles de pólizas a la vez. Por eso Seguros Ejemplo compra reaseguro (ver [Reaseguro](https://aaramirez.github.io/seguros/10-reaseguro.html)) y sus sistemas guardan la ubicación de cada bien asegurado para calcular cuánto tiene expuesto en una zona.

Ahora arma tu propia cobertura y comprueba qué paga y qué no.

> **Laboratorio interactivo: Arma la cobertura: ramo, coberturas, deducible y suma**
>
> Elige un ramo, activa o quita coberturas, mueve deducible y suma asegurada, y mira qué paga y qué no en cinco siniestros de ejemplo. Las primas son ilustrativas y las reglas, las de este curso.
>
> Cada siniestro se calcula por separado, como si fuera el primero del año. Las primas son ilustrativas; con la configuración inicial coinciden con las pólizas de Florencia.
>
> Se usa en la página: https://aaramirez.github.io/seguros/02-ramos-y-productos.html#02-lab-1

### Práctica (en el navegador): Calcula una indemnización en una hoja de cálculo

En una hoja de cálculo (Google Sheets, LibreOffice Calc o Excel) aplica el deducible y la regla proporcional a un seguro de hogar con datos inventados.

1. En `A1` escribe el daño (15 000), en `B1` el valor de reconstrucción (110 000), en `C1` la suma asegurada (110 000) y en `D1` el deducible como porcentaje de la suma (2 %).
2. En `E1` escribe `=MAX(0; A1*MIN(1; C1/B1) - D1*C1)`. En Excel o Sheets en inglés usa comas en lugar de punto y coma.
3. Cambia `C1` a 55 000 y anota el resultado. Luego prueba con `C1` en 150 000.

**Qué observar:** con 110 000 la aseguradora paga 12 800 (15 000 menos 2 200 de deducible). Con la mitad de la suma paga 6 400: la regla proporcional recorta el daño y además el deducible baja porque se calcula sobre la suma. Con 150 000 nunca paga más que el daño (principio de indemnización) y en este caso paga incluso menos, 12 000, porque el deducible sube con la suma. Por eso la suma debe reflejar el valor de reconstrucción.

## Individuales, colectivos y masivos: la póliza de una persona, la de una empresa y la que se vende con un crédito o una factura

El mismo riesgo puede venderse de tres formas, y la forma cambia todo: quién firma, quién paga, qué datos hay de cada persona y cómo funciona el sistema.

|  | **Individual** | **Colectivo** (*group*) | **Masivo** (*mass-market*) |
|---|---|---|---|
| Quién firma | La persona (tomador) | La empresa o entidad | Quien vende el producto principal |
| Cómo se acepta | Se evalúa a la persona | Se evalúa al grupo | Casi sin preguntas |
| Qué recibe cada uno | Póliza | Certificado | Certificado breve o una línea en la factura |
| Ejemplo | El auto y la vida de Florencia | El salud de Farmacias Ejemplo | El desgravamen de un crédito |
| Sistema | Cada póliza, con su historia | Una póliza matriz con altas y bajas de personas cada mes | Archivos en lote de miles de registros |

El **tomador** (*policyholder*) es quien contrata; el **asegurado** (*insured*), la persona o cosa protegida; pueden no ser la misma. En el colectivo de salud, el tomador es Farmacias Ejemplo (firma Leticia Valdés, por intermedio de la corredora Ivonne Echeverría) y Florencia es una titular asegurada.

*Diagrama: **Tres formas de vender.** En cada columna, quién contrata, cómo se cobra y qué recibe la persona.* ([ver el diagrama](https://aaramirez.github.io/seguros/02-ramos-y-productos.html#02-diagrama-5))

Los colectivos y masivos son baratos de vender, pero hacen más difícil saber quién está cubierto. Una póliza colectiva mal actualizada puede seguir cobrando por alguien que ya no trabaja en la empresa. Por eso la conciliación entre las altas y bajas de la empresa y el sistema de la aseguradora es un proceso diario, casi siempre por archivo o por API.

## Ramos largos y ramos cortos: cuánto tarda un siniestro en conocerse y pagarse

No todos los siniestros se conocen el día en que ocurren. Pueden pasar años entre el hecho, el aviso y el último pago. Se distingue entre ramos de **cola corta** (*short tail*) y de **cola larga** (*long tail*). Antes de explicarlo, compáralos.

> **Laboratorio interactivo: Ramo corto o largo: cuánto tarda en avisarse y pagarse**
>
> Toma un año de pólizas de autos y otro de responsabilidad civil que costarán lo mismo al final. Avanza los años uno a uno y mira qué se sabe, qué se ha pagado y qué sigue guardado.
>
> Patrones simulados: los dos grupos costarán 100 dólares cuando todo termine. Cada barra muestra el estado al final de cada año ya transcurrido.
>
> Se usa en la página: https://aaramirez.github.io/seguros/02-ramos-y-productos.html#02-lab-2

Los siniestros que ya ocurrieron pero todavía no se han avisado se llaman **IBNR** (*incurred but not reported*, ocurridos y no reportados). La aseguradora los estima y guarda dinero para ellos, aunque aún no sepa quién reclamará. En autos casi no queda nada al cabo de un año; en responsabilidad civil queda mucho.

*Diagrama: **La cola de un siniestro.** Arriba, un choque: se avisa el mismo día y se paga en semanas. Abajo, un daño por un defecto de construcción: se descubre años después, se discute y se paga más tarde todavía.* ([ver el diagrama](https://aaramirez.github.io/seguros/02-ramos-y-productos.html#02-diagrama-6))

El tiempo de cola decide el capital y los datos. En autos, el precio se corrige en meses con lo que se ve. En cola larga, la aseguradora cobra hoy con una estimación que solo se confirmará dentro de muchos años, y sus sistemas deben conservar pólizas, avisos y pagos de ese lapso. En vida, la promesa se mide en décadas, pero el pago de una muerte se conoce pronto: la cola está en el contrato, no en el aviso.

### Práctica (en la terminal): Cuántos siniestros siguen sin avisar al cierre del año

Con Python (sin instalar librerías) simula 1 000 siniestros ocurridos a lo largo de un año y cuenta cuántos se habían avisado el 31 de diciembre. Guarda el texto como `colas.py`.

```
import random

random.seed(3)

def simula(ramo, retraso_medio_meses):
    total = 1000
    avisados = 0
    for _ in range(total):
        ocurre = random.uniform(0, 12)      # mes del año en que ocurre
        retraso = random.expovariate(1 / retraso_medio_meses)
        if ocurre + retraso <= 12:          # ya se avisó al cierre
            avisados += 1
    print(f"{ramo}: avisados {avisados}, sin avisar (IBNR) {total - avisados}")

simula("Autos", 0.2)
simula("Responsabilidad civil", 18)
```

```
# Windows
python colas.py

# macOS y Linux
python3 colas.py
```

1. Ejecútalo y compara las dos líneas.
2. Cambia el `18` por `36` y vuelve a ejecutarlo.

**Qué observar:** en autos casi todo se conoce al cierre del año; en responsabilidad civil queda la mayoría sin avisar y, con un retraso medio de 36 meses, aún más. Los retrasos aquí son inventados: la idea es que la forma del retraso, más que el monto, decide cuánto hay que estimar.

## Fianzas, microseguros y seguros paramétricos en una sección

Tres productos que se parecen a un seguro, o lo son de forma distinta:

- **Fianza** (*surety bond*): garantiza que alguien cumplirá una obligación (por ejemplo, que un contratista termine una obra). Son tres partes: quien debe cumplir, quien se beneficia y quien garantiza. A diferencia del seguro, si el garante paga, puede **recuperar** el dinero de quien incumplió.
- **Microseguro** (*microinsurance*): coberturas pequeñas, con primas bajas y pocas condiciones, pensadas para personas de bajos ingresos, a menudo cobradas junto a otro servicio. El reto es que los costos de vender y atender no superen la prima, así que dependen de canales baratos y de automatizar.
- **Seguro paramétrico** (*parametric insurance*): no mide el daño. Paga una cifra pactada cuando un **índice** cruza un umbral: la lluvia acumulada, la intensidad de un sismo. Paga rápido y sin peritos, pero puede pagar sin que haya daño o no pagar habiéndolo: es el **riesgo de base** (*basis risk*). Un ejemplo público es CCRIF (*Caribbean Catastrophe Risk Insurance Facility*, mecanismo de seguro contra catástrofes del Caribe), que desde 2007 da cobertura paramétrica por huracanes y sismos a gobiernos del Caribe; en 2014 sumó la lluvia excesiva y abrió la puerta a países de Centroamérica. Se profundiza en [Insurtech](https://aaramirez.github.io/seguros/16-insurtech.html).

Los principios se mantienen: hay prima, riesgo incierto y una promesa. Cambia cómo se decide cuánto pagar.

Aquí te llevas el mapa de los ramos; cómo se administra cada uno está en [Core de seguros](https://aaramirez.github.io/core-de-seguros/temario.html), y sus siniestros, en [Siniestros](https://aaramirez.github.io/siniestros/temario.html).

**Lo que te llevas:** cada ramo cambia el horizonte de la promesa: meses en autos, décadas en vida, y con él cambian el precio, la reserva y los sistemas.

> **Un caso real.** Una aseguradora mediana de la región lanzó un producto de hogar con suma asegurada igual al saldo de la hipoteca, porque era el dato que tenía el banco. Cuando hubo daños parciales, los clientes que habían pagado casi todo el crédito estaban muy infraasegurados y recibieron una fracción de lo que esperaban. Las quejas obligaron a pedir el valor de reconstrucción en el momento de la venta y a revisarlo en cada renovación.

> **En la práctica.** Si trabajas en ventas, explica qué **no** cubre la póliza antes que lo que sí. Si trabajas en atención, pregunta primero de qué ramo se trata: en autos la urgencia es la grúa; en salud, la autorización; en vida, los documentos del beneficiario. Si trabajas en tecnología, «la póliza» no es una sola estructura de datos: un colectivo tiene personas que entran y salen, y un vitalicio tiene reglas de hace décadas.

### Pruébate

- **¿Por qué el seguro del hogar no paga más que lo que cuesta reparar, aunque la suma asegurada sea mayor?**
  Respuesta: Porque los seguros de daños siguen el principio de indemnización: reponen la pérdida, no permiten ganar con ella.
- **Florencia paga una consulta en la red después de haber usado su deducible. ¿Qué parte le toca?**
  Respuesta: El coaseguro del 10 % (en reembolso sería 20 %).
- **¿Quién es el tomador en el colectivo de salud y quién la asegurada?**
  Respuesta: El tomador es Farmacias Ejemplo; Florencia es una titular asegurada.
- **¿Qué es el IBNR y en qué ramo es más grande?**
  Respuesta: Siniestros ocurridos y no avisados; es mayor en los de cola larga, como responsabilidad civil.
- **¿Por qué un paramétrico puede pagar aunque no haya daño?**
  Respuesta: Porque se activa por un índice (lluvia, sismo), no por medir la pérdida: es el riesgo de base.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué montos y coberturas exactas tiene el seguro obligatorio para circular en tu país?
   Pista: busca «seguro obligatorio vehicular» y el nombre de tu país.
2. ¿Qué puede decidir el titular de una vida universal sobre cuánto y cuándo aporta, y qué pasa si deja de aportar?
   Pista: busca «vida universal flexible».
3. ¿Qué es la clasificación de enfermedades CIE y por qué la usan las aseguradoras de salud?
   Pista: busca «CIE-11 OMS».
4. ¿Qué es un *bordereau* y quién se lo envía a quién en un seguro delegado o en el reaseguro?
   Pista: busca «bordereau insurance».

### Para saber más

- [IAIS: glosario de términos de seguros (inglés)](https://www.iais.org/glossary/) · referencia
- [Iniciativa de Acceso a los Seguros (A2ii) en CGAP: microseguros e inclusión (inglés)](https://www.cgap.org/topics/collections/access-to-insurance-initiative) · lectura
- [CCRIF: seguros paramétricos para países del Caribe y Centroamérica (inglés)](https://www.ccrif.org) · caso público
- [Banco Mundial: programa de financiamiento y seguros ante el riesgo de desastres (inglés)](https://www.worldbank.org/en/programs/disaster-risk-financing-and-insurance-program) · lectura
- [ACORD: estándares de datos del sector (inglés)](https://www.acord.org/standards-architecture/acord-data-standards) · estándar

---

# La aseguradora por dentro: áreas y mapa de sistemas

*Florencia pide un precio para su auto y, en menos de un segundo, se despiertan varios sistemas que ella nunca verá. Néstor Galván, arquitecto de Seguros Ejemplo, dibuja el mapa: quién hace qué, qué capas tiene la tecnología y por dónde viaja su póliza.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html.

Sábado 8 de enero de 2028, de noche. **Florencia Achával**, jefa de logística de Farmacias Ejemplo, abre el comparador **ComparaFácil**, escribe los datos de su sedán 2023 y pulsa «Comparar». Aparecen tres ofertas. La de **Seguros Ejemplo** dice **684,00 dólares** de prima neta al año; las otras, 712 y 745.

Para ella fue un formulario. Del lado de Seguros Ejemplo, en menos de 300 milisegundos, un sistema recibió la pregunta, otro calculó el precio, otro comprobó que el riesgo se puede aceptar y la respuesta volvió a la pantalla. Si acepta, habrá que emitir una póliza, cobrarla, atender un choque, cambiarla de auto y renovarla. Cada paso tiene un área responsable y un sistema donde queda escrito.

**Néstor Galván**, arquitecto de sistemas de Seguros Ejemplo, lo explica así a quien entra al equipo: «Aquí nadie tiene la historia completa en su pantalla. La tiene la póliza, repartida entre muchos sistemas. Si no sabes por dónde pasa, no sabes a quién llamar cuando algo falla».

> **Imagínalo así.** Una aseguradora se parece a un edificio de departamentos con un administrador que promete arreglar lo que se rompa. Alguien vende los departamentos, alguien fija cuánto pagar al mes, alguien guarda el dinero, alguien manda al plomero cuando hay una gotera y alguien revisa que las cuentas cuadren. Son oficios distintos que trabajan sobre el mismo departamento. Aquí el «departamento» es la póliza.

## Las áreas: quién hace qué

Seguros Ejemplo es una aseguradora mediana: **850 empleados**, unas **520 000 pólizas vigentes** y cerca de 900 000 asegurados (contando los colectivos). Vende vida, salud, autos y patrimoniales, y en 2028 emite unos **300 millones de dólares** en primas. Sus áreas se entienden mejor por la pregunta que responde cada una.

| Área | La pregunta que responde | En la historia de Florencia |
|---|---|---|
| **Técnica** | ¿Qué productos vendemos, con qué coberturas y condiciones? | Define el seguro de auto de cuatro coberturas |
| **Actuarial** (*actuarial*) | ¿Cuánto cuesta el riesgo y cuánto hay que guardar? | Su jefa, **Marisela Rengel**, fija la tarifa y las reservas |
| **Suscripción** (*underwriting*) | ¿Aceptamos este riesgo, y en qué condiciones? | Decide si el sedán de Florencia entra sin revisión |
| **Comercial** | ¿Por dónde llegan los clientes y quién los atiende? | ComparaFácil, corredores, **bancaseguros** (*bancassurance*), agentes y app |
| **Siniestros** (*claims*) | ¿Está cubierto y cuánto se paga? | El ajustador **Efraín Mujica** atiende su choque |
| **Operaciones** | ¿Se emitió, se cobró y se cambió lo que se prometió? | Emisión, **endosos** (*endorsements*, cambios a la póliza), cobranza y correcciones |
| **Finanzas** | ¿Dónde está el dinero y qué dicen los estados financieros? | Contabiliza primas, siniestros e inversiones |
| **Reaseguro** (*reinsurance*) | ¿Qué parte del riesgo cedemos a otra compañía? | Contrata con **Reaseguros Ejemplo** cada 1 de enero |
| **Tecnología** | ¿Cómo funcionan los sistemas y los datos? | El área de Néstor; el científico de datos **Tobías Olivares** trabaja con actuarial |
| **Riesgo** | ¿Qué puede salir mal y cuánto capital hace falta? | Vigila el índice de solvencia (150 % en 2028) |
| **Cumplimiento** (*compliance*) | ¿Respetamos la ley y las reglas propias? | **Begoña Almeida**, oficial de cumplimiento |

Además hay **auditoría interna**, legal, personas y otras áreas de apoyo. La suscripción y el precio se tratan a fondo en [Tarificación y suscripción](https://aaramirez.github.io/seguros/06-tarificacion-y-suscripcion.html), y el reaseguro en [su capítulo](https://aaramirez.github.io/seguros/10-reaseguro.html).

*Diagrama: **Las áreas alrededor de la póliza.** En el centro está la póliza. Arriba, quienes la diseñan y deciden; a la izquierda, quienes la venden y atienden; a la derecha, quienes la operan y pagan; abajo, quienes controlan. Todas trabajan sobre la misma póliza, con distintas pantallas.* ([ver el diagrama](https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html#03-diagrama-1))

## El mapa de sistemas en capas

Néstor dibuja la tecnología como un edificio de capas. Las de arriba reciben las órdenes, las del medio deciden y guardan, y las de abajo registran todo.

*Diagrama: **El mapa de Seguros Ejemplo.** De arriba abajo: **canales**, **integración**, **precio y riesgo**, el **núcleo** (pólizas, cobro, siniestros, reaseguro) y el **registro** (contabilidad y datos). Fuera del edificio quedan los comparadores, bancos, talleres, clínicas, reaseguradores, burós y el supervisor.* ([ver el diagrama](https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html#03-diagrama-2))

- **Canales** (*channels*): por donde entra cada orden. La web y la app, el **portal de corredores**, la conexión con bancos y el centro de contacto **Contacto Uno**, que atiende la línea 0800-555-0300.
- **Integración** (*integration layer*): traduce y reparte los mensajes. Usa **API** (*application programming interface*, interfaz de programación de aplicaciones: una «ventanilla» por la que un programa pide algo a otro) y archivos que se envían en bloque.
- **Motor de tarifas** (*rating engine*): calcula el precio a partir de los datos del riesgo. Responde al comparador en menos de **300 ms** y hace unas **35 000 cotizaciones por día**.
- **Reglas de suscripción** (*underwriting rules*): decide si el riesgo se acepta solo, se rechaza o pasa a una persona.
- **Core de pólizas** o **PAS** (*policy administration system*, sistema de administración de pólizas): el libro mayor de las pólizas. Guarda cada una, sus versiones, sus coberturas y sus documentos.
- **Facturación y cobranza** (*billing and collections*): arma las cuotas, las cobra y avisa cuando una no llega.
- **Siniestros** (*claims system*): registra el aviso, la **reserva** (el dinero apartado para pagarlo), los peritajes y los pagos.
- **Reaseguro**: calcula qué parte de cada prima y de cada siniestro corresponde al reasegurador.
- **Contabilidad** (*general ledger*, libro mayor) con un **subledger** (libro auxiliar) para **IFRS 17** (*International Financial Reporting Standard 17*, en español NIIF 17), la norma internacional que rige cómo se contabilizan los contratos de seguro y que Seguros Ejemplo aplica desde 2025.
- **Almacén de datos** (*data warehouse*): junta la historia de todo para reportes, tarifas y detección de fraude.

Seguros Ejemplo compró su PAS y su facturación a un proveedor del mercado en 2012 y migró la cartera en 2013. Desde entonces es el corazón del mapa: cada noche, de **22:00 a 02:00**, hace el trabajo pesado que no conviene hacer de día.

Con una regla se ahorran muchas discusiones: **cada dato tiene un solo dueño**. El estado de la póliza lo lleva el core; la cuota pagada o vencida, facturación; la reserva de un choque, siniestros. Los demás preguntan. Si dos sistemas guardaran el mismo número, tarde o temprano no coincidirían.

> **Laboratorio interactivo: El mapa de sistemas**
>
> Toca cada sistema para ver quién lo usa, qué datos recibe y a quién se los entrega. Luego pulsa «Apagar este sistema» y mira qué procesos se detienen y cuáles quedan a medias.
>
> Simulado y simplificado: cada proceso necesita los sistemas de su ruta.
>
> Se usa en la página: https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html#03-lab-1

## La póliza como dato compartido y el producto configurado una sola vez

La póliza es el dato que casi todos los sistemas necesitan. El portal la muestra, siniestros la consulta para saber si algo está cubierto, facturación la usa para cobrar, reaseguro para repartir y contabilidad para registrar. Por eso vive en un solo lugar y los demás la leen.

*Diagrama: **Un dato, muchos lectores.** La póliza `AU-2028-104733` está en el core. Cada flecha dice qué pregunta le hace cada sistema. Nadie guarda una copia «propia» de sus coberturas.* ([ver el diagrama](https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html#03-diagrama-3))

Para que la lean todos, primero hay que definirla. El **configurador de productos** (*product configurator*) es la herramienta donde el área técnica describe cada producto **una sola vez**: sus coberturas, sumas aseguradas, deducibles, reglas de aceptación, documentos y la tabla de precios. El **deducible** (*deductible*) es lo que el asegurado paga de su bolsillo antes de que la aseguradora pague el resto; en el auto de Florencia son 300 dólares en daños propios.

Si cada canal repitiera esas definiciones, el portal ofrecería una cobertura que siniestros no reconoce. Con un producto configurado una vez, un cambio de condiciones llega a todos los canales a la vez. Cómo se arma está en [El core de seguros](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html).

### Práctica (en la terminal): Una póliza, muchos lectores: mira lo que pasa con las copias

Vas a simular la póliza de Florencia en Python y a comparar dos diseños: un dato compartido y dos sistemas con su propia copia. Necesitas Python 3, sin instalar nada más.

1. Guarda este programa como `copias.py`.

```
core = {"poliza": "AU-2028-104733", "auto": "sedán 2023", "suma": 16000}

# Diseño A: siniestros pregunta al core cada vez
def siniestros_compartido():
    return core

# Diseño B: siniestros guardó una copia al emitir la póliza
copia_siniestros = dict(core)
def siniestros_con_copia():
    return copia_siniestros

# Martes 15-8-2028: Florencia cambia de auto
core.update(auto="SUV 2027", suma=24000)

print("Compartido:", siniestros_compartido()["auto"], siniestros_compartido()["suma"])
print("Con copia: ", siniestros_con_copia()["auto"], siniestros_con_copia()["suma"])
```

2. Ejecútalo.

```
# Windows
python copias.py

# macOS y Linux
python3 copias.py
```

3. Agrega una tercera copia para el portal del corredor y cambia la suma en el core otra vez.

**Qué observar:** la línea «Compartido» muestra el SUV y 24 000; la línea «Con copia» sigue en el sedán y 16 000. Un choque del SUV atendido con la copia pagaría con la suma equivocada. En la vida real las copias existen (por velocidad o por conexiones antiguas), pero se actualizan de forma controlada y se sabe cuál manda.

## Lo que se construye, lo que se compra y lo que se terceriza

Casi ninguna aseguradora escribe todo su software. Hay tres caminos:

| Opción | Qué significa | En Seguros Ejemplo | Ventaja y costo |
|---|---|---|---|
| **Construir** (*build*) | Lo escribe el equipo propio | La app, partes de la integración | A la medida, pero hay que mantenerlo |
| **Comprar** (*buy*) | Se licencia a un proveedor | El core y la facturación (2012) | Probado, pero con dependencia del proveedor |
| **Tercerizar** (*outsourcing*) | Otra empresa hace el trabajo | La atención con Contacto Uno; grúas y asistencia en el camino | Menos inversión, pero la responsabilidad sigue en la aseguradora |

En el mercado hay plataformas de core, facturación y siniestros para seguros; **Guidewire**, **Duck Creek** y **Sapiens** son ejemplos conocidos. El curso las nombra para que sepas de qué se habla en una reunión; no recomienda ninguna. La última fila de la tabla importa mucho: se puede contratar el trabajo, pero no la responsabilidad. Si la grúa no llega o el centro de contacto informa mal una cobertura, quien responde ante Florencia y ante la Superintendencia es la aseguradora.

## Las conexiones hacia afuera

Ninguna aseguradora trabaja sola. Cada conexión tiene un ritmo y un formato:

| Con quién | Para qué | Cómo suele conectarse |
|---|---|---|
| **Corredores** y agentes (Ivonne Echeverría) | Cotizar, emitir, consultar cartera y comisiones | Portal o API |
| **Comparadores** (ComparaFácil) | Recibir pedidos de precio | API, en milisegundos |
| **Bancos** (Banco Ejemplo) | Vender seguros con la hipoteca, cobrar primas | API y archivos diarios |
| **Talleres** (Autocentro La Recta) | Presupuestos, autorizaciones, facturas | Portal y archivos con fotos |
| **Clínicas** y prestadores de salud | Autorizar atenciones y liquidar gastos | Portal, API o lotes |
| **Reaseguradores** (Reaseguros Ejemplo) | Informar primas y siniestros cedidos | Archivos periódicos |
| **Burós** de crédito (*credit bureaus*) y otras fuentes | Comprobar identidad, historial de siniestros o datos del vehículo | API, según permita la ley |
| **Superintendencia de Seguros** | Reportes de solvencia, reservas y reclamos | Archivos en fechas fijas |

Para que dos empresas se entiendan, hay formatos comunes. **ACORD** (*Association for Cooperative Operations Research and Development*) es una organización que publica estándares de datos y formularios para la industria de seguros. Seguros Ejemplo los usa en algunas conexiones; en otras, cada socio define su propio archivo, y esa es una fuente habitual de errores.

## En línea y en lote

Los procesos corren de dos maneras. **En línea** (*real time*): alguien espera la respuesta. **En lote** (*batch*): se juntan muchos casos y se procesan de una vez, sin nadie esperando.

El comparador exige una respuesta en menos de 300 ms. Treinta y cinco mil cotizaciones al día son, en promedio, 0,4 por segundo, pero nadie cotiza en un flujo parejo: llegan en picos, y el motor tiene que aguantar el pico, no el promedio. En cambio, las renovaciones se hacen de noche, unas **1 400 pólizas por día**, sin prisa por el segundo exacto. El **cierre del mes** (*month-end close*) es un lote mayor: se calculan reservas, se reparten primas y siniestros con el reaseguro, se generan asientos y se preparan los reportes.

*Diagrama: **Un día y un fin de mes.** Arriba, durante el día, las respuestas en línea (cotizar, avisar un choque). Abajo, de 22:00 a 02:00, el lote nocturno del core: renovaciones, cuotas vencidas y archivos a terceros. A fin de mes, el cierre contable se monta sobre esos lotes.* ([ver el diagrama](https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html#03-diagrama-4))

### Práctica (en la terminal): Mide cuánto tarda una respuesta en línea

Con `curl` (viene con Windows 10 y superiores, macOS y la mayoría de Linux) vas a medir el tiempo total de una petición a una página pública de prueba.

```
# Windows (PowerShell o CMD)
curl.exe -s -o NUL -w "%{time_total}\n" https://example.com

# macOS y Linux
curl -s -o /dev/null -w "%{time_total}\n" https://example.com
```

1. Ejecútalo cinco veces y anota los segundos.
2. Compara con 0,300 segundos, el presupuesto del motor de tarifas.

**Qué observar:** los números cambian de un intento a otro, y el primero puede tardar más porque el nombre aún no está en la caché de DNS (*Domain Name System*, el sistema de nombres de dominio); en todos se abre una conexión nueva. Un motor de tarifas tiene que gastar en la red, en consultar datos y en calcular, todo dentro de esos 300 ms. Por eso el cálculo del precio no puede depender de procesos lentos como un lote o una consulta a un sistema antiguo.

## Las tres líneas de defensa

Para que una aseguradora no se equivoque en lo grande, el control se organiza en capas. El modelo de las **tres líneas** (*three lines model*), que publica el Instituto de Auditores Internos (IIA, *Institute of Internal Auditors*) y actualizó en 2020, las describe así:

*Diagrama: **Las tres líneas.** La primera línea hace el trabajo y controla su propio riesgo; la segunda fija reglas y vigila; la tercera revisa de forma independiente y responde al directorio.* ([ver el diagrama](https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html#03-diagrama-5))

- **Primera línea, el negocio:** quien suscribe, cobra o paga controla su propio trabajo. Efraín no paga un siniestro sin verificar la cobertura.
- **Segunda línea, riesgo y cumplimiento:** ponen límites, revisan y avisan. Begoña comprueba que las listas de sanciones se revisen y que las comunicaciones al asegurado cumplan la norma; la función actuarial opina sobre las reservas.
- **Tercera línea, auditoría interna:** revisa de forma independiente que las otras dos funcionen e informa al directorio.

La IAIS (*International Association of Insurance Supervisors*, Asociación Internacional de Supervisores de Seguros), el organismo mundial de los supervisores, recoge estas ideas en sus principios básicos (*Insurance Core Principles*, ICP). La regulación se trata en [Regulación y cumplimiento](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html).

## La clienta del curso y el viaje de su póliza

Florencia tendrá cuatro pólizas en 2028: el auto, el hogar (con la hipoteca de Banco Ejemplo), la salud colectiva de Farmacias Ejemplo y una de vida contratada desde la app. Su auto es el hilo que sigue el curso.

*Diagrama: **Del precio a la póliza.** ① Florencia pide precio en ComparaFácil. ② El comparador pregunta al motor de tarifas. ③ El motor responde 684,00. ④ Ella acepta y el core emite la póliza. ⑤ Facturación arma 12 cuotas. ⑥ Contabilidad registra la prima. El resto de su año, en el laboratorio.* ([ver el diagrama](https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html#03-diagrama-6))

El laboratorio muestra ocho momentos de su año. En cada uno verás qué áreas y sistemas intervienen y en qué orden.

> **Laboratorio interactivo: Ocho momentos de Florencia**
>
> Elige un momento y avanza paso a paso: mira qué área actúa, en qué sistema y qué dato deja escrito. Compara cuántos sistemas toca cada momento.
>
> Simplificado: en la práctica hay más mensajes entre sistemas.
>
> Se usa en la página: https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html#03-lab-2

> **En la práctica.** Si atiendes a un asegurado y te dicen «ayer cambié de auto y la app no lo muestra», la pregunta útil es qué sistema es el dueño de ese dato y si la integración ya lo pasó al que estás mirando. Si trabajas en un proyecto, antes de crear un dato nuevo pregunta quién ya lo tiene. Y si algo falla de noche, mira qué lote corre entre las 22:00 y las 02:00.

**Lo que te llevas:** ningún proceso de seguros vive en un solo sistema. La póliza es el hilo que los une y cada área responde por un tramo. El [capítulo siguiente](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html) sigue ese hilo desde la cotización hasta la renovación.

### Pruébate

- **¿Qué sistema es el dueño del estado de la póliza y qué hacen los demás con él?**
  Respuesta: El core de pólizas (PAS). Los demás lo consultan; no deberían guardar una copia que mande.
- **¿Por qué el comparador necesita respuestas en línea y las renovaciones no?**
  Respuesta: En el comparador hay una persona esperando y la respuesta debe llegar en menos de 300 ms; las renovaciones se pueden hacer en lote de noche.
- **Si la aseguradora terceriza la atención, ¿quién responde por lo que diga el centro de contacto?**
  Respuesta: La aseguradora: se terceriza el trabajo, no la responsabilidad.
- **¿Qué hace la segunda línea de defensa?**
  Respuesta: Fija límites, vigila y avisa (riesgo y cumplimiento); la primera hace el trabajo y la tercera, auditoría, revisa de forma independiente.
- **¿Para qué sirve un configurador de productos?**
  Respuesta: Para definir una sola vez coberturas, deducibles, reglas, documentos y precios, y que todos los canales y sistemas usen lo mismo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un sistema heredado (*legacy*) y por qué migrar la cartera de una aseguradora lleva tanto tiempo?
   Pista: busca «migración de cartera core de seguros».
2. ¿Qué es una API REST y en qué se diferencia de enviar archivos por lotes?
   Pista: busca «API REST frente a procesamiento por lotes».
3. ¿Qué estándar de ACORD se usa para el reaseguro y qué formato tienen sus mensajes?
   Pista: busca «ACORD reinsurance standards».
4. ¿Qué autoridad supervisa a las aseguradoras en tu país y qué publica?
   Pista: busca «superintendencia de seguros» y el nombre de tu país.

### Para saber más

- [IIA: el modelo de las tres líneas (inglés)](https://www.theiia.org/en/content/position-papers/2020/the-iias-three-lines-model-an-update-of-the-three-lines-of-defense/) · documento
- [IAIS: principios básicos de seguros, ICP (inglés)](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma
- [ACORD: estándares de la industria (inglés)](https://www.acord.org/standards-architecture) · estándar
- [Fundación IFRS: NIIF 17, contratos de seguro (inglés)](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-17-insurance-contracts/) · norma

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

---

# El core de seguros: el sistema que administra las pólizas

*Domingo 14 de enero de 2029, 22:00. Mientras Florencia duerme, el sistema central de Seguros Ejemplo renueva su seguro de auto junto a unas 1 400 pólizas más. Este capítulo abre ese sistema: qué guarda, cómo se le enseñan productos nuevos, qué hace cada noche y por qué cuesta tanto cambiarlo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/05-el-core-de-seguros.html.

Domingo 14 de enero de 2029, 22:00. La póliza `AU-2028-104733` de Florencia termina esta medianoche. Un mes antes, Seguros Ejemplo le envió el aviso de renovación con la oferta para el año siguiente: 889,38 dólares de prima neta, con un 6 % más por el costo de los repuestos y un 8 % menos por la app de manejo que activó al cambiar de auto. Ella no objetó. Ahora empieza el proceso nocturno, y en las próximas horas la oferta se convierte en póliza vigente sin que nadie toque nada.

Néstor Galván, el arquitecto de sistemas de la compañía, mira la pantalla de control: «Si mañana choca, lo primero que hará el sistema de siniestros es preguntarle al *core* si tenía cobertura ese día. Esta noche se escribe la respuesta».

> **Imagínalo así.** El *core* es como el registro de la propiedad de la aseguradora. La web, el corredor, el centro de contacto y el sistema de siniestros pueden pedir una copia o solicitar un cambio, pero el asiento oficial está en un solo lugar. Si cada uno guardara su versión de la póliza, a la primera discusión habría cuatro respuestas distintas a la pregunta «¿estaba asegurado?».

## Qué hace el *core*: productos, pólizas, versiones, primas, documentos y la cartera vigente

El ***core* de seguros** (*insurance core system*) es el conjunto de sistemas donde nace, cambia y termina cada contrato. En Seguros Ejemplo guarda y gobierna seis cosas:

- **Productos:** las reglas de cada seguro que se vende (coberturas, límites, deducibles, quién puede contratarlo, cuánto cuesta).
- **Pólizas:** cada contrato concreto, con su **tomador** (*policyholder*, quien firma y paga), su asegurado, el bien asegurado y la vigencia. Son unas 520 000 vigentes.
- **Versiones:** cada cambio de la póliza, con la fecha desde la que rige.
- **Primas:** lo que el cliente debe, en cuántas cuotas y qué se ha cobrado.
- **Documentos:** la carátula, las condiciones, el certificado, la carta de renovación.
- **La cartera vigente** (*in-force book*): la lista de todo lo que está asegurado hoy, que alimenta reservas, reaseguro y reportes.

La idea que sostiene todo es que la póliza no se sobrescribe. Cuando Florencia cambió de auto el 15 de agosto de 2028, el *core* no borró el sedán para poner la SUV: cerró una versión y abrió otra. Así puede contestar dos preguntas distintas: qué dice la póliza hoy y qué decía el día del choque, el 9 de mayo de 2028.

*Diagrama: **Una póliza, tres versiones.** La barra de arriba es el tiempo. Cada versión rige desde su fecha efectiva hasta que la siguiente la reemplaza: la emisión con el sedán (684,00), el **endoso** (*endorsement*, un cambio a la póliza vigente) con la SUV (912,00) y la renovación (889,38). Un siniestro del 9 de mayo se evalúa contra la primera, aunque se pague en julio.* ([ver el diagrama](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html#05-diagrama-1))

Cada versión suele tener **dos fechas**: la **efectiva** (*effective date*), desde la que vale el cambio, y la de **registro** (*transaction date*), cuando se anotó en el sistema. Si un corredor avisa hoy que el cliente cambió de dirección hace diez días, las dos fechas difieren, y el sistema tiene que saber recalcular la prima de esos diez días. A esa forma de guardar la historia se la llama **modelo bitemporal** (*bitemporal model*). La práctica para programarlo está en el [capítulo 4](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html); la de aquí mira qué pasa cuando esa historia se pierde.

### Práctica (en la terminal): Una póliza en JSON y una migración que pierde la historia

Vas a guardar las tres versiones de la póliza de Florencia como **JSON** (*JavaScript Object Notation*, texto con pares «nombre: valor» que casi todo sistema sabe leer), preguntar qué decía un día y simular una migración mal hecha. Solo necesitas Python 3. Guarda este programa como `poliza.py`:

```
import json

POLIZA = json.loads('''{
 "numero": "AU-2028-104733",
 "versiones": [
  {"desde": "2028-01-15", "tipo": "emision", "auto": "sedan 2023", "prima_neta": 684.00},
  {"desde": "2028-08-15", "tipo": "endoso", "auto": "SUV 2027", "prima_neta": 912.00},
  {"desde": "2029-01-15", "tipo": "renovacion", "auto": "SUV 2027", "prima_neta": 889.38}
 ]
}''')

def vigente(poliza, fecha):
    validas = [v for v in poliza["versiones"] if v["desde"] <= fecha]
    if not validas:
        return "sin cobertura"
    v = validas[-1]
    return f"{v['auto']}, prima {v['prima_neta']:.2f} ({v['tipo']})"

# Migración descuidada: solo se copia la última versión al sistema nuevo
nueva = {"numero": POLIZA["numero"], "versiones": POLIZA["versiones"][-1:]}

for fecha in ["2028-05-09", "2028-09-01", "2029-02-01"]:
    print(fecha, "| viejo:", vigente(POLIZA, fecha), "| nuevo:", vigente(nueva, fecha))
```

Ejecútalo:

```
# Windows
python poliza.py

# macOS y Linux
python3 poliza.py
```

1. Mira qué responde cada sistema para el 9 de mayo de 2028, el día del choque.
2. Agrega al final una conciliación que compare, para los dos sistemas, el número de versiones y la suma de `prima_neta`.
3. Cambia `[-1:]` por `[:]` y vuelve a ejecutar.

**Qué observar:** para febrero de 2029 los dos coinciden, así que una revisión de la cartera «de hoy» daría la migración por buena. Para mayo de 2028 el sistema nuevo dice que no había cobertura, y el siniestro quedaría sin poder pagarse. Una conciliación también tiene que comparar la historia.

## El PAS y la facturación y cobranza: dos piezas que van juntas

La pieza que lleva las pólizas se llama **PAS** (*Policy Administration System*, sistema de administración de pólizas). La que lleva el dinero es la de **facturación y cobranza** (*billing and collections*). Suelen venderse como módulos de una misma familia, y Seguros Ejemplo compró las dos al mismo proveedor en 2012.

El PAS decide **cuánto** se debe: emite, endosa, renueva y cancela. Facturación decide **cómo y cuándo** se cobra: parte la prima en cuotas, envía el débito al banco, recibe la respuesta, reintenta y registra lo pendiente. En la póliza de auto de Florencia, la prima neta de 684,00 más el impuesto del 10 % suman 752,40, que facturación parte en 12 cuotas de 62,70 con débito automático en su cuenta de Banco Ejemplo.

Las dos piezas se hablan todo el tiempo. Cuando cambió de auto, el PAS calculó la diferencia por **prorrata** (*pro rata*, la parte proporcional al tiempo que queda): (912 − 684) × 153 ÷ 366 = 95,31, más 9,53 de impuesto. Facturación recibió 104,84 y los sumó a la cuota de septiembre, que ese mes fue de 167,54 (62,70 + 104,84). Y al revés: si facturación avisa que una cuota lleva demasiado tiempo sin pago, el PAS cambia el estado de la póliza a suspendida o anulada.

*Diagrama: **Dos piezas, una conversación.** El PAS (izquierda) manda a facturación cuánto se debe cada vez que la póliza nace o cambia. Facturación cobra con el banco y devuelve al PAS el resultado. Si el pago no llega, es el PAS quien cambia la póliza.* ([ver el diagrama](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html#05-diagrama-2))

## El configurador: lanzar un producto nuevo sin programar

Hasta hace algunos años, un producto nuevo podía implicar meses de programación. Los *core* actuales traen un **configurador de productos** (*product configurator*): el equipo técnico describe el seguro como una ficha (coberturas, deducibles disponibles, límites, tarifa, reglas de aceptación, documentos) y el sistema la lee y se comporta según ella. Guidewire, Duck Creek, Sapiens y Majesco son ejemplos del mercado que ofrecen herramientas de este tipo.

La analogía es un formulario que se arma con piezas, como un menú: el producto «hogar» se compone eligiendo coberturas de un catálogo, y cada cobertura trae su precio y sus condiciones. La misma definición sirve a todos los canales, así que la app del banco, el corredor y el centro de contacto cotizan y describen lo mismo.

El cuidado está en que un parámetro mal puesto afecta miles de pólizas de un golpe. Por eso cada cambio se prueba en un ambiente separado, lo aprueban dos personas y queda con fecha de vigencia: las pólizas emitidas con la versión 3 del producto se siguen rigiendo por la versión 3, aunque hoy se venda la 4.

*Diagrama: **Una ficha de producto, muchas pólizas.** A la izquierda, lo que define el producto hogar. En el centro, la ficha versionada. A la derecha, los canales que la usan y las pólizas que hereda cada versión.* ([ver el diagrama](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html#05-diagrama-3))

En el laboratorio armas tú un seguro de hogar y ves cómo quedan la cotización y la póliza, sin escribir código. Los valores de partida reproducen la póliza de hogar de Florencia (`HO-2028-022187`).

> **Laboratorio interactivo: Producto en el configurador: tu seguro de hogar**
>
> Activa coberturas, mueve las sumas aseguradas y los deducibles y prueba las reglas de aceptación. A la derecha del formulario verás la prima, la decisión y la ficha que el sistema guardaría. Las tasas son ilustrativas.
>
> Se usa en la página: https://aaramirez.github.io/seguros/05-el-core-de-seguros.html#05-lab-1

## Los procesos nocturnos: renovaciones del día, cuotas vencidas y pólizas que se anulan

El *core* atiende consultas todo el día, pero hay trabajos que necesitan mirar la cartera entera de una vez: los **procesos por lotes** (*batch*). En Seguros Ejemplo corren **de 22:00 a 02:00**, la **ventana** (*batch window*) en la que se renuevan unas **1 400 pólizas** por día. Si las 520 000 pólizas fueran anuales y vencieran repartidas por igual en 365 días, serían unas 1 425 diarias: el mismo orden.

Una noche típica sigue un orden fijo, porque cada paso necesita lo que dejó el anterior:

1. **Aplicar los pagos del día.** Lo que el banco confirmó como cobrado se marca como pagado.
2. **Aplicar endosos con fecha efectiva de hoy.**
3. **Renovar** las pólizas que vencen: nueva versión, nueva vigencia, nuevo plan de cuotas.
4. **Generar las cuotas** que vencen y enviar los débitos al banco.
5. **Revisar las vencidas:** avisar, suspender la cobertura y, pasado el plazo, **anular** la póliza.
6. **Generar documentos y avisos** (correo, mensaje, carta).
7. **Contabilizar** y **extraer datos** para siniestros, reaseguro y reportes.

*Diagrama: **La noche del *core*.** Los pasos corren de arriba abajo entre las 22:00 y las 02:00 (las horas intermedias son ilustrativas). La flecha indica dependencia: no se anula antes de aplicar los pagos, ni se manda un aviso de renovación antes de haber renovado.* ([ver el diagrama](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html#05-diagrama-4))

El orden importa más de lo que parece. Si el paso que anula corriera antes que el que aplica los pagos, un cliente que pagó esa tarde podría amanecer sin seguro. Y cada paso guarda **puntos de control** (*checkpoints*, marcas de hasta dónde llegó), para reanudar tras una falla sin cobrar dos veces. En Seguros Ejemplo las cuotas vencen el día 15 de cada mes. Si una no se paga, hay 15 días de gracia; desde el día 16 se suspende la cobertura y a los 60 días se anula la póliza: con la cuota del 15 de abril, la suspensión cae el 1 de mayo y la anulación el 14 de junio. Son parámetros del producto y dependen de la ley de cada país.

> **Laboratorio interactivo: La noche del core: avanza un día**
>
> Corre la noche, de una en una o de siete en siete, y mira qué pólizas se renuevan, qué cuotas vencen, cuáles se suspenden y cuáles se anulan. Marca la casilla para cambiar el orden de los pasos y compara quién resulta afectado.
>
> Cartera de juguete de ocho pólizas. Las cuotas vencen el 15; hay 15 días de gracia, desde el día 16 se suspende la cobertura y a los 60 se anula la póliza. Pasada la medianoche empieza el día siguiente.
>
> Se usa en la página: https://aaramirez.github.io/seguros/05-el-core-de-seguros.html#05-lab-2

Aquella noche del 14 de enero, el proceso llega a `AU-2028-104733`: crea la versión 3 con 889,38 de prima neta, arma el nuevo plan de cuotas (978,32 con impuesto, unas 81,53 al mes) y deja la póliza cubierta desde las 00:00 del 15 de enero.

## Cómo se conecta con los canales, con siniestros, con reaseguro y con contabilidad

El *core* casi nunca trabaja solo. Sus vecinos principales en Seguros Ejemplo son:

- **Canales** (web, app, corredores, el banco, ComparaFácil): le piden cotizaciones y emisiones por **API** (*Application Programming Interface*, interfaz de programación de aplicaciones: una puerta para que un programa pida cosas a otro).
- **Siniestros:** consulta la versión de la póliza vigente en la fecha del hecho, con sus coberturas y deducibles ([capítulo 7](https://aaramirez.github.io/seguros/07-siniestros.html)).
- **Reaseguro:** recibe las pólizas que entran en los contratos, como un incendio grande que se cede en parte a Reaseguros Ejemplo ([capítulo 10](https://aaramirez.github.io/seguros/10-reaseguro.html)).
- **Contabilidad:** recibe cada emisión, cobro y cancelación como asientos, y el **subledger** (libro auxiliar) de **IFRS 17** (*International Financial Reporting Standard 17*, en español NIIF 17: la norma de la contabilidad de seguros) agrupa los contratos a partir de esos datos ([capítulo 12](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html)).
- **Datos:** el almacén de datos toma una fotografía diaria de la cartera ([capítulo 14](https://aaramirez.github.io/seguros/14-datos-y-analitica.html)).

*Diagrama: **El *core* y sus vecinos.** Las flechas continuas son consultas en línea (respuesta en el momento); las punteadas, archivos o mensajes en lote que viajan cada noche.* ([ver el diagrama](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html#05-diagrama-5))

Para entenderse con el exterior (corredores, reaseguradores, otras aseguradoras) la industria tiene estándares de **ACORD** (*Association for Cooperative Operations Research and Development*, organización que publica estándares de datos y formularios de seguros). Ofrece formatos en XML y JSON para seguros de daños, de vida y de reaseguro; el detalle de sus documentos exige ser miembro.

### Práctica (en el navegador): Mira qué estándar ACORD corresponde a cada conexión

Abre la página pública de [ACORD Data Standards](https://www.acord.org/standards-architecture/acord-data-standards). No hace falta registrarse para leerla.

1. Lee los nombres de las familias de estándares.
2. Decide cuál usarías para: un corredor que envía una póliza de auto, una aseguradora de vida que intercambia datos, y el envío de cuentas a un reasegurador.
3. Busca la familia pensada para APIs y microservicios.

**Qué observar:** hay familias distintas por ramo (daños, vida, reaseguro) y una más reciente orientada a APIs. Un *core* que habla con diez socios suele tener un traductor entre su modelo interno y estos estándares, para no cambiar su base de datos cada vez que aparece un socio.

## Sistemas heredados, migraciones de cartera y la modernización del *core*

Un sistema **heredado** (*legacy*) es el que sigue funcionando y sosteniendo el negocio, aunque cueste cambiarlo y quede poca gente que lo entienda. El *core* de Seguros Ejemplo se compró en 2012 y la cartera se **migró** en 2013: hoy lleva más de quince años acumulando productos, parches e integraciones.

**Migrar** es mover los contratos vivos de un sistema a otro. No es copiar tablas: hay que traducir cada póliza al modelo nuevo, con su historia, sus cuotas pendientes y sus reglas. Las pólizas antiguas suelen traer campos vacíos, códigos que ya nadie explica y productos que se dejaron de vender pero que todavía tienen clientes. Por eso toda migración termina con una **conciliación** (*reconciliation*): el número de pólizas, la suma de primas, las sumas aseguradas y lo pendiente de cobro tienen que coincidir entre el sistema viejo y el nuevo.

Para modernizar hay tres caminos conocidos:

- **Reemplazo total** (*big bang*): un fin de semana se apaga el viejo. Rápido en teoría, muy riesgoso.
- **Por cartera o ramo:** primero hogar, después autos, con dos sistemas conviviendo un tiempo.
- **La higuera estranguladora** (*strangler fig*): lo nuevo crece alrededor del viejo y las peticiones se desvían función por función.

En el banco del curso hermano, el [capítulo del *core* bancario](https://aaramirez.github.io/banca/06-core-bancario.html) muestra el mismo problema con las cuentas. En seguros la dificultad añadida es que una póliza de vida puede durar décadas: a veces no se migra nada y el sistema viejo se queda administrando su **cartera cerrada** (*closed book*), la que ya no vende pólizas pero todavía promete pagos.

*Diagrama: **Modernizar por partes.** Una capa de enrutamiento recibe las peticiones de los canales y las manda al *core* viejo o al nuevo según el ramo y la función. Cada paso se puede revertir cambiando la ruta. El dibujo supone, como ejemplo, que hogar ya se migró.* ([ver el diagrama](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html#05-diagrama-6))

El *core* a fondo (el modelo de datos de la póliza, el motor de productos, los lotes y las migraciones con detalle) está en el curso [Core de seguros](https://aaramirez.github.io/core-de-seguros/temario.html); aquí te llevas qué hace, por qué es la fuente de verdad y qué pasa cada noche.

> **En la práctica.** Cuando alguien pregunte «¿estaba asegurado?», pregunta primero **qué fecha** importa y si hay un endoso registrado después del hecho. Y si vas a construir algo que usa datos de pólizas, consúltalos al *core* (o a una copia que se actualiza desde él) en vez de guardar tu propia versión.

> **Un caso real.** Una aseguradora mediana de la región tardó varios meses más de lo previsto en migrar su cartera de hogar porque miles de pólizas antiguas no tenían registrado el año de construcción, un dato que el producto nuevo exigía. La solución fue definir una regla explícita para esas pólizas, marcarlas como «dato pendiente» y completarlo en la siguiente renovación, en lugar de inventar un valor.

**Lo que te llevas:** el *core* es la fuente de verdad de la póliza: los canales la piden, siniestros la consulta y contabilidad la registra.

### Pruébate

- **¿Por qué el *core* guarda versiones en vez de sobrescribir la póliza?**
  Respuesta: Porque hay que saber qué decía el día de cualquier hecho, aunque la póliza haya cambiado después.
- **¿Qué diferencia hay entre el PAS y la facturación?**
  Respuesta: El PAS decide cuánto se debe y qué cubre la póliza; facturación cobra, reparte en cuotas y avisa lo que falta.
- **¿Por qué los pagos se aplican antes de anular?**
  Respuesta: Si no, una póliza pagada ese mismo día podría anularse por error.
- **Florencia paga 684,00 de prima neta. ¿Cuánto es la cuota mensual con impuesto del 10 %?**
  Respuesta: 684 × 1,10 = 752,40, y dividido en 12 son 62,70.
- **¿Qué se compara al terminar una migración?**
  Respuesta: El número de pólizas, la suma de primas, las sumas aseguradas y lo pendiente de cobro entre el sistema viejo y el nuevo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una base de datos y qué significa que una operación sea «atómica»?
   Pista: busca «propiedades ACID».
2. ¿Qué es el formato XML y en qué se diferencia del JSON?
   Pista: busca «XML vs JSON».
3. ¿Qué es un «ambiente de pruebas» y por qué se separa del de producción?
   Pista: busca «ambientes de despliegue de software».
4. ¿Qué es el plazo de gracia en un seguro según la ley de tu país?
   Pista: busca la ley de contrato de seguro de tu país.
5. ¿Por qué un año bisiesto tiene 366 días y cómo afecta un cálculo por día?
   Pista: busca «año bisiesto prorrata».

### Para saber más

- [ACORD: estándares de datos para seguros (inglés)](https://www.acord.org/standards-architecture/acord-data-standards) · referencia
- [Martin Fowler: la higuera estranguladora (inglés)](https://martinfowler.com/bliki/StranglerFigApplication.html) · lectura
- [openIDL: datos compartidos entre aseguradoras (inglés)](https://openidl.org/) · proyecto
- [Documentación de Python: el módulo json](https://docs.python.org/es/3/library/json.html) · referencia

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

---

# Servicio al asegurado: atención, reclamos y retención

*Lunes 12 de junio de 2028: Florencia necesita un certificado de su seguro de auto. Cuatro días después descubre que le cobraron dos veces la misma cuota. Este capítulo sigue lo que pasa entre la venta y el siniestro: la app, el teléfono de 24 horas, las quejas y la renovación.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html.

Lunes 12 de junio de 2028, 08:15. Farmacias Ejemplo le pide a Florencia Achával un certificado de su seguro, porque a veces usa su auto para visitar sucursales. Abre la app de Seguros Ejemplo, toca «Documentos» y, antes de terminar el café, tiene un PDF con su póliza `AU-2028-104733`, la vigencia y las coberturas. El martes por la noche cambia la cuenta de Banco Ejemplo de la que se cobra la cuota. El viernes 16 mira el extracto y ve **dos cargos de 62,70**.

Entre la venta y el siniestro casi no pasa nada, y justamente por eso cada vez que pasa algo cuenta. Este capítulo sigue esos tres momentos y la pregunta que todos se hacen al final del año: ¿renueva o se va?

*Diagrama: **La semana de servicio de Florencia.** De izquierda a derecha: el lunes 12 pide el certificado por la app y lo recibe solo; el martes 13 cambia su cuenta de débito; el jueves 15 se cobran dos cuotas; el viernes 16 llama al 0800-555-0300 y el miércoles 21 recibe la devolución. Las cajas de abajo dicen qué sistema actuó.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-1))

## El cliente que casi nunca escribe: por qué cada contacto cuenta el doble

Un banco ve a su cliente muchas veces al mes. Una aseguradora, casi nunca: se firma, se paga la cuota por débito y, con suerte, no vuelve a saber de ti hasta la renovación. Muchos asegurados no tienen un siniestro en todo el año.

De ahí sale una consecuencia incómoda. Si una persona tiene **dos contactos al año**, cada uno pesa la mitad de todo lo que sabe de ti. Una llamada con espera larga, un certificado que tarda tres días o un cobro mal explicado no se diluyen entre cien experiencias buenas: son la experiencia.

> **Imagínalo así.** El seguro es como el extintor del edificio: nadie piensa en él hasta que lo necesita. Pero si la única vez que lo descuelgas está sin presión, ya no confías en ninguno.

La atención tampoco es un gasto aparte del negocio. Llega antes que el siniestro, deja datos (qué preguntan, qué no entienden, qué falla) y decide buena parte de la renovación.

## Autogestión: certificados, pagos y cambios en el portal y la app

La **autogestión** (*self-service*) es que el cliente haga solo lo que antes pedía a una persona. No es poner más botones: es que la app tenga acceso, al instante, a la misma verdad que el agente. Tres cosas que Florencia puede hacer sin hablar con nadie:

- **Certificado** (*certificate of insurance*): un documento que prueba que hay una póliza vigente, con sus coberturas y fechas. La app lo genera desde los datos del **sistema de administración de pólizas** (PAS, *Policy Administration System*) con una plantilla y un código para verificarlo.
- **Pagos:** ver las cuotas, pagar una vencida o cambiar la cuenta de débito. Aquí el dato vive en el sistema de **facturación y cobranza** (*billing*).
- **Cambios:** actualizar el teléfono o el correo es simple; cambiar de auto es un endoso, con precio nuevo, como se vio en [el ciclo de la póliza](https://aaramirez.github.io/seguros/04-el-ciclo-de-la-poliza.html).

El detalle que separa un buen portal de uno malo es **qué se puede cambiar solo**. Cambiar la cuenta de cobro toca dinero, así que pide más comprobación que ver un certificado: por ejemplo, aprobar en la app con la huella. Es la misma regla de cualquier canal digital: **la comprobación sube con el riesgo**.

Por dentro, la app no escribe en las tablas del *core*. Llama a una **interfaz de programación** (API, *Application Programming Interface*) que valida el permiso, ejecuta la operación y deja un registro de quién hizo qué. El *core* antiguo de Seguros Ejemplo, del año 2012, procesa mucho en la noche, así que algunos cambios se ven «al instante» en la app, pero entran al sistema de cobranza más tarde. Ese desfase es el que causó el problema del jueves 15.

## El centro de contacto, la mensajería y la asistencia de 24 horas

Cuando la app no alcanza, queda la voz. Seguros Ejemplo tiene una línea, **0800-555-0300**, que no contesta su propio personal: la atiende **Contacto Uno**, un centro de contacto tercerizado, en la cola «Seguros Ejemplo — asistencia 24 h». Quien contesta no es un empleado de la aseguradora, pero para Florencia es Seguros Ejemplo.

En esa línea conviven dos cosas muy distintas:

| Lo que pide | Urgencia | Quién actúa después |
|---|---|---|
| Asistencia: grúa, cerrajero, médico a domicilio | minutos | el proveedor de asistencia, que se envía al lugar |
| Aviso de un siniestro | horas | el área de siniestros |
| Póliza, cuota, certificado, queja | días | atención y cobranza |

Por eso el menú de voz (el **IVR**, *Interactive Voice Response*) pregunta primero por la urgencia y manda la emergencia a una cola con prioridad. Cómo se reparten las llamadas, con habilidades y prioridades, está en [ACD y distribución de llamadas](https://aaramirez.github.io/call-center/05-acd-y-distribucion.html), y el camino completo de una llamada, en [La llamada de punta a punta](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html).

La mensajería (WhatsApp, chat web) sirve para preguntas que no corren prisa y que se pueden contestar con calma; el asistente automático responde lo simple y pasa el resto a una persona con el resumen. Cómo se unen los canales en una misma historia está en [Omnicanalidad](https://aaramirez.github.io/call-center/10-omnicanalidad.html).

*Diagrama: **La llamada del viernes 16.** Cuatro participantes: Florencia, el IVR de la línea 0800-555-0300, la agente de Contacto Uno y los sistemas de Seguros Ejemplo. ① Florencia llama. ② El IVR reconoce su número y pregunta si es una emergencia. ③ Entra a la cola de pagos. ④ La agente pide la ficha. ⑤ Los sistemas devuelven su póliza y los dos cargos de la cuota 6. ⑥ La agente abre un caso y ⑦ le da el número y el plazo.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-2))

El tercerizado solo sirve si ve lo mismo que la aseguradora. La agente necesita, en una pantalla, la identidad ya validada, las pólizas, las cuotas y los casos abiertos. Sin eso, Florencia cuenta su historia tres veces. Ese puente entre la central telefónica y la ficha se llama **CTI** (*Computer Telephony Integration*, integración de telefonía y computadora), y se ve en [CTI y ficha del cliente](https://aaramirez.github.io/call-center/06-cti-y-ficha-del-cliente.html).

> **Laboratorio interactivo: Viaje de servicio: tres trámites, seis canales**
>
> Florencia necesita un certificado, cambiar su cuenta de débito y reclamar un cobro duplicado. Elige el canal para cada cosa. Antes de calcular, apuesta cuál de los tres le costará más a la aseguradora y luego mira tiempos y costos, que son simulados.
>
> Costos y minutos simulados.
>
> Se usa en la página: https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-lab-1

## Quejas, reclamos, el defensor del asegurado y los plazos que fija el supervisor

Ojo con las palabras. Una **queja** o **reclamo** (*complaint*) es una expresión de disconformidad con el producto o el servicio. No es lo mismo que un **siniestro** (*claim*), el pedido de pago por algo asegurado, aunque en algunos países se les llame igual. La asociación internacional de supervisores de seguros, la **IAIS** (*International Association of Insurance Supervisors*), los distingue así en su principio básico de seguros (**ICP**, *Insurance Core Principle*) 19.11, sobre conducta, y pide que las aseguradoras los registren, respondan sin demoras injustificadas, informen al cliente y analicen las causas que se repiten.

Lo de Florencia es un reclamo. Así ocurrió, y vale la pena mirarlo porque es un problema de sistemas:

- **Lunes 12:** cobranza genera el archivo de cargos de las cuotas que vencen el 15 y lo manda a Banco Ejemplo, con la cuenta vieja.
- **Martes 13:** Florencia cambia la cuenta en la app. El sistema, al ver un mandato nuevo, genera otra vez el cargo pendiente, ahora con la cuenta nueva, **sin anular el que ya había enviado**.
- **Jueves 15:** el banco ejecuta los dos.

*Diagrama: **Cómo se cobra dos veces la misma cuota.** Tres participantes: la app, el sistema de cobranza y Banco Ejemplo. ① Cobranza envía el archivo con la cuota 6 y la cuenta vieja. ② La app registra la cuenta nueva. ③ Cobranza genera un segundo cargo de la cuota 6. ④ El banco debita los dos el 15. Abajo, la corrección: identificar cada cargo por póliza y número de cuota, y anular el anterior antes de emitir el nuevo.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-3))

La falla se evita con una **clave única** por cargo, póliza más número de cuota, y una operación que se pueda repetir sin efecto doble, lo que en sistemas se llama ser **idempotente** (*idempotent*). Con la corrección, el cambio de cuenta anula la instrucción anterior y, si ya no se puede anular, no emite otra: deja el cambio para la cuota siguiente.

El caso se resuelve el **miércoles 21 de junio**: la devolución de 62,70 vuelve a la cuenta nueva, con un mensaje que dice por qué pasó. Cumplir rápido y explicar la causa pesa más que la compensación.

### La escalera y los plazos

No todo termina en la primera respuesta. Cada país pone la suya. En el país ficticio de este curso, la **Superintendencia de Seguros** fija estos plazos (son inventados para el ejemplo): acuse de recibo en 2 días hábiles, respuesta en 15, y si el cliente no queda conforme puede ir al **defensor del asegurado** (*insurance ombudsman*), una instancia independiente de la aseguradora que responde en 30 días. Después quedan la Superintendencia y los tribunales. La IAIS pide que existan mecanismos independientes de resolución de disputas que sean simples, baratos y accesibles (ICP 19.11.9).

*Diagrama: **La escalera de una queja.** Cuatro peldaños, de abajo hacia arriba: atención (resuelve la mayoría), reclamo formal con número y plazo, defensor del asegurado, y Superintendencia o tribunales. Cada peldaño cuesta más que el anterior y tarda más; el costo de una queja bien resuelta abajo es una fracción de la que llega arriba. Los plazos son los del país ficticio del curso.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-4))

El sistema que sostiene esto es un gestor de casos: número único, categoría, fecha de ingreso, reloj de plazos con alerta, historia de cada respuesta y la causa raíz. Sin reloj, el plazo se incumple por olvido; sin causa raíz, el mismo error vuelve con otro nombre. El reporte de reclamos al supervisor sale de esa misma base, y se ve en [Regulación y cumplimiento](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html).

### Práctica (en el navegador): Las reglas de quejas en el documento de la IAIS

Abre el [documento de principios de la IAIS (ICPs y ComFrame, en inglés)](https://www.iais.org/uploads/2026/11/IAIS-ICPs-and-ComFrame-November-2026.pdf) en el navegador.

1. Con la búsqueda del visor (Ctrl+F o Cmd+F), escribe `19.11` y lee del 19.11.1 al 19.11.9.
2. Haz una tabla de dos columnas: lo que pide la IAIS y lo que ocurrió con el reclamo de Florencia (registro, respuesta, aviso al cliente, análisis de causa, instancia independiente).
3. Busca `19.9` (atender la póliza hasta que termine) y anota qué obliga a informar durante la vigencia.

**Qué observar:** la lista es de resultados, no de pantallas: no dice qué sistema usar, pero cada punto exige un dato guardado (cuándo entró, qué se respondió, por qué pasó). Si el documento tiene otra fecha cuando lo abras, los números de principio suelen ser los mismos; comprueba el texto.

## Retención: por qué se va un cliente, la oferta de renovación y la persistencia en vida

La **retención** (*retention*) es la parte de la cartera que sigue contigo; lo contrario es el **abandono** (*churn* o *lapse*). En autos, casi todo se decide una vez al año, en la renovación; en vida, cada mes que el cliente paga o deja de pagar.

La retención anual de Seguros Ejemplo cambia según por dónde entró el cliente, de 68 % en afinidad a 88 % con agentes propios, como se ve en [Canales y distribución](https://aaramirez.github.io/seguros/08-canales-y-distribucion.html). ¿Por qué se va alguien? Casi siempre por una mezcla de:

- **precio:** la prima de renovación sube y el comparador ofrece menos;
- **un siniestro mal atendido:** espera larga, pago menor de lo esperado y sin explicación;
- **contactos sin resolver:** la queja que nadie cerró o el cobro duplicado;
- **cambios de vida:** vendió el auto, se mudó o ya no puede pagar.

La oferta de renovación de Florencia llega para el lunes 15 de enero de 2029. Desde agosto, cuando cambió de auto, su prima neta anual es 912,00. Sube 6 % por el costo de los repuestos y baja 8 % por la app de manejo: 912,00 × 1,06 × 0,92 = **889,38**. Es un 2,5 % menos que lo que paga hoy, y como el choque del 9 de mayo no fue culpa suya, no pierde la bonificación. Con el impuesto son 978,32 al año, unas 81,53 al mes. El sistema de renovación envía el precio un mes antes, hacia el 15 de diciembre, por la app y el correo; si se renueva, la nueva vigencia va del 15 de enero de 2029 al 15 de enero de 2030 y la póliza conserva su número.

En vida se mira la **persistencia** (*persistency*): de las pólizas vendidas, cuántas siguen vigentes a los 13 meses, a los 25 y así. Si de 1 000 pólizas quedan 880 al mes 13, la persistencia es del 88 % (número simulado). Es crucial porque el costo de vender se paga al principio y se recupera con los años: una póliza que se anula pronto deja pérdida.

Un ejemplo hipotético: una aseguradora sube las primas de renovación de autos de forma pareja para compensar el costo de los repuestos, mide la retención total y ve que casi no cambia. Al separar por antigüedad y siniestros, los clientes sin siniestros y con varias pólizas se han ido más que los demás: son justamente los que mejor resultado dejan. La lección es medir la retención por grupo y no solo el promedio.

> **Laboratorio interactivo: Quién se va: precio, siniestros y contactos**
>
> Antes de mover los controles, apuesta qué pierde más clientes. Luego sube el precio, empeora la atención de siniestros o deja contactos sin resolver, y mira cuánta cartera se pierde al año en una cartera de autos de 140 000 pólizas. El modelo y sus pesos son simulados.
>
> Modelo simulado: abandono base 15 %; cada punto de alza suma 0,9 y cada punto de rebaja resta 0,3; el 20 % de las pólizas tiene un siniestro al año (mal atendido, suma 30 puntos a esa persona) y el 35 % hace un contacto (sin resolver, suma 18). 140 000 pólizas de auto de 750 dólares; reemplazar una cuesta 15 % de su prima.
>
> Se usa en la página: https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-lab-2

## La vista única del cliente: todas sus pólizas, cuotas y siniestros en una pantalla

Florencia tiene en Seguros Ejemplo cuatro pólizas propias: auto, hogar (el de su apartamento hipotecado), vida (80 000, por la app) y el colectivo de salud de Farmacias Ejemplo. A ellas se suma el desgravamen de la hipoteca, que está en el colectivo de deudores de Banco Ejemplo. Pueden estar en sistemas distintos, con números distintos y hasta con su nombre escrito de dos maneras. La **vista única del cliente** (*single customer view* o *360*) es la pantalla que los junta.

*Diagrama: **La vista única de Florencia.** Arriba, los sistemas donde nace cada dato: pólizas, cobranza, siniestros, casos y contactos. En el medio, un maestro de clientes (MDM) que sabe que todos esos registros son de la misma persona. Abajo, quien la consulta: la agente de Contacto Uno, la app, el corredor y el ajustador, cada uno con lo que puede ver.* ([ver el diagrama](https://aaramirez.github.io/seguros/09-servicio-al-asegurado.html#09-diagrama-5))

El corazón es un **maestro de datos del cliente** (MDM, *Master Data Management*): decide que «Florencia Achaval» sin tilde y «Florencia Achával» son la misma persona, y le da un identificador que los demás sistemas usan. Con él, la agente ve que el 16 de junio Florencia tiene un siniestro pagado al taller hace dos semanas (`SIN-2028-031542`) y un recobro a Seguros del Valle todavía pendiente: cuando se cobre, le devolverán su deducible de 300. Puede decírselo sin que ella pregunte.

No todos ven todo. Un corredor ve sus clientes; la agente, lo que necesita para atender; los datos de salud, solo quien tiene que verlos. Es una regla de **mínimo privilegio** y de protección de datos, que se estudia en [Cómo funciona la protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html). La historia de cada póliza se guarda además para los indicadores, como se ve en [Datos y analítica](https://aaramirez.github.io/seguros/14-datos-y-analitica.html).

## Indicadores: tiempo de respuesta, resolución al primer contacto, satisfacción y tasa de renovación

Los indicadores que miran en Seguros Ejemplo:

| Indicador | Qué mide |
|---|---|
| **Tiempo de respuesta** | cuánto pasa hasta la primera respuesta, o hasta cerrar el caso. *Trampa:* un promedio que esconde los casos que tardan semanas |
| **Resolución al primer contacto** (FCR, *First Contact Resolution*) | qué parte se resuelve sin que el cliente vuelva. *Trampa:* cerrar rápido y que reabra mañana |
| **Satisfacción** (CSAT, *Customer Satisfaction*) | la nota que pone el cliente después. *Trampa:* solo contesta quien está muy contento o muy molesto |
| **NPS** (*Net Promoter Score*, índice de promotores netos) | cuántos recomendarían, menos cuántos hablarían mal. *Trampa:* sirve de tendencia, no de diagnóstico |
| **Tasa de renovación** | pólizas renovadas sobre las que vencían. *Trampa:* mezclar canales y productos |

Todos se calculan desde datos: el caso, la llamada, la encuesta y la póliza. Cómo se miden en un centro de contacto está en [Métricas](https://aaramirez.github.io/call-center/11-metricas.html).

### Práctica (en la terminal): Resolución al primer contacto y tiempo de respuesta

Con Python calcula tres indicadores con diez contactos inventados. No necesita bibliotecas: crea un archivo `servicio.py` con este contenido.

```
contactos = [  # (cliente, motivo, minutos_hasta_respuesta, resuelto_al_primero)
    ("c1", "certificado", 2, True), ("c2", "cuota", 9, True),
    ("c3", "cuota", 45, False), ("c4", "certificado", 3, True),
    ("c5", "queja", 1440, False), ("c6", "cambio", 8, True),
    ("c7", "cuota", 12, True), ("c8", "queja", 2880, False),
    ("c9", "certificado", 2, True), ("c10", "cambio", 30, False),
]
n = len(contactos)
fcr = sum(c[3] for c in contactos) / n
tiempos = sorted(c[2] for c in contactos)
media = sum(tiempos) / n
mediana = (tiempos[n // 2 - 1] + tiempos[n // 2]) / 2
print(f"FCR {fcr:.0%}  media {media:.0f} min  mediana {mediana:.1f} min")
for m in sorted({c[1] for c in contactos}):
    g = [c for c in contactos if c[1] == m]
    print(m, f"{sum(c[3] for c in g) / len(g):.0%}")
```

```
# Windows
python servicio.py

# macOS y Linux
python3 servicio.py
```

1. Mira la media y la mediana.
2. Quita las dos quejas y vuelve a ejecutar.

**Qué observar:** la media (443 minutos) se dispara por dos quejas de días, pero la mediana (10,5 minutos) casi no las ve: sin ellas, la media cae a 14 minutos y la mediana apenas baja a 8,5. Un tablero con solo un promedio engaña en los dos sentidos.

**Lo que te llevas:** retener a un asegurado cuesta menos que conseguir uno nuevo, y se gana en cada contacto, no solo en el siniestro.

> **En la práctica.** Si trabajas en servicio, antes de cerrar un caso pregunta tres cosas: ¿el cliente sabe qué pasó?, ¿queda registrada la causa?, ¿la próxima persona que lo atienda lo verá? Y si tocas un proceso de cobro, comprueba qué pasa si el cliente cambia algo mientras el archivo ya viajó.

### Pruébate

- **¿Por qué un solo contacto pesa tanto en un seguro?**
  Respuesta: Porque el asegurado casi no habla con la aseguradora: con pocos contactos al año, cada uno es una gran parte de su experiencia.
- **¿Por qué cambiar la cuenta de débito pide más comprobación que bajar un certificado?**
  Respuesta: Porque toca dinero: alguien que suplante al cliente podría redirigir cobros, mientras que un certificado es información.
- **¿Qué causó el cobro doble de Florencia?**
  Respuesta: El cargo de la cuota ya se había enviado con la cuenta vieja y el cambio generó otro con la nueva sin anular el primero.
- **¿En qué se diferencian una queja y un siniestro?**
  Respuesta: La queja expresa disconformidad con el producto o el servicio; el siniestro pide el pago por un hecho asegurado.
- **¿Cuánto es la prima neta de renovación de Florencia y cómo se calcula?**
  Respuesta: 889,38: 912,00 por 1,06 (repuestos) por 0,92 (app de manejo).
- **¿Qué mide la persistencia en vida?**
  Respuesta: Qué parte de las pólizas vendidas sigue vigente a los 13 meses, 25 meses, etc.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un mandato de débito automático y quién puede revocarlo?
   Pista: busca «direct debit mandate» y la norma de pagos de tu país.
2. ¿Qué es una tasa de abandono «ajustada» por el número de clientes nuevos?
   Pista: busca cómo se calcula el churn con altas durante el periodo.
3. ¿Qué es el defensor del asegurado en tu país y qué decisiones suyas son obligatorias?
   Pista: busca la norma del supervisor de seguros sobre el defensor o el ombudsman.
4. ¿Cómo usa una API de pagos una clave de idempotencia y cuánto tiempo la recuerda?
   Pista: busca «idempotency key».

### Para saber más

- [Principios básicos de seguros de la IAIS (ICP, en inglés)](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma de referencia
- [La llamada de punta a punta, de Cómo funciona un call center](https://aaramirez.github.io/call-center/02-la-llamada-de-punta-a-punta.html) · lectura
- [Métricas del centro de contacto](https://aaramirez.github.io/call-center/11-metricas.html) · lectura
- [Omnicanalidad: chat, correo, WhatsApp y la misma historia](https://aaramirez.github.io/call-center/10-omnicanalidad.html) · lectura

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

---

# Solvencia e IFRS 17: el capital para el año malo y la nueva forma de contar la ganancia

*Las reservas cubren lo que la aseguradora espera pagar. El capital cubre lo que no espera. Este capítulo muestra cuánto capital hace falta, quién lo mide y por qué la norma IFRS 17 cambió cuándo se anota la ganancia de un seguro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html.

Enero de 2029. **Florencia** renueva su seguro de auto y, sin saberlo, confía en algo que no puede revisar: que Seguros Ejemplo seguirá teniendo dinero si en el año que empieza hay un terremoto, una caída de la bolsa y una temporada de choques peor de lo normal. En una sala de la compañía, **Marisela Rengel** presenta al comité de dirección dos cifras de cierre de 2028: el capital que el supervisor exige, **120 millones de dólares**, y el que la compañía tiene para cubrirlo, **180**.

> **Imagínalo así.** Las reservas son el dinero que apartas para las cuentas que ya sabes que vendrán: la luz, el agua, el arriendo del mes. El capital es el colchón para lo que no está en la lista: que se rompa la nevera el mismo mes en que pierdes el empleo. No se usa en un mes normal, pero sin él cualquier sorpresa te deja en la calle.

## Capital: el colchón que paga cuando las reservas no alcanzan

Una aseguradora puede perder dinero aunque haya calculado bien sus reservas, porque las reservas son una estimación **promedio**. El año puede ser peor: más choques, un huracán, tasas que caen, un reasegurador que quiebra. Lo que absorbe esa diferencia es el **capital** (*capital*): recursos propios que no están comprometidos con nadie.

*Diagrama: **Reservas y capital sobre la distribución de lo que puede costar un año.** La curva dice qué tan probable es cada costo total. Las reservas cubren la zona del costo esperado; el capital cubre los años malos hasta un punto muy poco frecuente (en Solvencia II, el que se superaría en uno de cada doscientos años); más allá ya no alcanza.* ([ver el diagrama](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html#12-diagrama-1))

Un matiz: el patrimonio de Seguros Ejemplo en el balance son 180 millones, y sus recursos para cubrir el requisito, los **fondos propios admisibles** (*eligible own funds*), también 180. En este curso coinciden para simplificar. En la práctica se calculan con reglas distintas: los supervisores ajustan cómo valorar activos y pasivos y no aceptan todo como colchón (por ejemplo, restan activos que no se podrían vender para pagar).

## Del margen fijo al capital por riesgo

Durante años, muchos países pidieron un **margen de solvencia** (*solvency margin*) calculado como un porcentaje de las primas o de los siniestros. Era fácil de calcular y de vigilar, pero dos compañías con el mismo volumen de primas y muy distinto riesgo necesitaban el mismo capital: la que invertía en bonos seguros y la que invertía en acciones, la que cedía riesgo y la que se quedaba con todo.

La respuesta fue el **capital basado en riesgo** (*risk-based capital*, RBC): el requisito crece con el riesgo que de verdad toma cada compañía. En Estados Unidos, la asociación de supervisores estatales (**NAIC**, *National Association of Insurance Commissioners*) adoptó su fórmula en los años noventa. La Unión Europea hizo su versión con **Solvencia II**, directiva 2009/138/CE, en vigor desde el 1 de enero de 2016, y la revisó con la directiva (UE) 2025/2, que se aplica desde el 30 de enero de 2027.

Solvencia II se suele explicar con tres **pilares** (*pillars*):

*Diagrama: **Los tres pilares de Solvencia II.** El primero pide números (cuánto capital y con qué fondos); el segundo, que la compañía se gobierne bien y se mire a sí misma; el tercero, que lo cuente al supervisor y al público.* ([ver el diagrama](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html#12-diagrama-2))

- El **SCR** (*Solvency Capital Requirement*, capital de solvencia obligatorio) es el capital que permitiría aguantar un año muy malo: se calibra para que la probabilidad de no alcanzar en doce meses sea de 0,5 %. En jerga, un **VaR** (*Value at Risk*, valor en riesgo) al 99,5 % a un año.
- El **MCR** (*Minimum Capital Requirement*, capital mínimo obligatorio) es un piso más bajo: por debajo de él, la compañía no puede seguir operando así.
- El **ORSA** (*Own Risk and Solvency Assessment*, evaluación interna de riesgos y solvencia) es la mirada propia: la compañía dice qué riesgos ve que la fórmula no.
- El **SFCR** (*Solvency and Financial Condition Report*) es el informe público anual sobre su solvencia.

En América Latina hay regímenes en distintas etapas: México, por ejemplo, aplica desde 2015 un capital basado en riesgo alineado con los principios de Solvencia II, y otros países avanzan hacia esquemas parecidos a su ritmo. A nivel internacional, la **IAIS** (*International Association of Insurance Supervisors*, asociación de supervisores de seguros) publica los **ICP** (*Insurance Core Principles*, principios básicos) y en 2024 adoptó el **ICS** (*Insurance Capital Standard*), una medida comparable de capital para los grupos aseguradores que operan en muchos países. Las reglas del país de este curso las fija su Superintendencia de Seguros.

## Los riesgos que suman capital

El requisito se arma por **módulos** (*modules*), uno por tipo de riesgo:

| Riesgo | Qué puede salir mal |
|---|---|
| **Suscripción** (*underwriting*) | Los siniestros cuestan más de lo previsto, las reservas se quedan cortas o llega una **catástrofe**. *Aquí: choques, salud, terremoto sobre hogar e incendio* |
| **Mercado** (*market*) | Caen las acciones, suben o bajan las tasas, cambia la moneda. *Aquí: sus 600 millones invertidos* |
| **Crédito** (*counterparty default*) | Quien debe dinero no paga: un reasegurador, un banco, un corredor. *Aquí: los 70 que espera del reaseguro y las primas por cobrar* |
| **Operacional** (*operational*) | Falla un proceso, un sistema, una persona o hay fraude. *Aquí: por ejemplo, una noche en que el proceso del* core *no corra* |

No se suman en línea recta, porque no todo sale mal a la vez: un año de muchos choques no suele coincidir con la peor caída de la bolsa. Se llama **diversificación** (*diversification*) y el supervisor la mide con correlaciones fijas. Mientras menos relacionados estén dos riesgos, más se ahorra al juntarlos.

*Diagrama: **Los módulos de Seguros Ejemplo (cifras simuladas, millones).** Cada barra es un riesgo por separado. Sumados darían 158; por la diversificación el requisito queda en 120. La catástrofe va dentro de suscripción.* ([ver el diagrama](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html#12-diagrama-3))

El reaseguro reduce el riesgo de suscripción y de catástrofe, pero añade riesgo de crédito (el reasegurador puede fallar). Seguros Ejemplo cede 50 millones de prima de 300: ver [Reaseguro](https://aaramirez.github.io/seguros/10-reaseguro.html).

## El índice de solvencia y lo que hace el supervisor cuando baja

El **índice de solvencia** (*solvency ratio*) divide los fondos propios entre el capital requerido: 180 ÷ 120 = **150 %**. Quiere decir que la compañía tiene una vez y media lo que se le exige. Un índice de 100 % significa que tiene justo lo mínimo para el requisito.

Cuando baja de 100 %, la Superintendencia exige un **plan de recuperación** (*recovery plan*): subir capital, comprar más reaseguro, frenar las ventas de un ramo, dejar de repartir dividendos. Si la situación empeora, puede intervenir la compañía, limitar lo que hace o retirarle la autorización. Por eso las compañías no se gestionan para estar en 100 %: fijan un objetivo propio con holgura y avisan internamente mucho antes.

*Diagrama: **El índice de solvencia como termómetro.** Por encima del 100 % se cumple el requisito; por debajo se enciende la alerta del supervisor. Seguros Ejemplo está en 150 %. Las zonas intermedias son las que cada compañía fija como apetito propio de riesgo.* ([ver el diagrama](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html#12-diagrama-4))

> **Laboratorio interactivo: Índice de solvencia: cartera, reaseguro e inversiones**
>
> Cambia el tamaño de la cartera, cuánto cedes al reaseguro y cuánto inviertes en acciones e inmuebles. Luego lanza un año malo y mira cuándo se enciende la alerta.
>
> Modelo simulado y simplificado, no la fórmula del supervisor. Parte de 300 millones de prima emitida, 600 invertidos, 120 de capital requerido y 180 de fondos propios. Más reaseguro baja la suscripción, sube el riesgo de crédito y reduce algo los fondos propios. El año malo es un terremoto que deja 15 millones a cargo de la compañía (escalados con la cartera) y una caída del 30 % de las acciones e inmuebles. La franja de alerta propia (100 a 130 %) es un supuesto del laboratorio.
>
> Se usa en la página: https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html#12-lab-1

### Práctica (en el navegador): Busca el índice de solvencia publicado de una aseguradora

Las aseguradoras europeas publican cada año su informe de solvencia. Vas a leer uno.

1. En un buscador escribe «SFCR» (o «Solvency and Financial Condition Report») junto al nombre de cualquier aseguradora europea y abre el informe en su web oficial.
2. Busca la tabla resumen con el **SCR**, los fondos propios admisibles y el **ratio**.
3. Busca la sección de sensibilidades: qué le pasaría al índice si caen las acciones o las tasas.
4. Compara el desglose del SCR por módulos con la tabla de este capítulo.

**Qué observar:** el módulo que más capital consume depende del negocio: en aseguradoras de vida suele pesar el mercado; en las de daños, la suscripción. Calcula tú la división entre fondos propios y SCR y compruébala con la cifra publicada.

## IFRS 17 a nivel de idea: la ganancia del contrato se reconoce a lo largo de su vida

La solvencia mira si se puede pagar. La contabilidad mira **cuánto se ganó y cuándo**. **IFRS 17** (*Insurance Contracts*, en español NIIF 17, contratos de seguro) es la norma de las Normas Internacionales de Información Financiera (**NIIF**, *IFRS*) para los seguros. El Consejo de Normas Internacionales de Contabilidad (**IASB**, *International Accounting Standards Board*) la publicó en mayo de 2017, la enmendó en junio de 2020 y rige para los ejercicios que empiezan desde el 1 de enero de 2023. Reemplazó a **IFRS 4**, que dejaba que cada país siguiera haciendo casi lo que ya hacía. Seguros Ejemplo la adoptó en 2025.

Antes, en muchos lugares, la venta de una póliza de largo plazo podía mostrar utilidad (o pérdida) de golpe el primer año, según las reglas locales. IFRS 17 dice: el seguro es un **servicio** que se presta en el tiempo, y la ganancia se anota a medida que se presta. Para medirlo, la norma mira cada grupo de contratos y calcula:

- Los **flujos de cumplimiento** (*fulfilment cash flows*): lo que se espera cobrar y pagar en el futuro, traído a valor de hoy.
- Un **ajuste por riesgo** (*risk adjustment*, RA): un extra porque la estimación puede fallar.
- El **margen de servicio contractual** (*contractual service margin*, CSM): la ganancia que todavía no se ha ganado.

*Diagrama: **Los bloques de IFRS 17 el día que nace un contrato rentable.** Lo que se espera cobrar es mayor que lo que se espera pagar más el ajuste por riesgo. La diferencia no es ganancia del día: se guarda como CSM y por eso el primer día no hay utilidad. Se irá liberando.* ([ver el diagrama](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html#12-diagrama-5))

No todo se mide igual. El **modelo general** (*general measurement model*, GMM; en los primeros borradores, *building block approach*, BBA) es el de la figura. El **enfoque de asignación de primas** (*premium allocation approach*, PAA) es una simplificación que se parece a la prima no devengada del [capítulo anterior](https://aaramirez.github.io/seguros/11-reservas-e-inversiones.html), y sirve sobre todo para coberturas de un año o menos, como el auto de Florencia. El **enfoque de comisión variable** (*variable fee approach*, VFA) es para contratos en los que el asegurado participa de las inversiones, típico del seguro de vida con ahorro.

Si un grupo de contratos se espera que **pierda** (contrato oneroso), la pérdida se anota de inmediato, sin esperar.

## El margen de servicio contractual y la ganancia que se libera

El CSM es como un tanque de ganancia futura. Nace al vender, se llena con la ganancia esperada y se va vaciando hacia el estado de resultados a medida que la aseguradora presta la cobertura (cuántos asegurados siguen protegidos, por cuánto y cuánto tiempo). Las malas noticias sobre el futuro (por ejemplo, que se espera que mueran más personas) primero vacían el tanque; cuando se agota, pasan a pérdida.

No cambia cuánto se gana en total en toda la vida del contrato: cambia **cuándo** se muestra. Míralo con un grupo de seguros de vida.

> **Laboratorio interactivo: Ganancia al vender o a lo largo del tiempo**
>
> Emite un grupo de seguros de vida a diez años con prima única y compara, año por año, la ganancia que muestra una contabilidad que la reconoce al cobrar y la de IFRS 17.
>
> Grupo simulado de seguros de vida a 10 años cobrado con una prima única. Se esperan 60 de siniestros y 10 de gastos al año, más 150 de comisión al emitir. No se consideran intereses ni ajuste por riesgo, y la cobertura es igual todos los años. «Anterior» es una práctica simplificada: registra la ganancia esperada el día de la venta; antes de IFRS 17 las reglas variaban mucho entre países.
>
> Se usa en la página: https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html#12-lab-2

### Práctica (en la terminal): Agrupa contratos y libera un CSM

Vas a repartir en Python pólizas inventadas en grupos y a calcular su margen. Necesitas Python 3 y un entorno virtual (no hay que instalar paquetes).

```
# Windows (PowerShell)
python -m venv niif
niif\Scripts\Activate.ps1

# macOS y Linux
python3 -m venv niif
source niif/bin/activate
```

Guarda este programa como `csm.py`:

```
from collections import defaultdict

# cartera, año de emisión, ganancia esperada y años de cobertura
polizas = [
    ("vida", 2028, 150, 10), ("vida", 2028, 90, 10),
    ("vida", 2028, -40, 10), ("vida", 2029, 120, 10),
    ("auto", 2028, 60, 1),
]

grupos = defaultdict(list)
for cartera, año, ganancia, años in polizas:
    rentabilidad = "oneroso" if ganancia < 0 else "rentable"
    grupos[(cartera, año, rentabilidad)].append((ganancia, años))

for clave, contratos in sorted(grupos.items()):
    total = sum(g for g, _ in contratos)
    años = contratos[0][1]
    if total < 0:
        print(clave, "pérdida inmediata:", total)
    else:
        print(clave, "CSM:", total, "se libera", round(total / años, 2), "por año")
```

Ejecútalo:

```
python csm.py
```

1. Mira cuántos grupos salen y cuál anota la pérdida de inmediato.
2. Cambia la línea de la póliza que pierde para que gane 40 y vuelve a ejecutarlo.

**Qué observar:** una sola póliza onerosa forma su propio grupo y su pérdida no se compensa con las ganancias de las otras; al volverse rentable, se une al grupo y su ganancia se reparte en el tiempo. Los grupos cambian lo que se muestra cada año.

## Por qué IFRS 17 obligó a rehacer los datos

Para calcular un CSM no basta con los totales del balance. La norma pide agrupar los contratos en tres dimensiones: **cartera** (riesgos parecidos que se gestionan juntos), **cohorte anual** (contratos emitidos con no más de un año de diferencia) y **rentabilidad** (onerosos, sin gran riesgo de volverse onerosos y el resto). Cada grupo guarda su historia: su CSM, sus tasas de descuento originales, sus cambios.

Eso necesita datos que muchos sistemas no tenían: en qué grupo entra cada póliza desde que se emite, los **flujos proyectados** año por año, el historial de supuestos y una contabilidad que lo entienda. La respuesta habitual fue un **subledger** (libro auxiliar) de seguros: un sistema intermedio entre los sistemas de operación, el motor actuarial y el libro mayor, que calcula la liberación y genera los asientos. Hay productos del mercado para ello.

*Diagrama: **El camino de los datos en IFRS 17.** ① El core y el sistema de reaseguro entregan contratos y movimientos. ② Se asignan a su grupo (cartera, año y rentabilidad). ③ El motor actuarial proyecta flujos y supuestos. ④ El subledger calcula CSM, ajuste por riesgo y asientos. ⑤ El libro mayor produce los estados. Cada salto se concilia con el anterior.* ([ver el diagrama](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html#12-diagrama-6))

> **Un caso real.** Es frecuente que una aseguradora de la región, al preparar IFRS 17, descubra que no puede decir con seguridad en qué año se emitieron algunas pólizas antiguas, porque una migración de cartera reemplazó la fecha original por la de la carga. La norma permite aproximaciones para la transición, que hay que justificar y documentar. La lección para tecnología: las fechas de origen de un contrato no se sobrescriben.

> **En la práctica.** Si trabajas en finanzas, ahora una venta grande de seguros de largo plazo sube primero el CSM del balance, no la utilidad del año: mirar solo la utilidad esconde el negocio nuevo, así que se mira también cuánto CSM se sumó. Si trabajas en comercial, un producto que nace oneroso pesa en el resultado desde el primer día. Si trabajas en tecnología, cada cambio de producto puede cambiar el grupo de una póliza y, con él, la contabilidad.

La solvencia a fondo está en [Teoría del riesgo, cap. 12](https://aaramirez.github.io/mate-teoria-del-riesgo/12-solvencia-y-retencion.html) (capital y retención), [cap. 18](https://aaramirez.github.io/mate-teoria-del-riesgo/18-valor-en-riesgo.html) (el valor en riesgo y la pérdida máxima) y [cap. 20](https://aaramirez.github.io/mate-teoria-del-riesgo/20-agregacion-del-capital.html) (cómo se suman los módulos).

La medición de IFRS 17 con números y demostraciones está en [Matemática actuarial, cap. 20](https://aaramirez.github.io/mate-matematica-actuarial/20-medicion-niif-17.html).

**Lo que te llevas:** el capital es lo que separa una promesa creíble de una apuesta, e IFRS 17 obliga a contar la ganancia del seguro al ritmo en que se cumple.

### Pruébate

- **¿Qué cubren las reservas y qué cubre el capital?**
  Respuesta: Las reservas, lo que se espera pagar; el capital, los años peores de lo esperado.
- **Seguros Ejemplo tiene 180 de fondos propios y 120 de capital requerido. ¿Cuál es su índice y qué pasa si baja de 100 %?**
  Respuesta: 150 %; por debajo de 100 % la Superintendencia exige un plan de recuperación.
- **¿Por qué el requisito total es menor que la suma de los módulos?**
  Respuesta: Porque los riesgos no ocurren todos al mismo tiempo: la diversificación ahorra capital.
- **¿Cuándo no hay ganancia el primer día en IFRS 17 y qué pasa si el contrato pierde?**
  Respuesta: En un contrato rentable, la ganancia queda en el CSM y se libera con la cobertura; si es oneroso, la pérdida se anota de inmediato.
- **¿Cuáles son las tres dimensiones para agrupar contratos?**
  Respuesta: Cartera, año de emisión (cohorte) y rentabilidad.
- **¿Para qué sirve el enfoque de asignación de primas?**
  Respuesta: Es una simplificación para coberturas cortas, parecida a la prima no devengada.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué régimen de solvencia usa el supervisor de tu país y en qué fecha empezó a aplicarse?
   Pista: busca «capital basado en riesgo seguros» y el nombre del país.
2. ¿Qué es el ajuste por volatilidad o la extrapolación de la curva de tasas en Solvencia II?
   Pista: busca «EIOPA risk-free interest rate volatility adjustment».
3. ¿Qué pasó con la aseguradora AIG en 2008 y por qué su problema no fue de siniestros?
   Pista: busca «AIG 2008 credit default swaps collateral».
4. ¿Qué es un modelo interno y quién tiene que aprobarlo?
   Pista: busca «internal model approval Solvency II».
5. ¿Qué aseguradoras publican el movimiento de su CSM y qué muestra?
   Pista: busca «CSM rollforward» en los informes anuales de aseguradoras que aplican IFRS 17.

### Para saber más

- [IFRS Foundation: NIIF 17, contratos de seguro (inglés)](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-17-insurance-contracts/) · norma
- [IFRS Foundation: las enmiendas de 2020 a NIIF 17 (inglés)](https://www.ifrs.org/content/ifrs/home/news-and-events/news/2020/06/iasb-issues-amendments-to-ifrs-17-insurance-contracts.html) · lectura
- [EIOPA: Solvencia II (inglés)](https://www.eiopa.europa.eu/browse/regulation-and-policy/solvency-ii_en) · norma
- [IAIS: principios básicos de seguros (inglés)](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma
- [IAIS: el estándar de capital ICS (inglés)](https://www.iais.org/activities-topics/standard-setting/insurance-capital-standard/) · norma

---

# Regulación y cumplimiento: quién vigila a las aseguradoras

*Florencia contrató un seguro de vida por la app en cuatro minutos. Begoña Almeida, oficial de cumplimiento, tiene que poder demostrar que esos cuatro minutos respetaron cada regla del supervisor, y que el dato llega a sus reportes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html.

Lunes 20 de marzo de 2028, 08:30. **Begoña Almeida**, oficial de cumplimiento (*compliance officer*) de Seguros Ejemplo, abre el expediente de una venta del sábado. A las 21:30, **Florencia Achával** contrató desde la app un seguro de vida temporal a 20 años de 80 000 dólares: respondió un cuestionario de salud, el sistema la aprobó en cuatro minutos y quedó fijada una prima de 168,00 dólares al año, con su madre como beneficiaria.

Begoña no duda de la venta. Pregunta otra cosa: si la **Superintendencia de Seguros** pide mañana este caso, ¿podemos mostrar qué vio Florencia en la pantalla, qué aceptó, quién comprobó su identidad y en qué reporte aparecerá la póliza? Ese es el trabajo de este capítulo: seguir cada regla hasta el proceso y el dato que la cumplen.

> **Imagínalo así.** Una aseguradora es como un restaurante que cobra por adelantado una cena que se sirve años después. El comensal no puede entrar a la cocina ni saber si habrá comida ese día. Por eso alguien entra por él: un inspector que revisa la despensa, las recetas y el trato a los clientes, y que puede cerrar el local si la despensa no alcanza.

## Por qué se regula: se cobra hoy por una promesa de mañana y el cliente no puede verificarla

En casi cualquier compra ves lo que recibes: un teléfono se prende o no. Un seguro es distinto. Florencia paga hoy y el producto, que es el pago a su madre, quizá llegue dentro de quince años. No puede revisar las reservas de la aseguradora, ni leer su balance con ojo de actuaria, ni saber si la empresa existirá. Los economistas llaman a eso **asimetría de información** (*information asymmetry*): una parte sabe mucho más que la otra.

De esa asimetría salen las tres cosas que el supervisor vigila:

- **Que pueda pagar:** reservas suficientes y capital para los años malos, que es el terreno de [Solvencia e IFRS 17](https://aaramirez.github.io/seguros/12-solvencia-e-ifrs-17.html). Seguros Ejemplo tiene un índice de solvencia del 150 %; por debajo del 100 % la Superintendencia exige un plan de recuperación.
- **Que trate bien al cliente:** que venda lo que corresponde, lo explique y pague cuando debe.
- **Que no sirva para delinquir:** lavar dinero, financiar delitos o engañar a otros.

*Diagrama: **La asimetría del seguro.** Florencia paga hoy, la aseguradora guarda e invierte ese dinero y promete pagar mucho después. Como ella no puede comprobar si la promesa se cumplirá, la Superintendencia mira en su nombre las reservas, el capital, la conducta y los reportes.* ([ver el diagrama](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html#13-diagrama-1))

Hay además un motivo colectivo: una aseguradora grande que cae arrastra pensiones, hipotecas y empresas que dependían de su cobertura. Por eso los supervisores también miran el **riesgo sistémico** (*systemic risk*).

## El supervisor de seguros y los principios básicos de la IAIS como referencia internacional

El **supervisor** (*supervisor*) es la autoridad que autoriza, vigila y sanciona. En el país del caso es la Superintendencia de Seguros; en otros es un banco central o una autoridad única para bancos, seguros y valores. Sus leyes son nacionales, pero no se escriben en el vacío.

La **IAIS** (*International Association of Insurance Supervisors*, Asociación Internacional de Supervisores de Seguros), creada en 1994, reúne supervisores de más de 200 jurisdicciones y publica los **ICP** (*Insurance Core Principles*, principios básicos de seguros): el listado de lo que un buen sistema de supervisión debería tener. No son ley; son la vara con la que se comparan los países. La versión vigente tiene 24 principios, numerados del 1 al 25 porque ya no existe el número 11.

*Diagrama: **Los ICP agrupados por tema.** La agrupación es de este curso, para orientarse; los números son los de la IAIS. Cuando un área pregunta «¿qué dice la referencia internacional sobre esto?», el número indica dónde mirar: 4 para licencias, 19 para conducta, 22 para lavado.* ([ver el diagrama](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html#13-diagrama-2))

Junto a ellos, la IAIS publica el **ICS** (*Insurance Capital Standard*, norma de capital) para los grupos que operan en muchos países. Y en la Unión Europea existe **Solvencia II** (*Solvency II*, su marco de solvencia y supervisión de seguros), que se trata en el capítulo anterior.

### Práctica (en el navegador): Busca en los ICP lo que obliga al pagar un siniestro

Vas a leer la referencia original sobre cómo debe tratarse un reclamo.

1. Abre la [página de los ICP de la IAIS](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) y descarga el documento de ICP y **ComFrame** (*Common Framework*, marco común de la IAIS para supervisar a los grupos aseguradores que operan en varios países).
2. Busca dentro del PDF (Ctrl+F) el texto «19.10» y lee esa norma y sus guías (19.10.1 en adelante).
3. Haz lo mismo con «19.11», que trata las quejas.

**Qué observar:** 19.10 pide a las aseguradoras que los siniestros se atiendan de forma oportuna, justa y transparente; 19.11 pide que las quejas, también ante intermediarios, se atiendan de forma oportuna y justa. No fija días: el plazo exacto lo pone cada país, y por eso un grupo que opera en dos países tiene dos calendarios en sus sistemas.

## Licencias, registro de productos y tarifas, y la autorización para operar cada ramo

Nadie puede vender seguros sin una **licencia** (*license*). El ICP 4 pide que la ley diga qué actividades la requieren. Para obtenerla se presentan el capital, el plan de negocio, los accionistas y quiénes dirigirán la empresa; el ICP 5 exige que sean **idóneos** (*fit and proper*): competentes y honestos.

La licencia suele ser **por ramo** (*line of business*). Seguros Ejemplo está autorizada para vida, salud, autos y patrimoniales; si quisiera lanzar fianzas, pediría otra ampliación. En algunos países vida y daños deben ir en compañías separadas.

Los productos pasan por el supervisor de una de tres maneras, según el país:

| Régimen | Cuándo se puede vender | Consecuencia para la aseguradora |
|---|---|---|
| **Aprobación previa** (*prior approval*) | Cuando el supervisor dice sí | El lanzamiento depende de sus tiempos |
| **Registro y uso** (*file and use*) | Al registrar el producto | Vende pronto y puede ser obligada a cambiarlo |
| **Uso y registro** (*use and file*) | Primero vende y registra después | Más rápido, más riesgo de corregir pólizas ya vendidas |

En el país del caso, cada producto y su **nota técnica** (*actuarial note*, el documento que justifica la tarifa) se registran antes de venderse. **Marisela Rengel**, la actuaria jefa, firma la tarifa del temporal; Begoña verifica que la versión registrada sea la que corre en el **motor de tarifas** (*rating engine*, el programa que calcula el precio) y en la app. Esa igualdad es un control tecnológico: cada versión de producto y de tarifa lleva un código, su fecha de vigencia y su número de registro, y el [**core**](https://aaramirez.github.io/seguros/05-el-core-de-seguros.html) (*core system*, el sistema central donde viven las pólizas) guarda con cada póliza cuál usó.

## Conducta de mercado: transparencia, venta adecuada, plazos de pago y trato justo

La **conducta de mercado** (*market conduct* o *conduct of business*) es cómo trata la aseguradora a la persona, antes, durante y después de la venta. El ICP 19 la resume en tratar con justicia al cliente desde antes del contrato hasta que se cumpla la última obligación. Cuatro ideas:

- **Transparencia:** información clara, no engañosa, antes de contratar: coberturas, exclusiones, precio total y cómo cancelar (19.6 y 19.7).
- **Venta adecuada** (*suitability*): si hay asesoría, debe tomar en cuenta las circunstancias que el cliente contó (19.8). Vender un seguro de vida a quien pide cubrir un celular es venta mala aunque esté firmada.
- **Plazos de pago:** cada país fija cuántos días hay para pagar o rechazar un siniestro y para contestar un reclamo, y los sistemas deben contar desde la fecha correcta.
- **Trato justo** (*fair treatment*): no inventar obstáculos, no penalizar a quien reclama y proteger sus datos (19.10 a 19.12).

El sábado, la app hizo lo que Begoña quiere poder probar: mostró el resumen y las exclusiones, pidió que Florencia respondiera cada pregunta de salud, comprobó su identidad y le envió la póliza.

*Diagrama: **De la regla al sistema.** Cada fila es una exigencia del supervisor (izquierda), el proceso que la aseguradora monta para cumplirla (centro) y el dato que algún sistema debe producir (derecha). Si el dato no existe, la regla no se puede demostrar.* ([ver el diagrama](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html#13-diagrama-3))

*Diagrama: **La venta de vida por la app, con sus controles.** Los pasos ① a ⑧ corren en minutos. El sello de abajo es lo que convierte la venta en algo defendible: queda la fecha, la versión del texto que vio y la respuesta de cada consulta.* ([ver el diagrama](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html#13-diagrama-4))

> **Laboratorio interactivo: ¿Cumple este producto?**
>
> Revisa el borrador de un seguro de vida contra una lista de requisitos de transparencia y venta. Marca lo que no cumple, revisa tu lista y mira cómo quedaría corregido.
>
> Borrador de una próxima versión del seguro de vida temporal que se vende por la app. Las reglas son de ejemplo para este laboratorio: cada país fija las suyas. Marca los requisitos que la ficha **no cumple** y revisa.
>
> Se usa en la página: https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html#13-lab-2

## Prevención de lavado en seguros de vida y ahorro

Un seguro puede usarse para lavar dinero cuando **guarda o devuelve** valor. Quien tiene dinero de origen ilícito paga una prima grande en una póliza con ahorro, la cancela al poco tiempo y recibe un cheque «limpio» de una aseguradora. Las recomendaciones del **GAFI** (*Financial Action Task Force*, **FATF**; Grupo de Acción Financiera Internacional, el organismo que fija las normas internacionales contra el lavado) incluyen a los seguros de vida y otros ligados a la inversión, y el ICP 22 pide lo mismo al supervisor de seguros. Los de daños sin ahorro tienen un riesgo mucho menor.

Las obligaciones típicas:

- **Debida diligencia** (*customer due diligence*, **CDD**): saber quién es el cliente y verificarlo.
- **Beneficiario:** en vida se identifica al designarlo y se verifica cuando se le va a pagar.
- **Listas:** comprobar que nadie esté en listas de sanciones, y repetirlo cuando las listas cambian.
- **Vigilancia:** primas pagadas por un tercero sin relación, rescate temprano aunque cueste dinero, sobrepagos seguidos de pedir la devolución.
- **Reporte:** avisar en secreto a la unidad de inteligencia financiera (**UIF**, *Financial Intelligence Unit*), el organismo público que recibe y analiza esos avisos, cuando algo no cuadra.

*Diagrama: **Prevención de lavado en un seguro de vida con ahorro.** Se lee de arriba abajo: ① y ② son la debida diligencia al emitir; ③ y ④, la vigilancia de las operaciones; ⑤ y ⑥, la alerta y su análisis; ⑦, el reporte a la UIF, del que no se avisa al cliente. Si el análisis explica la operación, se archiva con el motivo y no se reporta. Más en [Prevención de lavado y sanciones](https://aaramirez.github.io/prevencion-de-lavado/temario.html).* ([ver el diagrama](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html#13-diagrama-6))

El temporal de Florencia no tiene valor de rescate: si cancela, no recupera dinero, así que su riesgo es bajo y el proceso puede ser ligero. Un plan con ahorro, donde se deposita mucho y se retira, exige más preguntas. Eso es el **enfoque basado en riesgo** (*risk-based approach*). Aquí te llevas dónde puede fallar; el detalle está en [Prevención de lavado y sanciones](https://aaramirez.github.io/prevencion-de-lavado/temario.html). El engaño contra la aseguradora, otra cosa distinta, se ve en [Fraude en seguros](https://aaramirez.github.io/seguros/15-fraude-en-seguros.html).

## Reportes regulatorios: qué se envía, cada cuánto y de qué sistemas salen los datos

Un **reporte regulatorio** (*regulatory report*) es un archivo con formato y fecha límite fijados por el supervisor. Cada país decide su lista. Esta es una forma habitual:

| Frecuencia | Ejemplo de contenido | De qué sistemas sale |
|---|---|---|
| Mensual | Primas, siniestros, reclamos y pólizas anuladas | *Core*, siniestros, servicio |
| Trimestral | Balance, reservas, inversiones, solvencia | Contabilidad, actuarial, tesorería |
| Anual | Estados auditados y autoevaluación del riesgo (**ORSA**, *Own Risk and Solvency Assessment*) | Contabilidad, riesgo, auditoría |
| Por evento | Incidente grave de tecnología, operación sospechosa | Seguridad, cumplimiento |

Los archivos viajan como **XML** (*eXtensible Markup Language*, texto con etiquetas) o **XBRL** (*eXtensible Business Reporting Language*, XML para reportes financieros, donde cada número tiene un nombre definido), además de portales. En la Unión Europea, Solvencia II pide plantillas trimestrales y anuales, y un informe público anual sobre la solvencia.

El camino del dato es largo: la póliza nace en el *core*, el siniestro en su sistema, la cesión en el de [reaseguro](https://aaramirez.github.io/seguros/10-reaseguro.html); de noche se extraen, se cargan al **almacén de datos** (*data warehouse*, la copia ordenada de los datos para calcular y reportar), se calculan y, antes de enviarlos, se **cuadran con contabilidad**.

*Diagrama: **El viaje de un reporte.** ① Extraer después del cierre nocturno (22:00 a 02:00), ② cargar, ③ calcular con las definiciones del supervisor, ④ cuadrar con el libro mayor (*General Ledger*, GL), ⑤ enviar y ⑥ atender la respuesta.* ([ver el diagrama](https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html#13-diagrama-5))

> **Laboratorio interactivo: Del dato al reporte: encuentra dónde se rompe**
>
> Sigue la siniestralidad del año desde el core hasta el archivo que recibe la Superintendencia. Cada caso esconde una falla en una etapa distinta.
>
> El indicador es la siniestralidad retenida del año: siniestros incurridos retenidos ÷ prima devengada retenida (montos en millones de dólares). Contabilidad, que cerró el año, muestra 240,0 de prima y 150,0 de siniestros. Abre las etapas y marca la primera en la que las cifras dejan de ser correctas.
>
> Se usa en la página: https://aaramirez.github.io/seguros/13-regulacion-y-cumplimiento.html#13-lab-1

### Práctica (en la terminal): Genera un archivo para el supervisor y no lo dejes salir si no cuadra

Vas a crear el XML de un reporte y a comparar sus sumas con contabilidad. Necesitas Python 3.9 o superior; no hay que instalar paquetes.

```
# Windows (PowerShell)
python -m venv reporte
reporte\Scripts\Activate.ps1

# macOS y Linux
python3 -m venv reporte
source reporte/bin/activate
```

Guarda este programa como `reporte.py`:

```
import xml.etree.ElementTree as ET
from decimal import Decimal as D

# Lo que dice contabilidad (millones de USD)
LIBRO = {"prima_devengada_retenida": D("240.0"), "siniestros_retenidos": D("150.0")}

# Lo que salió del almacén de datos, ramo por ramo: (prima, siniestros)
RAMOS = {
    "autos": (D("92"), D("64")),
    "vida": (D("58"), D("22")),
    "salud": (D("55"), D("45")),
    "patrimoniales": (D("35"), D("19")),
}

def generar(ruta):
    raiz = ET.Element("reporte", pais="ZZ", corte="2028-12-31", unidad="millones_USD")
    for ramo, (prima, siniestros) in RAMOS.items():
        fila = ET.SubElement(raiz, "ramo", codigo=ramo)
        ET.SubElement(fila, "prima_devengada_retenida").text = str(prima)
        ET.SubElement(fila, "siniestros_retenidos").text = str(siniestros)
    ET.indent(raiz)
    ET.ElementTree(raiz).write(ruta, encoding="utf-8", xml_declaration=True)

def validar(ruta):
    raiz = ET.parse(ruta).getroot()
    errores = []
    if raiz.get("unidad") != "millones_USD":
        errores.append("la unidad no es millones_USD")
    for campo, esperado in LIBRO.items():
        total = sum(D(f.findtext(campo, "0")) for f in raiz.findall("ramo"))
        if total != esperado:
            errores.append(f"{campo}: el archivo suma {total} y contabilidad dice {esperado}")
    return errores

generar("reporte.xml")
problemas = validar("reporte.xml")
if problemas:
    print("NO SE ENVÍA")
    for p in problemas:
        print(" -", p)
else:
    print("Cuadra con contabilidad: listo para enviar")
    p, s = LIBRO["prima_devengada_retenida"], LIBRO["siniestros_retenidos"]
    print(f"Siniestralidad retenida: {s / p * 100:.1f} %")
```

Ejecútalo y abre `reporte.xml` con un editor de texto:

```
python reporte.py
```

1. Debe decir «Cuadra con contabilidad» y una siniestralidad del 62,5 %.
2. En `RAMOS`, cambia los siniestros de autos de `"64"` a `"67"` y vuelve a ejecutarlo.

**Qué observar:** con 67 el programa imprime «NO SE ENVÍA» y muestra la diferencia de 3 millones. Un archivo puede tener el formato correcto y estar mal: el control que lo detiene es el cuadre contra contabilidad, no la validación del formato.

## Tecnología regulada: continuidad, proveedores críticos, nube, ciberseguridad y datos personales

Una aseguradora sin sistemas no emite ni paga, así que el supervisor también mira la tecnología. La Unión Europea lo hace con **DORA** (*Digital Operational Resilience Act*, reglamento de resiliencia operativa digital), que se aplica desde el 17 de enero de 2025 a las aseguradoras, entre otras entidades financieras. En otros países cambia el nombre, pero los temas se parecen:

- **Continuidad** (*business continuity*): seguir abriendo siniestros y atendiendo aunque caiga un centro de datos, con objetivos de tiempo de recuperación y pruebas que los demuestren.
- **Proveedores críticos** (*critical third parties*): el *core*, la nube, el comparador o el centro de contacto (Contacto Uno atiende la línea 0800-555-0300). El ICP 8.8 pide que lo tercerizado tenga al menos la misma supervisión que lo propio: tercerizar el trabajo no traslada la responsabilidad.
- **Nube** (*cloud*): en qué país están los datos, quién los ve y cómo salir del proveedor.
- **Ciberseguridad** (*cybersecurity*): controles, pruebas de intrusión y avisos de incidentes en plazos cortos.
- **Datos personales:** salud y vida manejan datos sensibles. Se piden solo los necesarios, para un fin informado, con acceso restringido y borrado cuando ya no sirven.

Los principios y las leyes de datos están en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/09-principios-de-la-proteccion-de-datos.html), y qué hacer cuando se filtran, en [su capítulo de brechas](https://aaramirez.github.io/proteccion-de-datos/14-brechas-de-datos.html). Los ataques y defensas generales están en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

> **Un caso real.** En una aseguradora mediana de la región, el informe de reclamos mostraba un tiempo de respuesta excelente durante meses. La causa era que el sistema contaba los días desde que el reclamo se asignaba a un analista, no desde que el cliente lo presentaba. El archivo tenía el formato correcto y pasaba la validación; la fecha de inicio estaba mal definida. Se corrigió guardando la fecha de recepción como un campo que nadie puede sobrescribir.

> **En la práctica.** Ante una regla nueva, pregunta en orden: ¿qué proceso la cumple?, ¿qué dato lo demuestra?, ¿en qué sistema vive?, ¿quién lo cuadra? Si trabajas en ventas o atención, lo que escribes en la pantalla es la evidencia. Si trabajas en tecnología, guarda por cada reporte la fecha de corte, la versión de las reglas y los conteos de cada etapa.

**Lo que te llevas:** en seguros cada regla del supervisor termina en un dato que algún sistema tiene que producir, a tiempo y sin contradicciones.

### Pruébate

- **¿Qué hace distinto a un seguro de casi cualquier compra y por qué eso justifica la supervisión?**
  Respuesta: Se paga antes por una promesa futura que el cliente no puede comprobar; por eso el supervisor mira por él la solvencia y la conducta.
- **¿Qué son los ICP y obligan como ley?**
  Respuesta: Los principios básicos de la IAIS, una referencia internacional; obliga la ley de cada país.
- **¿Qué debe poder demostrar Seguros Ejemplo de la venta por la app?**
  Respuesta: Qué información mostró, qué respondió y aceptó Florencia, cómo verificó su identidad y con qué versión de producto y tarifa.
- **¿Por qué el temporal de Florencia tiene poco riesgo de lavado y un plan con ahorro más?**
  Respuesta: El temporal no devuelve dinero; el de ahorro permite depositar mucho y rescatarlo.
- **¿Por qué un archivo con formato correcto puede estar mal?**
  Respuesta: Porque el formato no comprueba definiciones ni cuadre contra contabilidad.
- **¿Tercerizar el centro de contacto quita responsabilidad a la aseguradora?**
  Respuesta: No: debe supervisarlo al menos como si fuera propio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué autoridad supervisa los seguros en tu país y qué régimen de productos usa?
   Pista: busca «registro de pólizas» y el nombre del supervisor.
2. ¿Cuántos días tiene en tu país una aseguradora para pagar un siniestro?
   Pista: busca «plazo para pagar la indemnización» y «ley del contrato de seguro».
3. ¿En qué países existe el defensor del asegurado y cómo se elige a quien ocupa el cargo?
   Pista: busca «defensor del asegurado» y «ombudsman de seguros».
4. ¿Qué es la autoevaluación ORSA y quién la firma?
   Pista: busca «ORSA ICP 16».
5. ¿Qué es una taxonomía XBRL y quién la publica para los seguros en Europa?
   Pista: busca «EIOPA XBRL taxonomy».

### Para saber más

- [IAIS: principios básicos de seguros y ComFrame (inglés)](https://www.iais.org/activities-topics/standard-setting/icps-and-comframe/) · norma
- [IAIS: quiénes somos (inglés)](https://www.iais.org/about-the-iais/) · lectura
- [EIOPA: DORA, resiliencia operativa digital (inglés)](https://www.eiopa.europa.eu/digital-operational-resilience-act-dora_en) · norma
- [EIOPA: reportes de supervisión y XBRL (inglés)](https://www.eiopa.europa.eu/tools-and-data/supervisory-reporting-dpm-and-xbrl_en) · norma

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
