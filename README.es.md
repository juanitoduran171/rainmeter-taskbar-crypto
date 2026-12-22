# Taskbar Crypto para Rainmeter

[English](README.md) | **Español**

Precios de criptomonedas en vivo en el espacio vacío de la barra de tareas de Windows 11. Son tres skins compactos para [Rainmeter](https://www.rainmeter.net/) que usan los datos públicos de Binance. No necesitas cuenta ni clave de API.

**Funciona con cualquier criptomoneda que esté en Binance.** BTC, ETH y ADA son solo las que vienen por defecto: puedes [cambiarlas](#cambiar-las-monedas) editando unas pocas líneas.

[![Invítame un café por PayPal](https://img.shields.io/badge/Inv%C3%ADtame%20un%20caf%C3%A9-PayPal-0070BA?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/juanitoduranp)

## Skins

| Skin | Vista previa |
|---|---|
| **Candle**: una barra crece desde el centro, a la derecha en verde si la moneda sube en 24 h y a la izquierda en rojo si baja | <img src="images/candle.png" width="326" alt="Skin Candle"> |
| **MiniChart**: gráfico de 24 h debajo del precio | <img src="images/mini-chart.png" width="288" alt="Skin MiniChart"> |
| **BackgroundChart**: gráfico de 24 h detrás del texto, el más angosto de los tres | <img src="images/background-chart.png" width="270" alt="Skin BackgroundChart"> |

## Instalación

1. Instala [Rainmeter](https://www.rainmeter.net/).
2. Descarga este repositorio (**Code > Download ZIP**) y descomprímelo.
3. Copia la carpeta `TaskbarCrypto` en `Documentos\Rainmeter\Skins`.
4. En Rainmeter, pulsa **Refresh all** y carga uno de los skins.
5. Arrástralo a una zona vacía de la barra de tareas.

Si no se deja poner sobre la barra, haz clic derecho en el skin, abre **Settings**, desmarca **Keep on screen** y elige **Stay topmost** en **Position**. Para cambiar de estilo, haz clic derecho en el skin y elige **Variants**.

## Cambiar las monedas

Puedes seguir cualquier moneda que tenga un par en Binance. Haz clic derecho en el skin, elige **Edit skin** y edita estas líneas de `[Variables]`:

```ini
Symbol1=SOLUSDT
Label1=SOL
Decimals1=2
```

- `Symbol1`: el par de Binance, en mayúsculas y sin separadores (`SOLUSDT`, `XRPUSDT`, `DOGEUSDT`, `ETHBTC`...).
- `Label1`: el nombre que se muestra en la barra.
- `Decimals1`: los decimales del precio. Usa más en monedas de precio bajo, por ejemplo `5` para DOGE.

Haz lo mismo con `2` y `3` para las otras dos monedas, guarda el archivo y refresca el skin. Si aparece `No data`, revisa que el par exista en Binance.

## Personalización

Los demás valores de `[Variables]`:

| Variable | Qué hace |
|---|---|
| `Scale` | Tamaño general. `1` llena el alto normal de la barra |
| `Pitch`, `ColW` | Distancia entre monedas y ancho de columna |
| `UpCol`, `DownCol` | Colores de subida y bajada |
| `CandleMax` | *Candle*: cambio de 24 h (%) con el que se llena la barra |
| `FillAlpha`, `LineAlpha` | *Gráficos*: opacidad del relleno y de la línea (`LineAlpha` solo está en BackgroundChart) |

Guarda el archivo y refresca el skin para ver los cambios.

## Ten en cuenta

- Los precios se actualizan cada 4 segundos, más o menos. Los gráficos usan cierres cada 2 horas de las últimas 24 h y su punta sigue el precio en vivo.
- Cada gráfico se ajusta a su propio mínimo y máximo: compara formas, no alturas.
- `Offline` significa que no se puede conectar con Binance. Su API está bloqueada en algunos países.
- Es solo informativo, no es asesoría financiera. No tiene relación con Binance ni con Rainmeter.

## Créditos y licencia

Basado en [Minimal Crypto Tracker](https://github.com/JacobA2000/Rainmeter-MinimalCryptoTracker) de Jacob Allen. Cambios: diseño compacto para la barra de tareas, colores según el cambio de 24 h, vela animada y gráficos de 24 h.

Con licencia [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/), la misma del original. Los skins son gratuitos; las donaciones son opcionales y no desbloquean nada.
