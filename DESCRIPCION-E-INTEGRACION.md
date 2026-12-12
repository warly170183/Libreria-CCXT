# Librería CCXT — descripción e integración

## Qué es este repositorio

**Libreria-CCXT** es un fork, alojado en la cuenta de GitHub de Warly, del proyecto de código abierto **CCXT** (`ccxt/ccxt`).

CCXT es una librería que ofrece una **API unificada para trabajar con más de 100 exchanges de criptomonedas** y algunos mercados de predicción. Su objetivo es evitar tener que programar una integración distinta para cada exchange: en lugar de aprender por separado las APIs de Binance, Bybit, OKX, Kraken, Coinbase, etc., la aplicación utiliza métodos comunes de CCXT y la librería traduce cada llamada al formato concreto del exchange elegido.

Este repositorio se creó para tener el código completo de CCXT bajo control de Warly y poder utilizarlo como base de datos de mercado en su megaproyecto **Titan** o en cualquier otra aplicación de análisis o trading que desarrolle, por ejemplo Terminal-Cripto o NautilusLab.

> **Importante:** CCXT no es un bot de trading, no es una estrategia y no decide por sí solo si hay que abrir una posición long o short. Es la capa de conexión con los exchanges. La lógica de análisis, los indicadores, la gestión del riesgo y las decisiones de trading pertenecen a la aplicación que lo integra.

## Para qué sirve

Con CCXT una aplicación puede, entre otras cosas:

- Consultar precios actuales y tickers.
- Descargar velas OHLCV de distintas temporalidades.
- Obtener el libro de órdenes.
- Consultar mercados e instrumentos disponibles en cada exchange.
- Comparar precios y liquidez entre exchanges.
- Obtener datos para indicadores técnicos, backtesting y modelos de análisis.
- En mercados de derivados, consultar información como el funding rate cuando el exchange y el método correspondiente lo soportan.
- Con credenciales privadas, consultar saldos y posiciones y crear o cancelar órdenes.

CCXT trabaja con APIs públicas y privadas, tanto REST como WebSocket, y normaliza gran parte de las respuestas para que tengan una estructura parecida independientemente del exchange.

## Lenguajes disponibles

El repositorio contiene implementaciones o versiones generadas para varios lenguajes, entre ellos:

- TypeScript / JavaScript
- Python
- C#
- PHP
- Go
- Java
- Rust

Para las aplicaciones actuales de Warly basadas en **React, Vite, TypeScript y Express**, la opción natural es la versión de **TypeScript/Node.js**. Para scripts de análisis o prototipos rápidos también puede utilizarse la versión de **Python**.

## Idea general de integración

La forma recomendada de integrarlo en Titan o en otra aplicación es tratar CCXT como una **dependencia externa**, no copiar todo su código dentro del proyecto principal.

La arquitectura recomendada es:

```text
Interfaz de usuario (React)
        ↓
API interna de la aplicación (Express / backend)
        ↓
Servicio de datos de mercado propio
        ↓
CCXT
        ↓
Binance / Bybit / OKX / Kraken / otros exchanges
```

De esta manera:

- La interfaz no habla directamente con los exchanges.
- Las claves API, si algún día se utilizan, permanecen en el servidor y nunca llegan al navegador.
- Se puede añadir caché para reducir llamadas repetidas.
- Se pueden aplicar límites de velocidad y reintentos controlados.
- Se puede cambiar de exchange sin reescribir toda la aplicación.
- Los indicadores y modelos reciben datos ya normalizados por una capa propia.

## Integración en una aplicación TypeScript / Node.js

### 1. Instalar la librería

En el proyecto que vaya a utilizarla, por ejemplo Titan o Terminal-Cripto:

```bash
npm install ccxt
```

Se recomienda fijar la versión instalada en `package.json` y actualizarla de forma controlada, probando antes los cambios en una rama.

Este fork sirve como copia de referencia, para estudiar el código y, si en el futuro hiciera falta, preparar modificaciones propias. Mientras no se necesiten cambios internos, es preferible consumir el paquete oficial publicado que depender directamente del código fuente del fork.

### 2. Crear un servicio de mercado propio

No conviene repartir llamadas a CCXT por toda la aplicación. Es mejor crear un módulo propio, por ejemplo:

```text
server/
  market/
    ccxtClient.ts
    marketService.ts
    marketRoutes.ts
    types.ts
```

Ese módulo será el único responsable de hablar con CCXT. El resto de Titan solo conocerá funciones propias como:

```ts
getTicker(exchangeId, symbol)
getCandles(exchangeId, symbol, timeframe, limit)
getOrderBook(exchangeId, symbol, limit)
getFundingRate(exchangeId, symbol)
```

### 3. Ejemplo mínimo de consulta pública

Este ejemplo consulta el precio de BTC/USDT sin claves API:

```ts
import ccxt from "ccxt";

const exchange = new ccxt.binance({
  enableRateLimit: true,
});

const symbol = "BTC/USDT";

const ticker = await exchange.fetchTicker(symbol);
const candles = await exchange.fetchOHLCV(symbol, "1h", undefined, 100);

console.log("Último precio:", ticker.last);
console.log("Variación 24 h:", ticker.percentage);
console.log("Velas recibidas:", candles.length);
```

Cada vela OHLCV sigue normalmente esta estructura:

```text
[timestamp, apertura, máximo, mínimo, cierre, volumen]
```

### 4. Exponer endpoints internos

En una aplicación con Express, el backend puede ofrecer endpoints propios como:

```text
GET /api/market/ticker?exchange=binance&symbol=BTC/USDT
GET /api/market/ohlcv?exchange=binance&symbol=BTC/USDT&timeframe=1h&limit=200
GET /api/market/orderbook?exchange=binance&symbol=BTC/USDT&limit=50
```

Antes de llamar a CCXT, el servidor debe validar:

- Que el exchange está en una lista permitida.
- Que el símbolo tiene un formato válido.
- Que la temporalidad está permitida.
- Que el límite de velas o niveles del libro no es excesivo.

### 5. Añadir caché y control de errores

Para una aplicación de análisis no hace falta pedir los mismos datos al exchange en cada refresco de pantalla. Se recomienda:

- Cachear tickers durante unos segundos.
- Cachear velas cerradas durante más tiempo.
- Activar `enableRateLimit` en CCXT.
- Capturar errores de red y errores del exchange por separado.
- Mostrar en la interfaz la hora del último dato válido.
- Si un exchange falla, permitir usar otro como respaldo cuando el símbolo exista en ambos.

## Integración en Python

Para scripts, investigación o prototipos:

```bash
pip install ccxt
```

Ejemplo público mínimo:

```python
import ccxt

exchange = ccxt.binance({"enableRateLimit": True})
symbol = "BTC/USDT"

ticker = exchange.fetch_ticker(symbol)
candles = exchange.fetch_ohlcv(symbol, timeframe="1h", limit=100)

print("Último precio:", ticker["last"])
print("Variación 24 h:", ticker["percentage"])
print("Velas recibidas:", len(candles))
```

## Uso en las aplicaciones de Warly

### Titan

CCXT puede convertirse en la capa común de acceso a exchanges de Titan. Titan mantendría su propia lógica de análisis, señales, gestión del riesgo e interfaz, mientras CCXT se encargaría de obtener datos y, si se decide en el futuro, comunicarse con las cuentas de los exchanges.

### Terminal-Cripto

Puede utilizarse en el servidor Express para alimentar gráficos, indicadores y comparativas entre exchanges sin depender de una única API pública.

### NautilusLab

Puede utilizarse para descargar velas de distintos exchanges y símbolos para backtesting. Para históricos masivos de varios años conviene valorar caso por caso: a veces la descarga masiva específica de un exchange sigue siendo más eficiente que pedir velas paginadas mediante la API normal.

## Seguridad

- Para consultar precios y velas públicas **no hacen falta claves API**.
- Si se conectan cuentas privadas, las claves deben guardarse solo en el servidor, mediante variables de entorno o un gestor de secretos.
- Nunca deben incluirse claves API en React, en el navegador ni en el repositorio.
- Las claves deben tener los permisos mínimos necesarios.
- Para análisis, lo recomendable es empezar con permisos de solo lectura.
- La ejecución de órdenes debe ser una fase separada, con confirmaciones, límites de riesgo y pruebas previas en entorno de prueba o con cantidades mínimas.
- Aunque CCXT unifica gran parte de la API, cada exchange puede tener límites, símbolos, comisiones y comportamientos propios que hay que comprobar.

## Actualización de este fork

Al ser un fork de `ccxt/ccxt`, este repositorio puede sincronizarse con el proyecto oficial desde GitHub cuando se quieran incorporar mejoras y correcciones.

Si en el futuro se hacen modificaciones propias dentro de este fork, conviene mantenerlas en ramas separadas y documentarlas, para que actualizar desde el repositorio oficial sea más sencillo.

## Licencia y origen

- Proyecto original: <https://github.com/ccxt/ccxt>
- Documentación oficial: <https://docs.ccxt.com>
- Licencia del proyecto original: MIT.

Este repositorio conserva el código y la licencia del proyecto original. La presente descripción es una guía en español creada para facilitar su uso en los proyectos de Warly.
