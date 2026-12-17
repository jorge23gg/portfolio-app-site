---
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy — Moonfolio

*Last updated: 17 December 2026* · [Versión en español](#es)

Moonfolio is an iPhone app for tracking an investment portfolio, made by Jorge Garmendia Gutierrez, an individual developer ("I", "me"). This policy explains what happens to your data when you use the app and its widget.

## In short

- There's no account to create, and the app has no ads, no analytics and no tracking.
- I don't run any server. Your trades, positions, amounts and keys never reach me.
- Your portfolio is kept on your device. If you turn on iCloud sync, it's also kept in your own iCloud account.
- To show prices, the app asks public market-data services for quotes. Those requests carry symbols, never quantities or amounts.

## What the app stores, and where

- **Your portfolio** (positions, trades, cash accounts, limits and settings) is stored on your device.
- **iCloud sync (optional).** When it's on, your portfolio is also stored in your private iCloud database, and three settings (base currency, position cap and tax rate) are stored in iCloud's key-value store. Apple keeps this data under your Apple Account. I have no access to it. [Apple's privacy policy](https://www.apple.com/legal/privacy/) applies.
- **API keys and tokens** for EODHD, CoinGecko, Trading 212 and Interactive Brokers are kept in your device's Keychain. They aren't synced to iCloud and are sent only to the service they belong to.
- **The widget** reads a summary of your portfolio from a container on your device that it shares with the app.
- **Backups** are created only when you export one, and are saved where you choose. A backup is a plain JSON file with your whole portfolio, so keep it somewhere safe.

## Services the app connects to

The app connects directly from your device to these services. Nothing passes through a server of mine.

| Service | When | What the app sends |
|---|---|---|
| Yahoo Finance | Prices, price history, stock splits, and search for stocks, ETFs and funds | Symbols, and the text you type in the search |
| EODHD | Only if you choose it as your price source | Symbols and your EODHD key |
| CoinGecko | Crypto prices and crypto search | Coin identifiers, currencies, the text you type in the search, and your key if you added one |
| Frankfurter (European Central Bank rates) | Exchange rates | Currency codes and dates |
| OpenFIGI | Importing a file from a broker | The ISINs in that file |
| Trading 212 | Only if you connect your account | Your API key and secret. The app downloads your transaction reports. |
| Interactive Brokers | Only if you connect your account | Your Flex token and Query ID. The app downloads your Flex statement. |

Like any website, these services see your device's IP address and may log requests under their own privacy policies. The app never sends them your name, your email address or any device identifier. Data the app downloads from your broker is stored only as described above.

## What I don't do

- I don't collect, sell or share your data.
- I don't use advertising, analytics or tracking tools, or any third-party code that sends data to its maker.
- I don't link your data to your identity, and I don't track you across other companies' apps or websites.

If you have turned on "Share With App Developers" in iOS settings, Apple may send me anonymous crash reports and usage statistics. Apple controls that sharing, and you can turn it off in Settings → Privacy & Security → Analytics & Improvements.

## Your choices

- **Delete data in the app** by deleting positions or trades. Deleting the app removes everything it stored on your device.
- **Turn off iCloud sync** in the app's Settings. To delete data that's already in iCloud, go to iOS Settings → [your name] → iCloud → Manage Account Storage.
- **Remove an API key** by clearing its field in the app's Settings.

## Children

The app isn't directed at children.

## Your rights

Under the GDPR and similar laws, you have rights over your personal data: to access it, correct it, delete it and get a copy of it. Because I don't hold any of your data, there's nothing for me to hand over or erase: it's all on your device and in your iCloud account, where you control it. For data held by the services listed above, contact them directly. You can also complain to the data protection authority of the country where you live, or to the one in Austria, where I'm based: the [Datenschutzbehörde](https://www.dsb.gv.at).

## Changes to this policy

If this policy changes, I'll update this page and the date at the top. If a change is important, I'll also mention it in the app's release notes.

## Contact

moonfolio.support@gmail.com

---

<a id="es"></a>

# Política de privacidad — Moonfolio

*Última actualización: 17 de diciembre de 2026*

Moonfolio es una app de iPhone para seguir una cartera de inversiones, creada por Jorge Garmendia Gutierrez, desarrollador particular ("yo"). Esta política explica qué pasa con tus datos cuando usas la app y su widget.

## En resumen

- No hay que crear ninguna cuenta, y la app no tiene publicidad, ni analíticas, ni seguimiento.
- No tengo ningún servidor. Tus operaciones, posiciones, importes y claves nunca me llegan.
- Tu cartera se guarda en tu dispositivo. Si activas la sincronización con iCloud, también se guarda en tu propia cuenta de iCloud.
- Para mostrar precios, la app pide cotizaciones a servicios públicos de datos de mercado. Esas peticiones llevan símbolos, nunca cantidades ni importes.

## Qué guarda la app y dónde

- **Tu cartera** (posiciones, operaciones, cuentas de efectivo, límites y ajustes) se guarda en tu dispositivo.
- **Sincronización con iCloud (opcional).** Si está activada, tu cartera se guarda también en tu base de datos privada de iCloud, y tres ajustes (divisa base, límite por posición y tipo impositivo) se guardan en el almacén de clave-valor de iCloud. Apple guarda estos datos en tu cuenta de Apple. Yo no tengo acceso a ellos. Se aplica la [política de privacidad de Apple](https://www.apple.com/es/legal/privacy/).
- **Las claves y tokens** de EODHD, CoinGecko, Trading 212 e Interactive Brokers se guardan en el llavero (Keychain) de tu dispositivo. No se sincronizan con iCloud y solo se envían al servicio al que pertenecen.
- **El widget** lee un resumen de tu cartera desde un espacio de tu dispositivo que comparte con la app.
- **Las copias de seguridad** solo se crean cuando exportas una, y se guardan donde tú elijas. Una copia es un archivo JSON sin cifrar con toda tu cartera, así que guárdala en un sitio seguro.

## Servicios a los que se conecta la app

La app se conecta directamente desde tu dispositivo a estos servicios. Nada pasa por un servidor mío.

| Servicio | Cuándo | Qué envía la app |
|---|---|---|
| Yahoo Finance | Precios, histórico de precios, splits y búsqueda de acciones, ETF y fondos | Símbolos y el texto que escribes en la búsqueda |
| EODHD | Solo si lo eliges como fuente de precios | Símbolos y tu clave de EODHD |
| CoinGecko | Precios y búsqueda de criptomonedas | Identificadores de monedas, divisas, el texto que escribes en la búsqueda y tu clave si añadiste una |
| Frankfurter (tipos del Banco Central Europeo) | Tipos de cambio | Códigos de divisa y fechas |
| OpenFIGI | Al importar un archivo de un bróker | Los ISIN de ese archivo |
| Trading 212 | Solo si conectas tu cuenta | Tu clave y tu secreto de API. La app descarga tus informes de movimientos. |
| Interactive Brokers | Solo si conectas tu cuenta | Tu token Flex y tu Query ID. La app descarga tu extracto Flex. |

Como cualquier web, estos servicios ven la dirección IP de tu dispositivo y pueden registrar las peticiones según sus propias políticas de privacidad. La app nunca les envía tu nombre, tu correo ni ningún identificador del dispositivo. Los datos que la app descarga de tu bróker solo se guardan como se describe arriba.

## Qué no hago

- No recojo, ni vendo, ni comparto tus datos.
- No uso publicidad, ni analíticas, ni herramientas de seguimiento, ni código de terceros que envíe datos a quien lo creó.
- No vinculo tus datos con tu identidad, ni te sigo a través de apps o webs de otras empresas.

Si has activado "Compartir con desarrolladores de apps" en los ajustes de iOS, Apple puede enviarme informes de fallos y estadísticas de uso anónimos. Ese envío lo controla Apple, y puedes desactivarlo en Ajustes → Privacidad y seguridad → Análisis y mejoras.

## Tus opciones

- **Borrar datos dentro de la app**: elimina las posiciones u operaciones. Al eliminar la app se borra todo lo que guardó en tu dispositivo.
- **Desactivar la sincronización con iCloud** en los Ajustes de la app. Para borrar lo que ya está en iCloud, ve a Ajustes de iOS → [tu nombre] → iCloud → Gestionar almacenamiento de la cuenta.
- **Quitar una clave de API**: vacía su campo en los Ajustes de la app.

## Menores

La app no está dirigida a menores.

## Tus derechos

El RGPD y otras leyes parecidas te dan derechos sobre tus datos personales: acceder a ellos, corregirlos, borrarlos y obtener una copia. Como no tengo ninguno de tus datos, no hay nada que pueda entregarte o borrar: todo está en tu dispositivo y en tu cuenta de iCloud, bajo tu control. Para los datos que tengan los servicios de la lista anterior, contacta directamente con ellos. También puedes presentar una reclamación ante la autoridad de protección de datos del país donde vives, o ante la de Austria, donde resido: la [Datenschutzbehörde](https://www.dsb.gv.at).

## Cambios en esta política

Si esta política cambia, actualizaré esta página y la fecha del principio. Si el cambio es importante, también lo indicaré en las notas de la versión de la app.

## Contacto

moonfolio.support@gmail.com
