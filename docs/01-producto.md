# 01 · Producto

## Pitch

**EventIA: mira tu silla antes de comprar, entra sin internet y comprueba que la vista era verdad.**

Compras una boleta a ciegas: un plano con puntos de colores. Llegas y hay una columna al frente. Y en la puerta la red se cae y la fila no avanza.

EventIA resuelve las dos cosas con un mismo modelo 3D del recinto real. El organizador escanea su teatro con el celular, y la IA convierte la foto del plano en sillas reservables. El comprador ve lo que verá desde cada silla, con sus obstáculos y un puntaje de vista.

El día del evento, el personal valida los boletos desde el celular, incluso sin internet. Cada ingreso enciende una silla en el 3D, y el organizador ve llenarse su recinto. Al final, solo quien entró puede confirmar con una foto si la vista era la prometida.

**Frase de cierre:** otros dibujan cómo debería verse; aquí se escanea cómo se ve, y quien estuvo ahí lo confirma.

## Problema

Un recinto pequeño vende, controla la entrada y aprende de su público con herramientas separadas.

| Usuario | Qué le pasa hoy | Qué le cuesta |
|---|---|---|
| Comprador | Elige la silla en un plano 2D sin saber si verá bien o si hay una columna | Desconfianza; compra la más barata "por si acaso" |
| Personal de puerta | La red se satura y aparecen boletos repetidos o capturas de pantalla | Filas, discusiones y personas que entran sin pagar |
| Organizador o recinto pequeño | Arma su mapa a mano y no sabe cuánta gente hay en cada zona | Riesgo de sobrecupo y decisiones sin datos |

## Papeles

1. **Organizador** (Andrés, coordina un auditorio universitario): escanea el recinto, sube el plano, corrige la grilla, crea el evento y mira el gemelo vivo.
2. **Comprador** (Laura): busca, compara sillas por puntaje, reserva, paga (simulado), recibe su QR y después sube la foto verificada.
3. **Personal de puerta** (Marta): descarga el paquete de puerta, valida en modo avión y sincroniza.
4. **Asistentes de IA**: buscan eventos, comparan sillas y apartan por MCP.

## Módulos (siete)

1. **Catálogo de eventos.** Eventos pagos y gratuitos con búsqueda y filtros. Los asistentes de IA también pueden buscar, comparar sillas y apartar por MCP.
2. **Vista desde tu silla (3D).** Al tocar una silla, la cámara se pone a la altura de los ojos en ese lugar. Un puntaje explica la vista: escenario visible, distancia y ángulo.
3. **Estudio del organizador.** Escanea el recinto con el celular, sube la foto del plano y la IA propone las sillas. Él corrige, define zonas y precios, y publica.
4. **Boleto firmado.** La silla se aparta 30 minutos y el boleto lleva un QR con firma digital. Cambiar cualquier dato lo invalida.
5. **Puerta sin conexión.** El personal valida sin internet, con respuesta VÁLIDO o RECHAZADO y la causa. Al volver la red, todo se sincroniza.
6. **Gemelo vivo.** Cada ingreso enciende su silla en el 3D. El organizador ve sillas y zonas; el público solo ve el aforo por zona.
7. **Vista verificada.** Solo quien tuvo un ingreso válido puede subir una foto desde su silla. Así no hay reseñas inventadas.

Un evento puede vender **sillas numeradas** o **zonas con aforo** (plazas, estadios, conciertos gratuitos sin silla asignada).

## Ciclo del evento

- **Antes: mira.** Vista real desde cada silla, obstáculos y puntaje, reserva de la silla exacta.
- **Durante: entra.** QR firmado y válido sin red, un solo ingreso por boleto, aforo por zona.
- **Después: comprueba.** Foto solo si hubo ingreso, confirma o corrige la vista, mejora el próximo evento.
- **En el centro: gemelo vivo del recinto.** Cada ingreso enciende una silla; cada foto verificada corrige el modelo.

## Recorrido del demo (sin login, se cambia de papel con un botón)

**Organizador (Andrés):**
1. Abre el escaneo del auditorio y sube una foto del plano de sillas.
2. La IA devuelve la grilla; él corrige dos filas y la alinea sobre el 3D.
3. Crea el evento con zonas y precios, y lo publica.

**Compradora (Laura):**
1. Busca "concierto este sábado" y toca una silla de la fila 12.
2. Ve que una columna tapa parte del escenario: puntaje 70. Cambia a la fila 10: puntaje 93.
3. Reserva, paga de forma simulada y recibe su boleto con QR.

**Personal de puerta (Marta):**
1. Prepara su celular y activa el modo avión.
2. Escanea el boleto de Laura: VÁLIDO, fila 10, silla 14.
3. Lo escanea otra vez: RECHAZADO, ya usado.
4. Vuelve la red y la silla de Laura se enciende en el panel de Andrés.

**Cierre:** Laura sube una foto desde su puesto y la silla queda marcada como "vista verificada".

Para quien tenga un solo dispositivo, un botón simula 50 ingresos y llena el recinto a la vista del jurado.

## Mockup de referencia (tres pantallas)

1. **Vista desde tu silla:** "Fila 10 · Silla 14", vista 3D, "Vista: 93 de 100", chips "95 % visible" y "A 14 m", "3 fotos verificadas", precio, botón Reservar, "Se aparta por 30 minutos".
2. **Puerta sin conexión:** "Puerta 2 · Zona B", "Sin conexión · listo para validar", visor de QR, tarjeta VÁLIDO con fila y silla, botón "Escanear siguiente", "3 ingresos por sincronizar".
3. **Gemelo vivo:** mapa de sillas encendidas, "180 de 240 adentro", barras por zona, "1 boleto repetido detectado", "Puerta 2 sincronizó 7:42 p. m.".

## Modelo de negocio (hipótesis por validar con tres recintos)

| Caso | Cobro |
|---|---|
| Evento gratuito | 0 |
| Boleta pagada | 5 % del precio, descontado al organizador |
| Escaneo hecho por el recinto | 0 |
| Escaneo hecho por el equipo | Tarifa única por definir |

Ejemplo: 300 boletas de $45.000 suman $13.500.000 y dejan $675.000, de donde también sale el costo de la pasarela.

## Fuera del alcance de la hackatón

Racha cultural, postales, copiloto PULEP, hospedaje, comida, agente "Arma mi plan", pago manual con comprobante, agenda/itinerario/avisos. Pago en línea real: sigue simulado.
