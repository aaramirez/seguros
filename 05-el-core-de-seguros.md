---
titulo: "El core de seguros: el sistema que administra las pólizas"
curso: "Cómo funciona una aseguradora"
posicion: "Capítulo 05 de 16"
url: https://aaramirez.github.io/seguros/05-el-core-de-seguros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
