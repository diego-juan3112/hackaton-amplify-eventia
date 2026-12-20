# 07 · Plan y tareas

## Alcance

| Prioridad | Qué entra |
|---|---|
| Obligatorio | Un recinto en 3D, vista y puntaje por silla, reserva, boleto firmado, puerta sin conexión, gemelo vivo y demo sin login |
| Alta | Foto del plano a grilla y vista verificada |
| Media | Catálogo con filtros, eventos por zona y servidor MCP |
| Si sobra tiempo | Precio sugerido según el puntaje y descripción en audio |

## Fechas

| Semana | Fechas | Foco |
|---|---|---|
| S1 · Escaneo y base | 19 al 22 dic 2026 | Repo, despliegue vacío, escaneo del auditorio, migraciones |
| S2 · Sillas y boleto | 23 al 29 dic | Visor 3D, puntaje, reserva, QR firmado |
| S3 · Puerta y gemelo | 30 dic al 4 ene 2027 | Paquete de puerta, validación sin red, sincronización, gemelo |
| S4 · Fotos y prueba | 5 al 9 ene | Vista verificada, plano con IA, prueba con 20 voluntarios |
| Video y artículo | 10 al 12 ene | Video < 3 min, artículo ≥ 500 palabras, README |
| **Envío** | **13 ene** | Dos días antes del cierre oficial (15 ene, 11:59 p. m. PT) |

## Frentes

- **A · Recinto y 3D**
- **B · Venta y boleto**
- **C · Puerta y gemelo**

## Tareas

| N.º | Tarea | Frente | Depende de | Terminada cuando |
|---|---|---|---|---|
| 1 | Repositorio nuevo, despliegue vacío y evidencia del skill | B | — | La URL pública abre |
| 2 | Escanear el auditorio y probar 5 sillas | A | — | El equipo decide si el 3D sirve |
| 3 | Migraciones y datos de muestra | B | 1 | Hay un recinto y un evento de prueba |
| 4 | Visor 3D con cámara por silla | A | 2, 3 | Tocar una silla cambia la vista |
| 5 | Geometría simple y puntaje | A | 4 | El ejemplo da 93 y 70 |
| 6 | Reserva con vencimiento | B | 3 | Dos intentos a la vez dejan una sola venta |
| 7 | Pago simulado y boleto con QR | B | 6 | Un QR alterado no pasa la verificación |
| 8 | Paquete de puerta y copia local | C | 7 | Valida en modo avión tras recargar la página |
| 9 | Escáner, dictamen y sincronización | C | 8 | Ningún ingreso se pierde ni se repite |
| 10 | Gemelo vivo | A y C | 4, 9 | La silla se enciende en menos de 10 segundos |
| 11 | Foto del plano a sillas con IA | A | 3 | El organizador corrige y guarda |
| 12 | Vista verificada | B | 9 | Sin ingreso válido, la foto se rechaza |
| 13 | Catálogo, filtros y MCP | B | 6 | Un asistente aparta una silla |
| 14 | Prueba con 20 voluntarios y correcciones | Todos | 10, 12 | Completan el ciclo sin ayuda |
| 15 | Video, artículo, README y envío | Todos | 14 | Los enlaces abren sin iniciar sesión |

## Planes de emergencia

- **Si el escaneo falla el 22 de diciembre:** fotos 360° por sector junto con la geometría simple.
- **Si hay atraso el 4 de enero:** se quitan primero el MCP, luego los filtros y por último la lectura del plano con IA.
- La prueba se hace en un espacio controlado. Usar el sistema en la puerta de la Feria exigiría permiso de sus organizadores.

## Primer día

- [ ] Crear el repositorio nuevo y acordar ramas por tarea con revisión.
- [ ] Instalar el skill `aws-amplify` y guardar capturas como evidencia.
- [ ] Desplegar una página vacía en `production`.
- [ ] Guardar la clave privada de firma solo en variables de entorno.
- [ ] Pedir permiso para escanear el auditorio y fijar la fecha.
- [ ] Activar una alerta de AWS Budgets.
- [ ] Confirmar si la Data API permite lecturas sin sesión.

## Métricas para el artículo (medir desde el inicio)

Segundos por ingreso en la puerta, tiempo para publicar un recinto, fotos que confirman la vista, costo mensual real y consumo del plan Basic.
