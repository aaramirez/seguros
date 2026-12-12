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
