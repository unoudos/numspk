# numspk

Cálculo con listas y matrices al estilo NumPy para [spork-basic](https://github.com/unoudos/spork-basic) (`spk`).

**numspk ya viene incluida en [spork-basic](https://github.com/unoudos/spork-basic):** no hace falta copiar nada. La versión al día está allí, en `lib/mat/numspk.sb`.

## Uso

```
import numspk as np

var a = np.linspace(0.0, 1.0, 5)
var b = np.unos(5)
print(np.suma(a, b))
print(np.punto(a, b), np.media(a))

var m = np.matriz(2, 2, [1.0, 2.0, 3.0, 4.0])
print(np.matmul(m, np.identidad(2)).d)
```

## Qué incluye

- **Crear:** `ceros`, `unos`, `lleno`, `rango`, `linspace`
- **Elemento a elemento:** `suma`, `resta`, `por`, `entre`, `mas`, `escala`, `raiz`, `cuadrado`, `absoluto`, `seno`, `coseno`, `exponencial`. Cada una tiene una variante `_en` que escribe en una lista ya creada.
- **Resumen:** `total`, `punto`, `media`, `desviacion`, `maximo`, `minimo`, `posmax`, `posmin`, `acumulada`
- **Filtrar:** `mayores`, `menores`, `cuenta`, `filtra`, `donde`, `ordena`
- **Matrices:** `matriz`, `ceros_m`, `identidad`, `elem`, `traspuesta`, `matmul`
- **Por filas y columnas:** `sumas_filas`, `medias_filas`, `maximos_filas`, `minimos_filas` y las mismas acabadas en `_cols`

## Rendimiento

El benchmark actual y la comparación con NumPy están en `example/numspk/` de `spork-basic` (`spk bench.sb` y `python bench.py`).

## Pruebas

En `spork-basic`: `spk example/numspk/prueba_numspk.sb` termina con `fallos: 0`.

## Licencia

MIT.
