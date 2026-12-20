# 06 · Puntaje de vista

El escaneo (Gaussian splat) se usa **para mostrar**. El cálculo usa una **geometría simple**: el escenario como un rectángulo con puntos de muestra, las columnas y barandas como cajas o cilindros, y cada silla como un punto a la altura de los ojos.

Se calcula **en el navegador del organizador** (rayos con `THREE.Raycaster` sobre la geometría simple) y se guarda en `seat_scores` con `PUT /api/venues/:id/seats`. Se recalcula cuando cambia la geometría.

## Fórmula inicial (por ajustar con personas)

```
puntaje = 100 × (0,60 × visible + 0,25 × distancia + 0,15 × ángulo)
```

- **Visible:** fracción de los puntos de muestra del escenario que se ven desde los ojos sin chocar con un obstáculo.
- **Distancia:** vale 1 hasta 10 metros y baja de forma pareja hasta 0 a los 50.
- **Ángulo:** vale 1 de frente y baja de forma pareja hasta 0 a los 90 grados.

Los pesos (0,60 / 0,25 / 0,15) y los límites (10 m, 50 m, 90°) son configuración.

```ts
const clamp01 = (v: number) => Math.max(0, Math.min(1, v));
export function seatScore(visible: number, distanceM: number, angleDeg: number, cfg = DEFAULTS) {
  const d = distanceM <= cfg.nearM ? 1 : clamp01(1 - (distanceM - cfg.nearM) / (cfg.farM - cfg.nearM));
  const a = clamp01(1 - Math.abs(angleDeg) / cfg.maxAngleDeg);
  return Math.round(100 * (cfg.wVisible * visible + cfg.wDistance * d + cfg.wAngle * a));
}
// DEFAULTS = { wVisible: 0.6, wDistance: 0.25, wAngle: 0.15, nearM: 10, farM: 50, maxAngleDeg: 90 }
```

## Casos de prueba (deben pasar)

| Visible | Distancia | Ángulo | Puntaje |
|---|---|---|---|
| 0,95 | 14 m | 10° | 93 |
| 0,60 | 17 m | 12° | 70 |

Cálculo del primero: distancia = 1 − 4/40 = 0,90; ángulo = 1 − 10/90 ≈ 0,889; 100 × (0,57 + 0,225 + 0,133) ≈ 92,8 → 93.
