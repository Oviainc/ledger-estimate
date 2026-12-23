# Libro y presupuestos

**Un kit de contabilidad y presupuestos para pequeñas empresas, local primero, sin cuenta, sin suscripción: documentos escritos en español, inglés y francés, interfaz en 76 idiomas.**

**Herramienta en vivo:** https://oviainc.github.io/ledger-estimate/

![Flujo de trabajo: presupuesto, factura, libro, informes](assets/workflow.svg)

![Vista previa de la herramienta: el editor de presupuestos y la vista de pérdidas y ganancias lado a lado](assets/preview.svg)

## Lo que construimos

Construimos este kit para los dos trabajos que toda pequeña empresa lleva lado a lado: poner precio al trabajo antes de que empiece, y saber después lo que el trabajo realmente ganó. Los presupuestos y el libro suelen vivir en herramientas distintas, así que la cifra cotizada y la cifra ganada se separan. Aquí comparten un mismo registro.

Con esta herramienta, nosotros:

- Creamos un **presupuesto** para un cliente guardado, con líneas valoradas como cantidad × tarifa, en minutos
- Aplicamos **nuestras propias tasas de impuesto**: definimos cada impuesto nosotros mismos, por nombre y tasa, y lo aplicamos por línea o una vez para todo el documento, así que el kit funciona dondequiera que trabajemos y nunca supone una jurisdicción
- Movemos cada presupuesto por un **flujo de estados** claro, borrador, enviado, aceptado, rechazado, así que la lista siempre muestra lo que aún espera una respuesta
- Convertimos un presupuesto aceptado en una **factura con un clic**, mismas líneas, mismos impuestos, sin volver a escribir nada
- Damos a cada factura una **fecha de vencimiento**: un plazo de pago por defecto, guardado en el registro de la empresa, la fija cuando un presupuesto se convierte en factura, y la fecha de cada factura puede fijarse o borrarse en su propia fila, así que una factura solo está vencida frente a una fecha que realmente se acordó
- **Registramos una factura en el libro** cuando el dinero está acordado: un asiento por grupo de impuesto, así que la parte de impuesto de cada venta es exacta en el registro desde el día en que llega
- Llevamos un **libro simple**: dinero que entra y dinero que sale, con fecha, frente a un plan de cuentas que podemos editar, con valores por defecto sensatos para ingresos, gastos, activos, pasivos y patrimonio, y espacio para añadir los nuestros
- Registramos la **parte de impuesto dentro de cada asiento**, la nota que la explica y una referencia de recibo, así que cada línea del libro puede rastrearse hasta su justificante
- Fijamos **asientos recurrentes**, alquiler, retenciones, suscripciones, y registramos cada vencimiento debido con un clic, cada uno en su propia fecha
- Vemos **pérdidas y ganancias por período**: elegimos las fechas, y los ingresos y los gastos se leen por cuenta, convertidos a nuestra moneda base, con la línea de beneficio al final
- Vemos el **impuesto cobrado frente al impuesto pagado** para el mismo período, por impuesto, con el saldo aún debido, la cifra de la que la línea de impuesto tiene que responder
- Vemos los **saldos de las cuentas** en todo el plan, en todo el tiempo, en la moneda base
- Guardamos las **facturas por pagar** en una sola lista: cada factura de un proveedor, con su referencia, su fecha, su fecha de vencimiento y su importe, registrada en el libro cuando el coste está acordado y marcada pagada cuando el dinero sale, así que lo que la empresa debe se lee en el mismo registro que lo que le deben
- **Liquidamos una factura en partes**: registramos cada pago parcial cuando sale, con su fecha, y cada crédito de proveedor cuando se concede, con la referencia de la nota de crédito, y el saldo debido baja al instante, así que una factura pagada en parte muestra lo que aún se debe de verdad, nunca el total original, y una factura queda liquidada cuando sus pagos y créditos juntos la cubren
- Vemos los **créditos de proveedores** en los informes: cada crédito registrado en una factura, totalizado por moneda con el número de créditos y las facturas que tocan, así que la lista de fin de año de créditos abiertos se lee en el registro en lugar de reconstruirse desde los extractos de los proveedores
- **Comprobamos cada saldo de proveedor frente a su extracto**: registramos la fecha y el saldo del extracto que cada proveedor envió, en la moneda de ese extracto, y el kit calcula lo que las facturas dicen que se debía a ese proveedor en esa misma fecha, desde las facturas y los pagos parciales y créditos registrados contra ellas, y muestra la diferencia, así que una factura que falta en un lado, o un pago o un crédito que un lado nunca registró, permanece visible hasta que una comprobación posterior lo aclare
- **Comprobamos cada saldo de cliente frente a su confirmación**: registramos la fecha de la confirmación y el saldo que cada cliente confirma deber en esa fecha, en la moneda de las facturas, y el kit calcula lo que las facturas dicen que ese cliente debía en esa misma fecha, contando una factura pagada después de esa fecha como aún debida entonces, y muestra la diferencia, así que una factura que falta en un lado, o un pago que un lado nunca registró, permanece visible hasta que una comprobación posterior lo aclare. Marcar una factura como pagada ahora sella la fecha en que se pagó, así que un pago posterior nunca reescribe una comprobación ya registrada
- Vemos la **antigüedad de las cuentas por pagar** en los informes: cada factura aún debida colocada por su fecha de vencimiento, al saldo aún debido tras sus pagos parciales y créditos de proveedor, en los mismos tramos que las cuentas por cobrar, por moneda, con las facturas sin fecha de vencimiento totalizadas aparte, y el panel cuenta las facturas debidas junto a las facturas abiertas
- Vemos las **facturas por proveedor** en los informes: cada factura aún abierta agrupada según el proveedor que lleva, por moneda, con el número de facturas abiertas, el saldo aún debido tras los pagos parciales y las notas de crédito de proveedores, el número de vencidas, y la fecha de vencimiento más antigua, el saldo mayor primero, y una factura sin proveedor contada aparte, para que la revisión de proveedores de fin de año empiece por los proveedores mayores y los que ya llevan retraso, no por una pila de estados de cuenta
- Vemos la **antigüedad de las cuentas por cobrar** en los informes: cada factura abierta colocada por su fecha de vencimiento, no por su fecha de factura, en aún no vencida, 1 a 30, 31 a 60, 61 a 90 y más de 90 días de retraso, por moneda, con las facturas sin fecha de vencimiento totalizadas aparte, y el panel cuenta las facturas vencidas junto al total abierto
- Vemos los **presupuestos abiertos por edad** en los informes: cada presupuesto aún marcado como enviado, y aún no pasado su fecha de validez, agrupado según la edad de su fecha de envío (los últimos 7 días, hace 8 a 14 días, hace 15 a 30 días, y más de 30 días), la espera más antigua nombrada y un presupuesto sin fecha de envío contado aparte, para que el seguimiento que corresponde a cada uno, una comprobación en los primeros días, una palabra útil dentro de dos semanas, un mensaje de cierre tras un mes de silencio, se lea en el propio registro
- Vemos los **resultados de los presupuestos** en los informes: aceptar o rechazar un presupuesto inscribe la fecha de la decisión, un rechazo pide el motivo que dio el cliente (precio o presupuesto, plazos, otro proveedor, alcance, proyecto cancelado, o ningún motivo dado), un presupuesto aún marcado como enviado pasada su fecha de validez cuenta como expirado, aparte de un rechazo declarado, y la vista lee las dos tasas de conversión (entre los presupuestos decididos, y entre todos los presupuestos enviados), la conversión en importe por moneda, el tiempo medio hasta una decisión y los rechazos por motivo, todo desde el propio registro
- Vemos la **perspectiva de caja de los próximos 90 días**: desde el saldo contable de hoy, las facturas abiertas colocadas por su fecha de vencimiento y cada asiento recurrente colocado en su propia fecha avanzan en tres períodos de 30 días, cada período cerrando en el siguiente, con las facturas aún debidas colocadas por su fecha de vencimiento, a su saldo debido, en el lado del dinero que sale, el cierre más ajustado nombrado, y las facturas o deudas sin fecha de vencimiento fijada o debidas más allá de los 90 días totalizadas aparte en lugar de colocarse en una fecha que nunca se acordó
- **Conciliamos cada cuenta frente a su extracto**: registramos la fecha y el saldo del extracto del banco, la tarjeta o el procesador (en la moneda base), y el kit calcula el saldo contable hasta esa misma fecha desde los asientos del registro y muestra la diferencia, así que un saldo que solo coincide con los libros nunca se confunde con un saldo que coincide con el extracto, y cualquier diferencia permanece visible hasta que una conciliación posterior la aclare
- Trabajamos en **varias monedas** con una tabla de tipos que fijamos nosotros mismos: cada documento y asiento guarda su propia moneda, y cada total que mezcla monedas se convierte con nuestros tipos
- Imprimimos o guardamos cualquier presupuesto o factura como un PDF limpio desde el navegador
- Exportamos el libro y los documentos como **CSV** para cualquier hoja de cálculo, y exportamos o importamos una **copia de seguridad JSON** de todo
- **Importamos el CSV de Recibo a hoja** como asientos de gasto: los encabezados de la hoja se leen en español, inglés o francés, la fila de totales se omite, y cada fila de recibo llega como un asiento de salida por su total, con sus dos columnas de impuesto conservadas como parte de impuesto, en la moneda nombrada en la fila, o en la moneda base cuando la fila no nombra ninguna, y importar la misma hoja dos veces no añade nada la segunda vez
- **Reimportar un mes solo agrega los recibos nuevos**: una fila que ya coincide con un asiento por fecha, monto, parte de impuesto, tienda y nota se omite, así el mismo mes puede volver tras agregar recibos y solo llegan las filas nuevas
- Abrimos el kit por primera vez y encontramos un **negocio de demostración ficticio ya cargado**, marcado claramente como datos de demostración, para que cada vista muestre cifras reales antes del primer registro; un clic lo borra y nunca vuelve

## Para quién lo construimos

Autónomos, oficios, consultores, estudios y pequeños equipos de servicio que cotizan su trabajo y llevan sus propios libros, sobre todo equipos que trabajan con clientes en más de un idioma y están cansados de guardar el presupuesto, la factura y las cuentas en tres lugares distintos.

## Idiomas, de verdad

La interfaz lleva un **selector de 76 idiomas**: el inglés es la fuente, el francés y el español están escritos a mano por completo, y los demás idiomas pasan por el mismo flujo de traducción que nuestro sitio. Los documentos mismos siguen escritos en **English, Français y Español**. Cada presupuesto y cada factura lleva también su propio idioma de documento: un cliente que recibe documentos en francés recibe un presupuesto en francés, aunque llevemos los libros en inglés en el día a día. La interfaz y el texto de los documentos están escritos en cada idioma, no pasados por una traducción automática palabra por palabra.

## Cómo funciona la ventaja

- **Tus datos se acumulan aquí.** Cada cliente que guardamos, cada presupuesto que enviamos y cada asiento que registramos hace el cierre del mes siguiente más rápido. Ese historial creciente y estructurado es un coste de cambio que ninguna hoja de cálculo en blanco puede igualar.
- **La profundidad de idiomas es el nicho.** Las herramientas contables globales suelen añadir idiomas como una fina capa de traducción. Nosotros escribimos todo el flujo y los documentos, en inglés, francés y español desde el principio, y la interfaz lleva 76 idiomas.
- **El presupuesto y los libros comparten un mismo registro.** Un presupuesto que se convierte con un clic, y se registra en el libro agrupado por sus propios impuestos, une el precio prometido con el dinero ganado, un enlace que las herramientas separadas nunca hacen.
- **El registro de impuestos se compone.** Cada asiento lleva su parte de impuesto, así que el cuadro de cobrado frente a pagado se construye solo durante el año en lugar de reconstruirse en la fecha límite.
- **Las fechas de vencimiento también se componen.** Cada factura lleva la fecha en que su dinero fue acordado, así que la vista de antigüedad lee el retraso en el propio registro: qué cliente se está desviando, y por cuánto, se ve antes de que el dinero se enfríe, no reconstruido de memoria al cierre del mes.
- **Los proveedores también se componen.** Cada factura conserva en el registro el proveedor del que vino, así que la vista por proveedor lee a quién se debe qué en el propio registro: qué proveedor concentra el mayor saldo abierto, cuál ya está vencido, y desde cuándo, se ve antes de que empiece el control de estados de cuenta de fin de año, no reconstruido desde una pila de estados de cuenta de proveedores.
- **Las facturas por pagar también se componen.** Cada factura registrada permanece en la lista con su fecha de vencimiento, así que la antigüedad de las cuentas por pagar y el lado del dinero que sale de la perspectiva leen el retraso y el calendario en el propio registro: qué proveedor está esperando, y por cuánto tiempo, se ve antes de que llegue una retención o un cargo por retraso, no reconstruido desde bandejas de entrada y extractos a fin de año.
- **Las liquidaciones también se componen.** Cada pago parcial y cada crédito de proveedor permanece en la factura que liquidó, así que el saldo aún debido se lee en el propio registro: qué proveedor fue pagado en parte, qué crédito fue concedido y qué queda de verdad por pagar se ve antes de la limpieza de fin de año, no reconstruido desde líneas bancarias y notas de crédito en una carpeta.
- **Las comprobaciones de proveedores también se componen.** Cada saldo de extracto registrado permanece junto a las facturas contra las que se comprobó, por proveedor y por moneda, así que la comprobación de proveedores de fin de año parte del último saldo acordado en lugar de un montón de extractos, y una diferencia a la que un lado aún debe una respuesta se arrastra a plena vista hasta que se encuentra.
- **Las comprobaciones de clientes también se componen.** Cada saldo confirmado registrado permanece junto a las facturas contra las que se comprobó, por cliente y por moneda, así que la comprobación de clientes de fin de año parte del último saldo acordado en lugar de un montón de extractos y respuestas, y una diferencia a la que un lado aún debe una respuesta se arrastra a plena vista hasta que se encuentra.
- **Las esperas abiertas también se componen.** Cada presupuesto que aún espera conserva su fecha de envío en el registro, así que la vista por edad lee cuánto lleva esperando cada uno en el propio registro: qué presupuesto espera una primera comprobación, cuál una palabra útil y cuál un mensaje de cierre se ve antes de que el trabajo lo gane otro, no reconstruido desde bandejas de entrada al cierre del mes.
- **Los resultados también se componen.** Cada presupuesto que termina deja su final en el registro, la fecha de la decisión y, en un rechazo, el motivo que dio el cliente, para que el panorama de conversión se afine con cada presupuesto enviado en lugar de reconstruirse de memoria al cierre del año, y un rechazo sin motivo registrado permanece visible como exactamente eso.
- **La perspectiva también se compone.** La perspectiva se lee desde las fechas de vencimiento y los asientos recurrentes ya en el registro, así que el período ajustado por delante se ve desde las propias cifras de la empresa, y se afina cada vez que una factura se fecha o un asiento recurrente se fija, en lugar de reconstruirse desde suposiciones en el momento en que la caja escasea.
- **Las conciliaciones también se componen.** Cada saldo de extracto registrado permanece en el registro de la cuenta junto a los asientos contra los que se comprobó, así que el cuadre de fin de mes parte del último saldo acordado en lugar de la memoria, y una diferencia no aclarada se arrastra a plena vista hasta que se encuentra.
- **Se integra en el flujo mensual.** Presupuestar, facturar, registrar y leer el mes no son tareas únicas; son el ritmo de llevar la empresa. Una herramienta que se sienta en ese ritmo permanece.
- **Los clientes la ven.** Cada presupuesto y cada factura que un cliente recibe vino de aquí; las contrapartes descubren el kit por los propios documentos.

## Local primero y privado

No hay cuenta ni servidor. Todo se guarda solo en el almacenamiento local del navegador, en el dispositivo donde se usa. Nada se envía a ninguna parte. Exporta una copia de seguridad con regularidad, e impórtala en otro dispositivo cuando lo necesites.

Multimoneda (USD, EUR, GBP, CAD, MXN, CHF, AUD) con una tabla de tipos y tasas de impuesto que fijamos nosotros mismos, definimos nuestras propias cifras, así que el kit funciona dondequiera que trabajemos.

## Cómo usarla

Abre la herramienta, añade los datos de la empresa y nuestras propias tasas de impuesto una vez, guarda el primer cliente y envía el primer presupuesto. Ningún paso de registro se interpone en el camino.

## Licencia

MIT, ver `LICENSE`.
