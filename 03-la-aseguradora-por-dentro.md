---
titulo: "La aseguradora por dentro: áreas y mapa de sistemas"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 03 de 16"
url: https://aaramirez.github.io/seguros/03-la-aseguradora-por-dentro.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
