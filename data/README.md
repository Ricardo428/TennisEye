# Datos

## Vídeos
| Id | Tipo | Resolución | fps | Enlace |
|----|------|-----------|-----|--------|
| v1 | dobles | 1920x1080 | 59.94 | [Video 1](https://youtu.be/Jgq7W8RXaEM?si=dEq-nQWATbujaMQf) |
| v2 | Individual | 1920x1080 | 59.94 | [Video 2](https://youtu.be/TDdEVBgDqK4?si=NzYStaRTKhhjk4As)|
| v3 | dobles | 1920x1080 | 59.94 | [Video 3](https://youtu.be/jL3Xlu3Cahw?si=ZJMbu7-fmCx6K0nc) |


## Calibración
Un `pista/vN.json` por vídeo: homografía imagen -> metros, calibrada
marcando las 4 esquinas de la pista de dobles (10.97 x 23.77 m).

## Estabilidad de cámara
La cámara permanece fija durante cada punto, pero se desplaza entre puntos.
Medido por correlación de plantillas sobre las 4 esquinas.

- Desplazamiento entre clips

Clips descartados: 33 de 55.
| Vídeo | Válidos | Descartados | Motivo principal |
|-------|---------|-------------|------------------|
| v1 | 9 | 1 | movimiento de cámara |
| v2 | 7 | 18 | zoom del realizador |
| v3 | 6 | 4 | zoom y movimiento |

Un clip descartado **sigue sirviendo para entrenar el detector de pelota**,
que trabaja en píxeles. Solo queda excluido de lo que necesita geometría.

## Reparto
| Conjunto | Clips | Imágenes | Para qué |
|----------|-------|----------|----------|
| train | 9 (v1, v2) | 405 | entrenar |
| val | 3 (v1, v2) | 75 | ajustar |
| test_a | 4 (v1, v2) | 140 | medir en condiciones conocidas |
| test_b | 6 (v3 entero) | 150 | medir en una pista nunca vista |

v3 no aparece en train ni en val. Los conjuntos de test no se modifican.

## Nombres
`vN_jNN_FFFFF.jpg` = vídeo N, jugada NN, fotograma FFFFF del clip.
