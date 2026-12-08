<p align="center">
  <img src="assets/tml-moon.svg" alt="" width="72" height="72">
</p>

<h1 align="center">Tiny Moon Labs — The Hub</h1>

<p align="center">
  Todos los productos del Lab, en un solo lugar.<br>
  <a href="https://tinymoonlabs.com">tinymoonlabs.com</a> · <a href="https://tml.uy">tml.uy</a> · <a href="https://tml.com.uy">tml.com.uy</a> · <a href="https://github.com/missingus3r/tiny-moon-labs">repositorio principal</a>
</p>

---

Tiny Moon Labs es un laboratorio chico, en Montevideo, que construye productos de software y los publica abiertos para que cualquiera los use. Cada producto vive en su propio repositorio; este hub los reúne: los lista acá abajo y los incluye como submódulos en [`productos/`](productos). Los proyectos que todavía son demos van aparte, en [`taller/`](taller). El sitio del Lab tiene su propio repositorio: [tiny-moon-labs](https://github.com/missingus3r/tiny-moon-labs).

## Productos

| | Producto | Qué es | Código | Sitio |
|:-:|---|---|---|---|
| <img src="assets/friday-logo.png" alt="" width="48" height="48"> | **Friday** | Un asistente personal que trabaja de día y de noche sobre Claude Code y te habla por Telegram. | [friday-showcase](https://github.com/missingus3r/friday-showcase) | [Conocer a Friday](https://missingus3r.github.io/friday-showcase/) |
| <img src="assets/capsule-mark.svg" alt="" width="48" height="48"> | **Capsule** | Una red libre y descentralizada para mandar archivos y publicar sitios, sin cuenta y sin pedir permiso. | [CAPSULE](https://github.com/missingus3r/CAPSULE) | [Conocer Capsule](https://missingus3r.github.io/CAPSULE/) |

## AlphaSuite

Apps livianas, todas con el mismo diseño: las de escritorio están hechas casi todas con Tauri 2, Rust y SolidJS. Viven en `alphasuite/`.

| | App | Qué es | Código | Sitio |
|:-:|---|---|---|---|
| <img src="assets/alphaterm.png" alt="" width="48" height="48"> | **AlphaTerm** | Una terminal para Windows y Linux pensada para trabajar con varios agentes de IA a la vez. | [AlphaTerm](https://github.com/missingus3r/AlphaTerm) | — |
| <img src="assets/alphadisk.png" alt="" width="48" height="48"> | **AlphaDisk** | Búsqueda de archivos instantánea y uso de disco para Windows y Linux, en una sola ventana. | [AlphaDisk](https://github.com/missingus3r/AlphaDisk) | — |
| <img src="assets/alphamarkets.png" alt="" width="48" height="48"> | **AlphaMarkets** | Cripto, acciones, metales y monedas en tiempo real para Windows, en widgets que se mueven y se agrandan. | [alphamarkets](https://github.com/missingus3r/alphamarkets) | — |
| <img src="assets/alphasavings.png" alt="" width="48" height="48"> | **AlphaSavings** | Cuentas de ahorro, plazos fijos, inversiones y metas en pesos y dólares, sincronizadas con tu propia base, en Windows y Android. | [alphasavings](https://github.com/missingus3r/alphasavings) · [alphasavings-android](https://github.com/missingus3r/alphasavings-android) | — |
| <img src="assets/alphahouse.svg" alt="" width="48" height="48"> | **AlphaHouse** | Un mapa de los barrios caros de Montevideo y de los barrios privados de Canelones y Maldonado, con Claude buscando propiedades y poniéndolas como pines. | [AlphaHouse](https://github.com/missingus3r/AlphaHouse) | — |
| <img src="assets/alphatube.svg" alt="" width="48" height="48"> | **AlphaTube** | YouTube en la pantalla de Android Auto, con tu cuenta, para usar con el auto estacionado. | [alphatube](https://github.com/missingus3r/alphatube) | — |
| <img src="assets/alphadisney.svg" alt="" width="48" height="48"> | **AlphaDisney** | Disney+ en la pantalla de Android Auto, con tu cuenta, para usar con el auto estacionado. | [alphadisney](https://github.com/missingus3r/alphadisney) | — |

## En el taller

Demos y posibles proyectos futuros: se pueden probar, pero todavía no son productos.

| | Proyecto | Qué es | Código | Sitio |
|:-:|---|---|---|---|
| <img src="assets/archivo-en-vidrio.svg" alt="" width="48" height="48"> | **Archivo en vidrio** | Demo 3D de un grabador DIY que escribe datos dentro de vidrio con un láser y los lee con una cámara, inspirado en Microsoft Project Silica. | [archivo-en-vidrio](https://github.com/missingus3r/archivo-en-vidrio) | [Ver el proyecto](https://tinymoonlabs.com/vidrio.html) · [Demo](https://tinymoonlabs.com/grabador-5d/) |
| <img src="assets/mano-bionica.svg" alt="" width="48" height="48"> | **Mano biónica** | Demo 3D de una mano robótica de 17 grados de libertad, con los servos adentro, que se mueve con las señales de los músculos del antebrazo (EMG) o con tu propia mano por cámara web o Leap Motion. | [mano-bionica](https://github.com/missingus3r/mano-bionica) | [Ver el proyecto](https://tinymoonlabs.com/mano.html) · [Demo](https://tinymoonlabs.com/mano-bionica/) |

## Clonar todo junto

```bash
git clone --recurse-submodules https://github.com/missingus3r/tml-the-hub.git
```

Si ya lo clonaste sin los submódulos:

```bash
git submodule update --init
```

Para traer la última versión de cada producto:

```bash
git submodule update --remote
```

## Sumar un producto

1. Agregarlo como submódulo: `git submodule add https://github.com/missingus3r/<repo>.git productos/<nombre>`
   (en `alphasuite/<nombre>` si es una app Alpha, o en `taller/<nombre>` si todavía es una demo).
2. Poner su logo en `assets/` y sumar una fila a la tabla de **Productos** (o de **AlphaSuite**, o de **En el taller**).
3. Commit y push.
