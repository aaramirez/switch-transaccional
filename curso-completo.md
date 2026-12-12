# Switch transaccional y pagos inmediatos

> Por dónde viaja el dinero entre bancos, contado para cualquier área: el switch que enruta cada transacción, la conexión a las redes nacionales, las cámaras de compensación, la liquidación bruta en tiempo real del banco central, los pagos inmediatos y los pagos móviles entre personas, el estándar ISO 20022 y la alta disponibilidad de una plataforma que no puede caerse.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/switch-transaccional/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/switch-transaccional/temario.html.

## Parte 1 · El switch

Qué es un switch transaccional, cómo decide a dónde va cada mensaje y qué hace cuando la respuesta no llega.

### 01. Qué es un *switch*: la central de correos del dinero

El sistema que recibe cada transacción, decide a quién mandarla, traduce su idioma y controla el tiempo, y en qué se diferencia de un procesador o de una cámara.

- La analogía de la central de correos: recibir, clasificar, sellar y despachar
- El mapa de pagos del banco en una página (a fondo en Cómo funciona un banco, cap. 17 y 18)
- *Switch* del banco, *switch* nacional, procesador y cámara de compensación: quién es quién
- Mensaje y liquidación: el aviso de que se debe y el dinero que se mueve después
- Lo que entra al *switch*: canales digitales, cajeros, puntos de venta, otros bancos y el banco central
- Lo que no hace: autorizar la tarjeta, decidir el fraude o llevar el saldo, y a quién le pregunta
- El banco del curso y sus cuatro conexiones: lo que vamos a construir

**Laboratorios**

- Mapa del switch: haz clic en cada conexión del *switch* del banco y mira qué tipo de mensaje entra, a quién se lo pasa y cuánto tiempo tiene para contestar
- Mensaje y dinero: manda cinco transferencias y mira por separado el camino del mensaje y el del dinero, y en qué momento cada banco sabe que pagó o cobró

**Lo que te llevas:** Un pago es dos cosas: un mensaje que avisa y una liquidación que mueve el dinero; el *switch* se encarga del primero y sabe a quién le toca el segundo.

### 02. Enrutamiento: a dónde va cada transacción

Las tablas y reglas con que el switch decide el destino de cada mensaje, lo traduce al formato de quien lo recibe y elige una ruta de respaldo.

- On-us y off-us: cuando el destino es el mismo banco y cuando es otro
- Tablas de rutas: por banco destino, por tipo de operación, por monto y por canal
- Traducción de formatos: el mismo pago en el idioma del canal, del *core* y de la red
- Rutas de respaldo y enrutamiento por costo o por disponibilidad
- Validaciones en la entrada: formato, duplicados, límites y horarios
- Cambiar una ruta sin detener el *switch*: configuración en caliente y pruebas
- Las tarjetas y su enrutamiento por BIN, en una línea (a fondo en Procesadores de tarjetas)

**Laboratorios**

- Enrutador: escribe la tabla de rutas del banco, manda treinta transacciones distintas y mira a dónde va cada una y qué pasa con las que no tienen ruta
- Traductor: toma un pago que llega de la app en JSON y míralo convertido campo por campo al formato del *core* y al de la red nacional

**Lo que te llevas:** El *switch* no decide si un pago se aprueba: decide a quién preguntarle, en qué idioma y por qué camino.

### 03. Tiempos, estados y reversos: la transacción que no puede quedar a medias

Qué hace el switch cuando la respuesta tarda o no llega, cómo evita cobrar dos veces y cómo lleva el estado de cada transacción.

- La analogía de la carta certificada: el acuse de recibo que no volvió
- Los estados de una transacción: recibida, enviada, aprobada, rechazada, en duda y revertida
- Tiempos de espera en cada salto y el presupuesto total de la transacción
- El reverso automático y el aviso: deshacer lo que el otro quizás hizo
- Duplicados y reintentos: el identificador único que evita cobrar dos veces
- Procesamiento por delegación (*stand-in*): aprobar en nombre de quien no contesta, con límites
- Transacciones en duda: la consulta de estado y el cuadre del día siguiente

**Laboratorios**

- La respuesta que no llegó: manda una transferencia, corta la respuesta en distintos saltos y mira qué estado queda en cada banco y qué reverso sale
- Presupuesto de tiempo: mueve el tiempo de espera de cada salto y mira cuántas transacciones terminan en duda, cuántas se revierten y cuánto espera la clienta

**Lo que te llevas:** Toda transacción tiene un estado y un reloj: si el reloj se acaba, alguien tiene que deshacer, consultar o asumir, y eso se decide antes.

## Parte 2 · Los rieles del país

La conexión a las redes nacionales, la compensación en lotes y la liquidación en el banco central.

### 04. Conexión a las redes nacionales

Qué hace falta para que un banco se conecte a la red de pagos del país: membresía, certificación, enlaces, claves y reglas.

- Las redes del país: cámara de compensación, *switch* nacional de cajeros y débito, pagos inmediatos y el banco central
- Quién opera cada red: el banco central, una empresa de los bancos o un operador privado
- Participantes directos e indirectos: el banco pequeño que entra a través de otro
- Reglas de la red: horarios, límites, plazos de respuesta, tarifas y sanciones
- La certificación: el banco de pruebas, los casos obligatorios y la salida a producción
- Enlaces y claves en una línea: circuitos duplicados y clave de zona (a fondo en Redes de computadoras y en Cómo funciona un banco, cap. 21)

**Laboratorios**

- Directo o indirecto: elige cómo entra el banco del curso a la red y mira costo, control, tiempos y de quién depende cada pago
- Certificación: corre los casos de prueba de la red uno por uno, falla tres a propósito y mira qué hay que corregir antes de salir a producción

**Lo que te llevas:** Conectarse a una red es aceptar sus reglas: horarios, plazos y formatos que se prueban antes de mover un peso.

### 05. Cámaras de compensación: anotar quién debe a quién

Cómo la cámara junta miles de pagos en lotes, calcula lo que cada banco debe en neto y lo liquida en el banco central.

- La analogía de la cuenta entre amigos: al final del viaje solo se paga la diferencia
- La cámara de compensación automatizada (ACH): créditos, débitos directos y domiciliaciones
- Lotes, ventanas y horarios: por qué la transferencia del viernes llega el lunes
- Compensación neta bilateral y multilateral
- El archivo de la cámara: encabezado, registros, totales de control y respuesta
- Rechazos y devoluciones: cuenta inexistente, cerrada o sin fondos
- El riesgo de liquidación: el banco que no puede pagar su neto, garantías y fondos de respaldo

**Laboratorios**

- Compensación neta: diez bancos se mandan cien pagos; mira cuánto se movería pagando uno por uno, en neto bilateral y en neto multilateral
- El banco que no paga: un participante no tiene fondos al cierre de la ventana; mira qué pagos se caen, qué hace la cámara y cómo ayuda la garantía

**Lo que te llevas:** Compensar es sumar lo que todos se deben y pagar solo la diferencia: ahorra liquidez a cambio de esperar y de un riesgo que hay que cubrir.

### 06. LBTR: la liquidación bruta en tiempo real del banco central

El sistema donde los bancos se pagan uno por uno, sin vuelta atrás, con el dinero que tienen en el banco central, y cómo se cuida esa liquidez durante el día.

- Las cuentas de los bancos en el banco central: el dinero de los bancos
- Bruta y en tiempo real (LBTR o RTGS): cada pago completo, uno por uno y final
- Para qué se usa: pagos grandes, liquidación de las cámaras y operaciones del banco central
- Liquidez intradía: el crédito del día con garantía y su devolución antes del cierre
- Colas, prioridades y el atasco (*gridlock*) cuando todos esperan que otro pague primero
- Mecanismos para ahorrar liquidez: compensación de colas y pagos en paralelo
- La tesorería del banco frente a la LBTR: el tablero que mira el saldo minuto a minuto

**Laboratorios**

- Atasco en el banco central: cinco bancos con poco saldo se deben pagos en círculo; mira cómo se traba la cola y destrábala con crédito intradía o compensando la cola
- Tesorería del día: mueve los pagos que entran y salen del banco del curso hora por hora y decide cuándo pedir liquidez intradía para no quedar en rojo

**Lo que te llevas:** En la LBTR cada pago es final y se paga con dinero del banco central: la velocidad se compra con liquidez.

## Parte 3 · Pagos al instante

Los pagos inmediatos a toda hora, el pago móvil por número de teléfono y el idioma común que los describe.

### 07. Pagos inmediatos: segundos, a toda hora, todos los días

Cómo funciona un sistema de pagos inmediatos: el directorio de alias, la liquidación sin horario y lo que cambia para los bancos que nunca cierran.

- Qué cambia: de la ventana de la cámara a la confirmación en segundos, 24 horas, 365 días
- La arquitectura: el banco que paga, el operador central, el banco que cobra y el banco central
- El directorio de alias: teléfono, correo o documento en lugar del número de cuenta
- Liquidación prefondeada y diferida: con qué dinero se paga un domingo a las tres de la mañana
- Confirmar al instante con un *core* que cierra de noche (el cierre está en Core bancario)
- Devoluciones, límites nocturnos y el fraude que corre tan rápido como el pago (a fondo en Motores antifraude)
- Ejemplos públicos: Pix en Brasil, UPI en India, SPEI en México y FedNow en Estados Unidos

**Laboratorios**

- Transferencia al arrendador: la clienta paga por alias; mira la consulta al directorio, el mensaje de pago, la confirmación y el saldo de los dos bancos en el banco central, en segundos
- Prefondeo de domingo: mueve el saldo prefondeado del banco y el volumen de pagos del fin de semana, y mira a qué hora se acaba y qué pagos se rechazan

**Lo que te llevas:** Pagar al instante exige que el mensaje, la liquidación y el saldo del cliente se muevan juntos, a cualquier hora.

### 08. Pagos móviles entre personas y comercios

El pago móvil por número de teléfono, el QR interoperable, la solicitud de cobro y el uso en pequeños comercios.

- De persona a persona (P2P): pagar con el número de teléfono y el documento
- Del celular al comercio (P2M): el QR estático, el QR dinámico y el estándar de EMVCo
- La solicitud de cobro: el comercio o la persona pide y el pagador aprueba
- Billeteras y bancos en la misma red: interoperabilidad y quién puede participar
- Límites, comisiones y quién cobra qué en un pago móvil
- Lo que ve la clienta en la app y lo que pasa detrás, en una línea (la app está en Banca digital y omnicanal)

**Laboratorios**

- Arma un QR: elige comercio, monto y moneda, mira los campos TLV que se codifican, cambia un dígito y mira cómo el código de control lo detecta
- Pago móvil de punta a punta: la clienta le paga a la bodega por QR y a su hermano por teléfono; mira cada mensaje, cada validación y cuánto cobra cada parte

**Lo que te llevas:** El pago móvil es un pago inmediato con otra cara: alias o QR adelante, los mismos rieles y la misma liquidación detrás.

### 09. ISO 20022: el idioma común de los pagos

El estándar con que hablan cámaras, LBTR, pagos inmediatos y bancos: las familias de mensajes, su estructura y lo que gana el banco con datos ricos.

- La analogía del formulario con nombres en lugar de casillas numeradas
- Las familias: pain para el cliente, pacs entre bancos y camt para saldos y estados de cuenta
- El pacs.008 por dentro: ordenante, beneficiario, montos, referencias y propósito
- Respuestas y devoluciones: pacs.002 y pacs.004
- Datos estructurados: direcciones completas, referencias para conciliar y lo que gana cumplimiento
- Coexistencia: traducir entre ISO 20022, formatos locales y archivos viejos sin perder datos
- La migración internacional a ISO 20022 en una línea (las transferencias internacionales están en Cómo funciona un banco, cap. 19)

**Laboratorios**

- Arma un pacs.008: llena el pago de la clienta al arrendador y mira el XML que se construye; luego valídalo contra el esquema y rómpelo a propósito
- Datos que se pierden: traduce un pacs.008 a un formato local de campos cortos y de vuelta, y mira qué información no sobrevive

**Lo que te llevas:** Un mensaje con datos estructurados se concilia y se controla solo; traducirlo a un formato pobre es perder información para siempre.

### 10. Conciliación y excepciones: que todo cuadre al final del día

Cómo se comprueba que lo que salió, lo que llegó, lo que liquidó el banco central y lo que dice el core sean lo mismo, y qué se hace con lo que no cuadra.

- Las cuatro fuentes: el *switch*, la red, el banco central y el *core*
- Cuadre por totales y cuadre transacción por transacción
- Las diferencias típicas: en duda, duplicada, revertida de un lado y no del otro
- Devoluciones e investigaciones entre bancos: el pago que llegó a la cuenta equivocada
- Plazos y responsabilidades: quién devuelve, quién reclama y cuándo
- Tableros de excepciones y el equipo que las resuelve cada mañana

**Laboratorios**

- Cuadre del día: compara mil transacciones del *switch*, la red y el *core*, encuentra las diferencias y clasifica cada una
- El pago equivocado: la clienta le pagó a un número errado; sigue la solicitud de devolución entre los dos bancos y mira qué puede y qué no puede hacer cada uno

**Lo que te llevas:** Un pago no termina cuando se confirma, sino cuando cuadra en todas las fuentes; las diferencias se resuelven con plazos y dueños.

## Parte 4 · Siempre encendido

La plataforma que no puede caerse: alta disponibilidad, capacidad, monitoreo y operación.

### 11. Alta disponibilidad: que ninguna falla detenga los pagos

Cómo se diseña una plataforma transaccional para seguir funcionando cuando se cae un servidor, un enlace o un centro de datos entero.

- La analogía del hospital con planta eléctrica: lo que no puede apagarse nunca
- Disponibilidad en números: qué significa 99,9 % y 99,99 % en minutos al año
- Redundancia en cada capa: servidores, bases de datos, enlaces y proveedores
- Activo-pasivo y activo-activo: dos centros de datos y cómo se reparten el trabajo
- RTO y RPO: cuánto tiempo puede estar caído y cuántos datos puede perder
- Pruebas de conmutación: apagar a propósito antes de que se apague solo
- Lo que pide el regulador: continuidad del negocio, sitio alterno y pruebas documentadas

**Laboratorios**

- Se cae un centro de datos: apaga el principal en activo-pasivo y en activo-activo, y mira cuántas transacciones se pierden, cuánto tarda en volver y qué ve la clienta
- Minutos al año: mueve la disponibilidad de cada componente en serie y en paralelo, y mira la disponibilidad total y los minutos de caída que resultan

**Lo que te llevas:** La disponibilidad se diseña duplicando cada pieza y se demuestra apagándolas a propósito.

### 12. Capacidad, monitoreo y operación del *switch*

Cuántas transacciones aguanta el switch, qué indicadores se miran en vivo y cómo se opera un incidente o un cambio sin detener los pagos.

- Capacidad: transacciones por segundo, el pico de la quincena y las pruebas de carga
- Los indicadores en vivo: volumen, tasa de aprobación, tiempo de respuesta y errores por destino
- Alertas que sirven y alertas que solo hacen ruido
- El incidente: detectar, avisar a la red y a los participantes, contener y restablecer
- Cambios sin detener el servicio: versiones, despliegues graduales y vuelta atrás
- Seguir una transacción de punta a punta con un solo identificador
- Después del incidente: el análisis sin culpables y la acción que evita el siguiente

**Laboratorios**

- Tablero del switch: mira el tráfico de un día de quincena en vivo, detecta cuándo un banco destino empieza a fallar y decide qué alertar y a quién
- Prueba de carga: sube las transacciones por segundo hasta que el tiempo de respuesta se dispara y encuentra qué componente se satura primero

**Lo que te llevas:** Un *switch* se opera mirando pocos indicadores en vivo, con alertas que llevan a una acción y cambios que se pueden deshacer.
