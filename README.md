# numspk

Cálculo con listas y matrices al estilo NumPy para [spork-basic](https://github.com/unoudos/spork-basic) (`spk`).

## Requisitos

Un `spk` compilado desde la última versión de `spork-basic` (commit `4bcbeaf` o posterior). Con uno anterior sale `decorador no soportado`.

## Uso

Copia `numspk.sb` junto a tu programa:

```
import "numspk" as np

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

## Rendimiento

Una sola pasada en un PC con Windows (100 repeticiones sobre 1.000.000 de elementos; las matrices, una vez). Son tiempos cortos y varían, así que tómalos como orientación.

| Operación | bucle en spk | numspk | NumPy |
|---|---|---|---|
| a + b | 70 ms | 60 ms | 43 ms |
| Suma total | 40 ms | 18 ms | 19 ms |
| Producto escalar | 67 ms | 33 ms | 12 ms |
| Raíz cuadrada | 112 ms | 57 ms | 56 ms |
| Matrices 500×500 | 168 ms | 3 ms | 13 ms |

Para repetirlo: `spk bench.sb` y `python bench.py`.

## Pruebas

`spk prueba_numspk.sb` termina con `fallos: 0`.

## Licencia

MIT.
