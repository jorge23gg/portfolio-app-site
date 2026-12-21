---
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy — Moonfolio

*Last updated: 21 December 2026* · [Deutsch](#de) · [Español](#es) · [Français](#fr) · [Italiano](#it) · [Português](#pt) · [Magyar](#hu) · [Čeština](#cs) · [Slovenčina](#sk) · [Polski](#pl)

Moonfolio is an iPhone app for tracking an investment portfolio, made by Jorge Garmendia Gutierrez, an individual developer ("I", "me"). This policy explains what happens to your data when you use the app and its widget.

## In short

- There's no account to create, and the app has no ads, no analytics and no tracking.
- I don't run any server. Your trades, positions, amounts and keys never reach me.
- Your portfolio is kept on your device. If you turn on iCloud sync, it's also kept in your own iCloud account.
- To show prices, the app asks public market-data services for quotes. Those requests carry symbols, never quantities or amounts.

## What the app stores, and where

- **Your portfolio** (positions, trades, cash accounts, limits and settings) is stored on your device.
- **iCloud sync (optional).** When it's on, your portfolio is also stored in your private iCloud database, and three settings (base currency, position cap and tax rate) are stored in iCloud's key-value store. Apple keeps this data under your Apple Account. I have no access to it. [Apple's privacy policy](https://www.apple.com/legal/privacy/) applies.
- **API keys and tokens** for EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase and Binance are kept in your device's Keychain. They stay on that device: they aren't synced to iCloud or carried over to a new device, and are sent only to the service they belong to.
- **The widget** reads a summary of your portfolio from a container on your device that it shares with the app.
- **Backups** are created only when you export one, and are saved where you choose. A backup is a plain JSON file with your whole portfolio, so keep it somewhere safe.

## Services the app connects to

The app connects directly from your device to these services. Nothing passes through a server of mine.

| Service | When | What the app sends |
|---|---|---|
| Yahoo Finance | Prices, price history, stock splits, and search for stocks, ETFs and funds | Symbols, names of cryptocurrencies, and the text you type in the search |
| EODHD | Only if you choose it as your price source | Symbols and your EODHD key |
| CoinGecko | Crypto prices and crypto search | Coin identifiers, currencies, the text you type in the search, and your key if you added one |
| Frankfurter (European Central Bank rates) | Exchange rates | Currency codes and dates |
| OpenFIGI | Importing a file from a broker | The ISINs in that file |
| Trading 212 | Only if you connect your account | Your API key and secret. The app downloads your transaction reports. |
| Interactive Brokers | Only if you connect your account | Your Flex token and Query ID. The app downloads your Flex statement. |
| Kraken | Only if you connect your account | Your API key, and a signature made with your private key (the private key itself is never sent). The app reads your ledger entries. |
| Bitpanda | Only if you connect your account | Your API key (to api.public.bitpanda.com). The app reads your transaction history. |
| Bitvavo | Only if you connect your account | Your API key (to api.bitvavo.com) and a signature made with your secret (the secret itself is never sent). The app reads your account history. |
| Coinbase | Only if you connect your account | A short-lived token signed with your private key (to api.coinbase.com; the private key itself is never sent). The app reads your accounts and their transactions. |
| Binance | Only if you connect your account | Your API key (to api.binance.com) and a signature made with your secret (the secret itself is never sent). The app reads your trades, deposits, withdrawals and rewards. It also asks Binance's public price service (no key) for coin prices, to value trades between two coins. |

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

*Última actualización: 21 de diciembre de 2026*

Moonfolio es una app de iPhone para seguir una cartera de inversiones, creada por Jorge Garmendia Gutierrez, desarrollador particular ("yo"). Esta política explica qué pasa con tus datos cuando usas la app y su widget.

## En resumen

- No hay que crear ninguna cuenta, y la app no tiene publicidad, ni analíticas, ni seguimiento.
- No tengo ningún servidor. Tus operaciones, posiciones, importes y claves nunca me llegan.
- Tu cartera se guarda en tu dispositivo. Si activas la sincronización con iCloud, también se guarda en tu propia cuenta de iCloud.
- Para mostrar precios, la app pide cotizaciones a servicios públicos de datos de mercado. Esas peticiones llevan símbolos, nunca cantidades ni importes.

## Qué guarda la app y dónde

- **Tu cartera** (posiciones, operaciones, cuentas de efectivo, límites y ajustes) se guarda en tu dispositivo.
- **Sincronización con iCloud (opcional).** Si está activada, tu cartera se guarda también en tu base de datos privada de iCloud, y tres ajustes (divisa base, límite por posición y tipo impositivo) se guardan en el almacén de clave-valor de iCloud. Apple guarda estos datos en tu cuenta de Apple. Yo no tengo acceso a ellos. Se aplica la [política de privacidad de Apple](https://www.apple.com/es/legal/privacy/).
- **Las claves y tokens** de EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase y Binance se guardan en el llavero (Keychain) de tu dispositivo. Se quedan en ese dispositivo: no se sincronizan con iCloud ni se trasladan a un dispositivo nuevo, y solo se envían al servicio al que pertenecen.
- **El widget** lee un resumen de tu cartera desde un espacio de tu dispositivo que comparte con la app.
- **Las copias de seguridad** solo se crean cuando exportas una, y se guardan donde tú elijas. Una copia es un archivo JSON sin cifrar con toda tu cartera, así que guárdala en un sitio seguro.

## Servicios a los que se conecta la app

La app se conecta directamente desde tu dispositivo a estos servicios. Nada pasa por un servidor mío.

| Servicio | Cuándo | Qué envía la app |
|---|---|---|
| Yahoo Finance | Precios, histórico de precios, splits y búsqueda de acciones, ETF y fondos | Símbolos, nombres de criptomonedas y el texto que escribes en la búsqueda |
| EODHD | Solo si lo eliges como fuente de precios | Símbolos y tu clave de EODHD |
| CoinGecko | Precios y búsqueda de criptomonedas | Identificadores de monedas, divisas, el texto que escribes en la búsqueda y tu clave si añadiste una |
| Frankfurter (tipos del Banco Central Europeo) | Tipos de cambio | Códigos de divisa y fechas |
| OpenFIGI | Al importar un archivo de un bróker | Los ISIN de ese archivo |
| Trading 212 | Solo si conectas tu cuenta | Tu clave y tu secreto de API. La app descarga tus informes de movimientos. |
| Interactive Brokers | Solo si conectas tu cuenta | Tu token Flex y tu Query ID. La app descarga tu extracto Flex. |
| Kraken | Solo si conectas tu cuenta | Tu clave de API y una firma hecha con tu clave privada (la clave privada nunca se envía). La app lee tus apuntes del ledger. |
| Bitpanda | Solo si conectas tu cuenta | Tu clave de API (a api.public.bitpanda.com). La app lee tu historial de transacciones. |
| Bitvavo | Solo si conectas tu cuenta | Tu clave de API (a api.bitvavo.com) y una firma hecha con tu secreto (el secreto en sí nunca se envía). La app lee el historial de tu cuenta. |
| Coinbase | Solo si conectas tu cuenta | Un token de corta duración firmado con tu clave privada (a api.coinbase.com; la clave privada en sí nunca se envía). La app lee tus cuentas y sus transacciones. |
| Binance | Solo si conectas tu cuenta | Tu clave de API (a api.binance.com) y una firma hecha con tu secreto (el secreto en sí nunca se envía). La app lee tus operaciones, ingresos, retiradas y recompensas. También pide al servicio público de precios de Binance (sin clave) los precios de las monedas, para valorar las operaciones entre dos monedas. |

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

---

<a id="de"></a>

# Datenschutzerklärung – Moonfolio

*Zuletzt aktualisiert: 21. Dezember 2026*

Moonfolio ist eine iPhone-App zur Verwaltung eines Anlageportfolios, entwickelt von Jorge Garmendia Gutierrez, einem einzelnen Entwickler („ich“, „mir“, „mich“). Diese Erklärung beschreibt, was mit deinen Daten geschieht, wenn du die App und ihr Widget verwendest.

## Kurz gesagt

- Du musst kein Konto anlegen, und die App enthält keine Werbung, keine Analysen und kein Tracking.
- Ich betreibe keinen Server. Deine Trades, Positionen, Beträge und Schlüssel erreichen mich nie.
- Dein Portfolio wird auf deinem Gerät gespeichert. Wenn du die iCloud-Synchronisierung aktivierst, wird es außerdem in deinem eigenen iCloud-Account gespeichert.
- Um Kurse anzuzeigen, fragt die App öffentliche Marktdatendienste nach Kursen. Diese Anfragen enthalten Symbole, niemals Stückzahlen oder Beträge.

## Was die App speichert und wo

- **Dein Portfolio** (Positionen, Trades, Geldkonten, Limits und Einstellungen) wird auf deinem Gerät gespeichert.
- **iCloud-Synchronisierung (optional).** Ist sie aktiviert, wird dein Portfolio auch in deiner privaten iCloud-Datenbank gespeichert, und drei Einstellungen (Basiswährung, Positionsobergrenze und Steuersatz) werden im Key-Value-Speicher von iCloud abgelegt. Apple verwahrt diese Daten unter deinem Apple Account. Ich habe keinen Zugriff darauf. Es gilt die [Datenschutzrichtlinie von Apple](https://www.apple.com/legal/privacy/).
- **API-Schlüssel und Tokens** für EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase und Binance werden im Schlüsselbund deines Geräts gespeichert. Sie bleiben auf diesem Gerät: Sie werden nicht mit iCloud synchronisiert und nicht auf ein neues Gerät übertragen, und sie werden nur an den Dienst gesendet, zu dem sie gehören.
- **Das Widget** liest eine Zusammenfassung deines Portfolios aus einem Container auf deinem Gerät, den es mit der App teilt.
- **Backups** werden nur erstellt, wenn du eines exportierst, und dort gespeichert, wo du es festlegst. Ein Backup ist eine einfache JSON-Datei mit deinem gesamten Portfolio, also bewahre es an einem sicheren Ort auf.

## Dienste, mit denen sich die App verbindet

Die App verbindet sich direkt von deinem Gerät aus mit diesen Diensten. Nichts läuft über einen Server von mir.

| Dienst | Wann | Was die App sendet |
|---|---|---|
| Yahoo Finance | Kurse, Kursverlauf, Aktiensplits sowie Suche nach Aktien, ETFs und Fonds | Symbole, Namen von Kryptowährungen und den Text, den du in die Suche eingibst |
| EODHD | Nur wenn du es als Kursquelle auswählst | Symbole und deinen EODHD-Schlüssel |
| CoinGecko | Krypto-Kurse und Krypto-Suche | Coin-Kennungen, Währungen, den Text, den du in die Suche eingibst, und deinen Schlüssel, falls du einen hinzugefügt hast |
| Frankfurter (Kurse der Europäischen Zentralbank) | Wechselkurse | Währungscodes und Datumsangaben |
| OpenFIGI | Import einer Datei von einem Broker | Die ISINs in dieser Datei |
| Trading 212 | Nur wenn du dein Konto verbindest | Deinen API-Schlüssel und dein Secret. Die App lädt deine Transaktionsberichte herunter. |
| Interactive Brokers | Nur wenn du dein Konto verbindest | Deinen Flex-Token und deine Query-ID. Die App lädt deinen Flex-Kontoauszug herunter. |
| Kraken | Nur wenn du dein Konto verbindest | Deinen API-Schlüssel und eine Signatur, die mit deinem privaten Schlüssel erstellt wird (der private Schlüssel selbst wird nie gesendet). Die App liest deine Ledger-Einträge. |
| Bitpanda | Nur wenn du dein Konto verbindest | Deinen API-Schlüssel (an api.public.bitpanda.com). Die App liest deinen Transaktionsverlauf. |
| Bitvavo | Nur wenn du dein Konto verbindest | Deinen API-Schlüssel (an api.bitvavo.com) und eine Signatur mit deinem Secret (das Secret selbst wird nie gesendet). Die App liest deinen Kontoverlauf. |
| Coinbase | Nur wenn du dein Konto verbindest | Ein kurzlebiger Token, signiert mit deinem privaten Schlüssel (an api.coinbase.com; der private Schlüssel selbst wird nie gesendet). Die App liest deine Konten und ihre Transaktionen. |
| Binance | Nur wenn du dein Konto verbindest | Deinen API-Schlüssel (an api.binance.com) und eine Signatur mit deinem Secret (das Secret selbst wird nie gesendet). Die App liest deine Trades, Ein- und Auszahlungen sowie Belohnungen. Außerdem fragt sie den öffentlichen Kursdienst von Binance (ohne Schlüssel) nach Coin-Kursen, um Trades zwischen zwei Coins zu bewerten. |

Wie jede Website sehen diese Dienste die IP-Adresse deines Geräts und können Anfragen gemäß ihren eigenen Datenschutzrichtlinien protokollieren. Die App sendet ihnen nie deinen Namen, deine E-Mail-Adresse oder eine Gerätekennung. Daten, die die App von deinem Broker herunterlädt, werden ausschließlich wie oben beschrieben gespeichert.

## Was ich nicht tue

- Ich erhebe, verkaufe oder teile deine Daten nicht.
- Ich verwende keine Werbe-, Analyse- oder Tracking-Tools und keinen Code von Drittanbietern, der Daten an seinen Hersteller sendet.
- Ich verknüpfe deine Daten nicht mit deiner Identität und verfolge dich nicht über Apps oder Websites anderer Unternehmen hinweg.

Wenn du in den iOS-Einstellungen „Mit App-Entwicklern teilen“ aktiviert hast, kann Apple mir anonyme Absturzberichte und Nutzungsstatistiken senden. Apple steuert diese Weitergabe, und du kannst sie unter Einstellungen → Datenschutz & Sicherheit → Analyse & Verbesserungen deaktivieren.

## Deine Wahlmöglichkeiten

- **Daten in der App löschen**, indem du Positionen oder Trades löschst. Wenn du die App löschst, wird alles entfernt, was sie auf deinem Gerät gespeichert hat.
- **iCloud-Synchronisierung deaktivieren** in den Einstellungen der App. Um Daten zu löschen, die sich bereits in iCloud befinden, öffne in iOS Einstellungen → [dein Name] → iCloud → Account-Speicher verwalten.
- **Einen API-Schlüssel entfernen**, indem du sein Feld in den Einstellungen der App leerst.

## Kinder

Die App richtet sich nicht an Kinder.

## Deine Rechte

Nach der DSGVO und ähnlichen Gesetzen hast du Rechte in Bezug auf deine personenbezogenen Daten: das Recht auf Auskunft, Berichtigung, Löschung und auf eine Kopie deiner Daten. Da ich keine deiner Daten habe, gibt es für mich nichts herauszugeben oder zu löschen: Alles befindet sich auf deinem Gerät und in deinem iCloud-Account, wo du die Kontrolle darüber hast. Für Daten, die bei den oben aufgeführten Diensten liegen, wende dich direkt an diese. Du kannst dich außerdem bei der Datenschutzbehörde des Landes beschweren, in dem du lebst, oder bei der in Österreich, wo ich ansässig bin: der [Datenschutzbehörde](https://www.dsb.gv.at).

## Änderungen dieser Erklärung

Wenn sich diese Erklärung ändert, aktualisiere ich diese Seite und das Datum oben. Bei einer wichtigen Änderung weise ich außerdem in den Versionshinweisen der App darauf hin.

## Kontakt

moonfolio.support@gmail.com

---

<a id="fr"></a>

# Politique de confidentialité — Moonfolio

*Dernière mise à jour : 21 décembre 2026*

Moonfolio est une app iPhone de suivi de portefeuille d'investissement, créée par Jorge Garmendia Gutierrez, un développeur individuel (« je », « me »). Cette politique explique ce qu'il advient de vos données lorsque vous utilisez l'app et son widget.

## En bref

- Il n'y a aucun compte à créer, et l'app ne contient ni publicité, ni outils d'analyse, ni pistage.
- Je n'exploite aucun serveur. Vos opérations, positions, montants et clés ne me parviennent jamais.
- Votre portefeuille est conservé sur votre appareil. Si vous activez la synchronisation iCloud, il est aussi conservé dans votre propre compte iCloud.
- Pour afficher les cours, l'app demande des cotations à des services publics de données de marché. Ces requêtes contiennent des symboles, jamais des quantités ni des montants.

## Ce que l'app stocke, et où

- **Votre portefeuille** (positions, opérations, comptes de liquidités, limites et réglages) est stocké sur votre appareil.
- **Synchronisation iCloud (facultative).** Lorsqu'elle est activée, votre portefeuille est aussi stocké dans votre base de données iCloud privée, et trois réglages (devise de référence, plafond par position et taux d'imposition) sont stockés dans le stockage clé-valeur d'iCloud. Apple conserve ces données sous votre compte Apple. Je n'y ai pas accès. La [politique de confidentialité d'Apple](https://www.apple.com/legal/privacy/) s'applique.
- **Les clés et jetons d'API** pour EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase et Binance sont conservés dans le trousseau de votre appareil. Ils restent sur cet appareil : ils ne sont pas synchronisés avec iCloud et ne sont pas transférés sur un nouvel appareil, et ils ne sont envoyés qu'au service auquel ils appartiennent.
- **Le widget** lit un résumé de votre portefeuille dans un conteneur de votre appareil qu'il partage avec l'app.
- **Les sauvegardes** ne sont créées que lorsque vous en exportez une, et sont enregistrées à l'emplacement de votre choix. Une sauvegarde est un simple fichier JSON contenant l'intégralité de votre portefeuille : conservez-la donc en lieu sûr.

## Services auxquels l'app se connecte

L'app se connecte directement depuis votre appareil à ces services. Rien ne passe par un serveur qui m'appartienne.

| Service | Quand | Ce que l'app envoie |
|---|---|---|
| Yahoo Finance | Cours, historique des cours, divisions d'actions, et recherche d'actions, d'ETF et de fonds | Les symboles, les noms de cryptomonnaies et le texte que vous saisissez dans la recherche |
| EODHD | Uniquement si vous le choisissez comme source de cours | Les symboles et votre clé EODHD |
| CoinGecko | Cours des cryptomonnaies et recherche de cryptomonnaies | Les identifiants des cryptomonnaies, les devises, le texte que vous saisissez dans la recherche, et votre clé si vous en avez ajouté une |
| Frankfurter (taux de la Banque centrale européenne) | Taux de change | Les codes de devise et les dates |
| OpenFIGI | Import d'un fichier provenant d'un courtier | Les ISIN de ce fichier |
| Trading 212 | Uniquement si vous connectez votre compte | Votre clé API et votre secret API. L'app télécharge vos rapports de transactions. |
| Interactive Brokers | Uniquement si vous connectez votre compte | Votre jeton Flex et votre Query ID. L'app télécharge votre relevé Flex. |
| Kraken | Uniquement si vous connectez votre compte | Votre clé API, et une signature créée avec votre clé privée (la clé privée elle-même n'est jamais envoyée). L'app lit vos écritures du ledger. |
| Bitpanda | Uniquement si vous connectez votre compte | Votre clé API (vers api.public.bitpanda.com). L'app lit votre historique de transactions. |
| Bitvavo | Uniquement si vous connectez votre compte | Votre clé API (vers api.bitvavo.com) et une signature générée avec votre secret (le secret lui-même n'est jamais envoyé). L'app lit l'historique de votre compte. |
| Coinbase | Uniquement si vous connectez votre compte | Un jeton à courte durée de vie signé avec votre clé privée (vers api.coinbase.com ; la clé privée elle-même n'est jamais envoyée). L'app lit vos comptes et leurs transactions. |
| Binance | Uniquement si vous connectez votre compte | Votre clé API (vers api.binance.com) et une signature créée avec votre secret (le secret lui-même n’est jamais envoyé). L’app lit vos opérations, dépôts, retraits et récompenses. Elle demande aussi au service public de cours de Binance (sans clé) les cours des cryptos, pour valoriser les opérations entre deux cryptos. |

Comme n’importe quel site web, ces services voient l'adresse IP de votre appareil et peuvent journaliser les requêtes conformément à leurs propres politiques de confidentialité. L'app ne leur envoie jamais votre nom, votre adresse e-mail ni aucun identifiant de l'appareil. Les données que l'app télécharge depuis votre courtier sont stockées uniquement de la manière décrite ci-dessus.

## Ce que je ne fais pas

- Je ne collecte, ne vends ni ne partage vos données.
- Je n'utilise ni publicité, ni outils d'analyse ou de pistage, ni aucun code tiers qui envoie des données à son éditeur.
- Je ne relie pas vos données à votre identité, et je ne vous piste pas à travers les apps ou sites web d'autres entreprises.

Si vous avez activé « Partager avec les développeurs d'apps » dans les réglages d'iOS, Apple peut m'envoyer des rapports de plantage et des statistiques d'utilisation anonymes. Apple contrôle ce partage, et vous pouvez le désactiver dans Réglages → Confidentialité et sécurité → Analyses et améliorations.

## Vos choix

- **Supprimez des données dans l'app** en supprimant des positions ou des opérations. Supprimer l'app efface tout ce qu'elle a stocké sur votre appareil.
- **Désactivez la synchronisation iCloud** dans les réglages de l'app. Pour supprimer des données déjà présentes dans iCloud, allez dans les réglages d'iOS → [votre nom] → iCloud → Gérer le stockage du compte.
- **Supprimez une clé API** en effaçant son champ dans les réglages de l'app.

## Enfants

L'app ne s'adresse pas aux enfants.

## Vos droits

En vertu du RGPD et de lois similaires, vous disposez de droits sur vos données personnelles : y accéder, les rectifier, les effacer et en obtenir une copie. Comme je ne détiens aucune de vos données, je n'ai rien à vous transmettre ni à effacer : tout se trouve sur votre appareil et dans votre compte iCloud, où vous en gardez le contrôle. Pour les données détenues par les services énumérés ci-dessus, contactez-les directement. Vous pouvez également introduire une réclamation auprès de l'autorité de protection des données du pays où vous vivez, ou auprès de celle d'Autriche, où je suis établi : la [Datenschutzbehörde](https://www.dsb.gv.at).

## Modifications de cette politique

Si cette politique change, je mettrai à jour cette page ainsi que la date indiquée en haut. Si une modification est importante, je la mentionnerai aussi dans les notes de version de l'app.

## Contact

moonfolio.support@gmail.com

---

<a id="it"></a>

# Informativa sulla privacy — Moonfolio

*Ultimo aggiornamento: 21 dicembre 2026*

Moonfolio è un'app per iPhone per monitorare un portafoglio di investimenti, realizzata da Jorge Garmendia Gutierrez, uno sviluppatore individuale ("io", "me"). Questa informativa spiega che cosa succede ai tuoi dati quando usi l'app e il suo widget.

## In breve

- Non c'è nessun account da creare, e l'app non ha pubblicità, né strumenti di analisi, né tracciamento.
- Non gestisco alcun server. Le tue operazioni, posizioni, importi e chiavi non arrivano mai a me.
- Il tuo portafoglio è conservato sul tuo dispositivo. Se attivi la sincronizzazione con iCloud, è conservato anche nel tuo account iCloud personale.
- Per mostrare i prezzi, l'app richiede le quotazioni a servizi pubblici di dati di mercato. Queste richieste contengono simboli, mai quantità né importi.

## Che cosa memorizza l'app, e dove

- **Il tuo portafoglio** (posizioni, operazioni, conti di liquidità, limiti e impostazioni) è memorizzato sul tuo dispositivo.
- **Sincronizzazione con iCloud (facoltativa).** Quando è attiva, il tuo portafoglio è memorizzato anche nel tuo database privato di iCloud, e tre impostazioni (valuta di base, limite per posizione e aliquota fiscale) sono memorizzate nell'archivio chiave-valore di iCloud. Apple conserva questi dati sotto il tuo Account Apple. Io non vi ho accesso. Si applica l'[informativa sulla privacy di Apple](https://www.apple.com/legal/privacy/).
- **Le chiavi API e i token** per EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase e Binance sono conservati nel Portachiavi del tuo dispositivo. Restano su quel dispositivo: non vengono sincronizzati con iCloud né trasferiti su un nuovo dispositivo, e vengono inviati solo al servizio a cui appartengono.
- **Il widget** legge un riepilogo del tuo portafoglio da un contenitore sul tuo dispositivo che condivide con l'app.
- **I backup** vengono creati solo quando ne esporti uno, e vengono salvati dove scegli tu. Un backup è un semplice file JSON con il tuo intero portafoglio, quindi conservalo in un posto sicuro.

## Servizi a cui l'app si connette

L'app si connette direttamente dal tuo dispositivo a questi servizi. Nulla passa attraverso un mio server.

| Servizio | Quando | Che cosa invia l'app |
|---|---|---|
| Yahoo Finance | Prezzi, storico dei prezzi, frazionamenti azionari e ricerca di azioni, ETF e fondi | Simboli, nomi delle criptovalute e il testo che digiti nella ricerca |
| EODHD | Solo se lo scegli come fonte dei prezzi | Simboli e la tua chiave EODHD |
| CoinGecko | Prezzi delle criptovalute e ricerca di criptovalute | Identificativi delle monete, valute, il testo che digiti nella ricerca e la tua chiave, se ne hai aggiunta una |
| Frankfurter (tassi della Banca centrale europea) | Tassi di cambio | Codici delle valute e date |
| OpenFIGI | Importazione di un file da un broker | Gli ISIN contenuti in quel file |
| Trading 212 | Solo se colleghi il tuo account | La tua chiave API e il tuo secret. L'app scarica i tuoi report delle transazioni. |
| Interactive Brokers | Solo se colleghi il tuo account | Il tuo token Flex e il Query ID. L'app scarica il tuo estratto conto Flex. |
| Kraken | Solo se colleghi il tuo account | La tua chiave API e una firma creata con la tua chiave privata (la chiave privata non viene mai inviata). L'app legge le voci del ledger. |
| Bitpanda | Solo se colleghi il tuo account | La tua chiave API (verso api.public.bitpanda.com). L'app legge lo storico delle tue transazioni. |
| Bitvavo | Solo se colleghi il tuo account | La tua chiave API (verso api.bitvavo.com) e una firma fatta con il tuo secret (il secret in sé non viene mai inviato). L'app legge lo storico del tuo account. |
| Coinbase | Solo se colleghi il tuo account | Un token a breve durata firmato con la tua chiave privata (verso api.coinbase.com; la chiave privata in sé non viene mai inviata). L'app legge i tuoi conti e le relative transazioni. |
| Binance | Solo se colleghi il tuo account | La tua chiave API (verso api.binance.com) e una firma fatta con il tuo secret (il secret in sé non viene mai inviato). L’app legge le tue operazioni, depositi, prelievi e ricompense. Chiede inoltre al servizio pubblico di prezzi di Binance (senza chiave) i prezzi delle monete, per valutare le operazioni tra due monete. |

Come qualsiasi sito web, questi servizi vedono l'indirizzo IP del tuo dispositivo e possono registrare le richieste in base alle proprie informative sulla privacy. L'app non invia mai loro il tuo nome, il tuo indirizzo email né alcun identificativo del dispositivo. I dati che l'app scarica dal tuo broker sono memorizzati solo come descritto sopra.

## Che cosa non faccio

- Non raccolgo, non vendo e non condivido i tuoi dati.
- Non uso strumenti di pubblicità, di analisi o di tracciamento, né codice di terze parti che invii dati a chi lo ha realizzato.
- Non collego i tuoi dati alla tua identità e non ti traccio attraverso app o siti web di altre aziende.

Se hai attivato "Condividi con gli sviluppatori di app" nelle impostazioni di iOS, Apple potrebbe inviarmi report sugli arresti anomali e statistiche di utilizzo anonimi. È Apple a controllare questa condivisione, e puoi disattivarla in Impostazioni → Privacy e sicurezza → Analisi e miglioramenti.

## Le tue scelte

- **Elimina i dati nell'app** eliminando posizioni od operazioni. Eliminando l'app si rimuove tutto ciò che ha memorizzato sul tuo dispositivo.
- **Disattiva la sincronizzazione con iCloud** nelle Impostazioni dell'app. Per eliminare i dati che si trovano già in iCloud, vai in Impostazioni di iOS → [il tuo nome] → iCloud → Gestisci spazio account.
- **Rimuovi una chiave API** svuotando il relativo campo nelle Impostazioni dell'app.

## Minori

L'app non è rivolta ai minori.

## I tuoi diritti

In base al GDPR e a leggi analoghe, hai dei diritti sui tuoi dati personali: accedervi, rettificarli, cancellarli e ottenerne una copia. Poiché non conservo nessuno dei tuoi dati, non c'è nulla che io possa consegnarti o cancellare: si trovano tutti sul tuo dispositivo e nel tuo account iCloud, dove li controlli tu. Per i dati conservati dai servizi elencati sopra, contattali direttamente. Puoi anche presentare un reclamo all'autorità per la protezione dei dati del Paese in cui vivi, oppure a quella dell'Austria, dove ho sede: la [Datenschutzbehörde](https://www.dsb.gv.at).

## Modifiche a questa informativa

Se questa informativa cambia, aggiornerò questa pagina e la data in alto. Se una modifica è importante, la segnalerò anche nelle note di rilascio dell'app.

## Contatti

moonfolio.support@gmail.com

---

<a id="pt"></a>

# Política de privacidade — Moonfolio

*Última atualização: 21 de dezembro de 2026*

O Moonfolio é uma app para iPhone para acompanhar uma carteira de investimentos, criada por Jorge Garmendia Gutierrez, um programador individual («eu»). Esta política explica o que acontece aos seus dados quando usa a app e o respetivo widget.

## Em resumo

- Não é preciso criar nenhuma conta, e a app não tem anúncios, análises nem rastreio.
- Não tenho nenhum servidor. As suas operações, posições, montantes e chaves nunca chegam até mim.
- A sua carteira é guardada no seu dispositivo. Se ativar a sincronização com o iCloud, também é guardada na sua própria conta iCloud.
- Para mostrar preços, a app pede cotações a serviços públicos de dados de mercado. Esses pedidos contêm símbolos, nunca quantidades nem montantes.

## O que a app guarda, e onde

- **A sua carteira** (posições, operações, contas de liquidez, limites e definições) é guardada no seu dispositivo.
- **Sincronização com o iCloud (opcional).** Quando está ativada, a sua carteira também é guardada na sua base de dados privada do iCloud, e três definições (moeda base, limite por posição e taxa de imposto) são guardadas no armazenamento chave-valor do iCloud. A Apple guarda estes dados na sua Conta Apple. Não tenho acesso a eles. Aplica-se a [política de privacidade da Apple](https://www.apple.com/legal/privacy/).
- **As chaves API e os tokens** da EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase e Binance são guardados no Porta-chaves do seu dispositivo. Ficam nesse dispositivo: não são sincronizados com o iCloud nem transferidos para um novo dispositivo, e só são enviados ao serviço a que pertencem.
- **O widget** lê um resumo da sua carteira a partir de um contentor no seu dispositivo que partilha com a app.
- **As cópias de segurança** só são criadas quando exporta uma, e são guardadas onde escolher. Uma cópia de segurança é um ficheiro JSON simples com toda a sua carteira, por isso guarde-a num local seguro.

## Serviços a que a app se liga

A app liga-se diretamente do seu dispositivo a estes serviços. Nada passa por um servidor meu.

| Serviço | Quando | O que a app envia |
|---|---|---|
| Yahoo Finance | Preços, histórico de preços, desdobramentos de ações e pesquisa de ações, ETF e fundos | Símbolos, nomes de criptomoedas e o texto que escreve na pesquisa |
| EODHD | Apenas se a escolher como fonte de preços | Símbolos e a sua chave da EODHD |
| CoinGecko | Preços e pesquisa de criptomoedas | Identificadores das criptomoedas, moedas, o texto que escreve na pesquisa e a sua chave, se tiver adicionado uma |
| Frankfurter (taxas do Banco Central Europeu) | Taxas de câmbio | Códigos de moeda e datas |
| OpenFIGI | Ao importar um ficheiro de uma corretora | Os ISIN desse ficheiro |
| Trading 212 | Apenas se ligar a sua conta | A sua chave API e o segredo. A app descarrega os seus relatórios de transações. |
| Interactive Brokers | Apenas se ligar a sua conta | O seu token Flex e o Query ID. A app descarrega o seu extrato Flex. |
| Kraken | Apenas se ligar a sua conta | A sua chave API e uma assinatura feita com a sua chave privada (a própria chave privada nunca é enviada). A app lê as suas entradas do ledger. |
| Bitpanda | Apenas se ligar a sua conta | A sua chave API (para api.public.bitpanda.com). A app lê o seu histórico de transações. |
| Bitvavo | Apenas se ligar a sua conta | A sua chave API (para api.bitvavo.com) e uma assinatura feita com o seu segredo (o segredo em si nunca é enviado). A app lê o histórico da sua conta. |
| Coinbase | Apenas se ligar a sua conta | Um token de curta duração assinado com a sua chave privada (para api.coinbase.com; a chave privada em si nunca é enviada). A app lê as suas contas e as respetivas transações. |
| Binance | Apenas se ligar a sua conta | A sua chave API (para api.binance.com) e uma assinatura feita com o seu segredo (o segredo em si nunca é enviado). A app lê as suas operações, depósitos, levantamentos e recompensas. Também pede ao serviço público de preços da Binance (sem chave) os preços das moedas, para valorizar as operações entre duas moedas. |

Como qualquer site, estes serviços veem o endereço IP do seu dispositivo e podem registar os pedidos de acordo com as respetivas políticas de privacidade. A app nunca lhes envia o seu nome, o seu endereço de e-mail nem qualquer identificador do dispositivo. Os dados que a app descarrega da sua corretora são guardados apenas como descrito acima.

## O que não faço

- Não recolho, não vendo nem partilho os seus dados.
- Não uso ferramentas de publicidade, análise ou rastreio, nem qualquer código de terceiros que envie dados a quem o criou.
- Não associo os seus dados à sua identidade e não o rastreio em apps ou sites de outras empresas.

Se tiver ativado «Partilhar com programadores» nas definições do iOS, a Apple pode enviar-me relatórios de falhas e estatísticas de utilização anónimos. A Apple controla essa partilha, e pode desativá-la em Definições → Privacidade e segurança → Análise e melhorias.

## As suas opções

- **Apague dados na app** apagando posições ou operações. Apagar a app remove tudo o que ela guardou no seu dispositivo.
- **Desative a sincronização com o iCloud** nas Definições da app. Para apagar os dados que já estão no iCloud, aceda a Definições do iOS → [o seu nome] → iCloud → Gerir armazenamento da conta.
- **Remova uma chave API** limpando o respetivo campo nas Definições da app.

## Crianças

A app não se destina a crianças.

## Os seus direitos

Ao abrigo do RGPD e de leis semelhantes, tem direitos sobre os seus dados pessoais: aceder a eles, corrigi-los, apagá-los e obter uma cópia. Como não detenho nenhum dos seus dados, não tenho nada para entregar nem apagar: está tudo no seu dispositivo e na sua conta iCloud, sob o seu controlo. Para os dados detidos pelos serviços indicados acima, contacte-os diretamente. Também pode apresentar uma reclamação à autoridade de proteção de dados do país onde vive, ou à da Áustria, onde estou sediado: a [Datenschutzbehörde](https://www.dsb.gv.at) (autoridade austríaca de proteção de dados).

## Alterações a esta política

Se esta política mudar, atualizarei esta página e a data no topo. Se uma alteração for importante, também a mencionarei nas notas de versão da app.

## Contacto

moonfolio.support@gmail.com

---

<a id="hu"></a>

# Adatvédelmi irányelvek — Moonfolio

*Utolsó frissítés: 2026. december 21.*

A Moonfolio egy befektetési portfólió követésére szolgáló iPhone-app, amelyet Jorge Garmendia Gutierrez, egyéni fejlesztő („én”) készített. Ez a szabályzat elmagyarázza, mi történik az adataival, amikor az appot és annak widgetjét használja.

## Röviden

- Nem kell fiókot létrehoznia, és az appban nincs reklám, analitika vagy követés.
- Nem üzemeltetek szervert. Az Ön tranzakciói, pozíciói, összegei és kulcsai soha nem jutnak el hozzám.
- A portfóliója az Ön eszközén tárolódik. Ha bekapcsolja az iCloud-szinkronizálást, a saját iCloud-fiókjában is.
- Az árfolyamok megjelenítéséhez az app nyilvános piaci adatszolgáltatásoktól kér le jegyzéseket. Ezek a kérések szimbólumokat tartalmaznak, mennyiségeket vagy összegeket soha.

## Mit tárol az app, és hol

- **Az Ön portfóliója** (pozíciók, tranzakciók, pénzszámlák, limitek és beállítások) az Ön eszközén tárolódik.
- **iCloud-szinkronizálás (nem kötelező).** Ha be van kapcsolva, a portfóliója az Ön privát iCloud-adatbázisában is tárolódik, három beállítás (alapdeviza, pozíciókorlát és adókulcs) pedig az iCloud kulcs-érték tárolójában. Ezeket az adatokat az Apple az Ön Apple-fiókja alatt őrzi. Nekem nincs hozzáférésem. Az [Apple adatvédelmi szabályzata](https://www.apple.com/legal/privacy/) érvényes rájuk.
- **Az API-kulcsok és tokenek** (EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase és Binance) az eszköze Kulcskarikájában tárolódnak. Csak azon az eszközön maradnak: nem szinkronizálódnak az iCloudba, és nem költöznek át új eszközre, és csak ahhoz a szolgáltatáshoz kerülnek elküldésre, amelyhez tartoznak.
- **A widget** a portfólió összesítését egy olyan, az eszközén lévő tárolóból olvassa, amelyet az appal közösen használ.
- **Biztonsági mentés** csak akkor készül, ha Ön exportál egyet, és oda kerül, ahová Ön menti. A mentés egy egyszerű JSON-fájl a teljes portfóliójával, ezért tartsa biztonságos helyen.

## Szolgáltatások, amelyekhez az app csatlakozik

Az app közvetlenül az Ön eszközéről csatlakozik ezekhez a szolgáltatásokhoz. Semmi sem halad át az én szerveremen.

| Szolgáltatás | Mikor | Mit küld az app |
|---|---|---|
| Yahoo Finance | Árfolyamok, árfolyam-előzmények, részvénysplitek, valamint részvények, ETF-ek és alapok keresése | Szimbólumok, kriptovaluták nevei és a keresőbe beírt szöveg |
| EODHD | Csak ha ezt választja árfolyamforrásként | Szimbólumok és az Ön EODHD-kulcsa |
| CoinGecko | Kriptoárfolyamok és kriptokeresés | Coin-azonosítók, pénznemek, a keresőbe beírt szöveg, valamint az Ön kulcsa, ha megadott egyet |
| Frankfurter (az Európai Központi Bank árfolyamai) | Devizaárfolyamok | Pénznemkódok és dátumok |
| OpenFIGI | Brókertől származó fájl importálása | A fájlban szereplő ISIN-ek |
| Trading 212 | Csak ha összekapcsolja a számláját | Az Ön API-kulcsa és titkos kulcsa. Az app letölti a tranzakciós jelentéseit. |
| Interactive Brokers | Csak ha összekapcsolja a számláját | Az Ön Flex tokenje és Query ID-ja. Az app letölti a Flex kivonatát. |
| Kraken | Csak ha összekapcsolja a számláját | Az Ön API-kulcsa, valamint a privát kulcsával készített aláírás (maga a privát kulcs soha nem kerül elküldésre). Az app olvassa a ledger-bejegyzéseit. |
| Bitpanda | Csak ha összekapcsolja a számláját | Az Ön API-kulcsa (api.public.bitpanda.com felé). Az app olvassa a tranzakciós előzményeit. |
| Bitvavo | Csak ha összekapcsolja a számláját | Az Ön API-kulcsa (api.bitvavo.com felé) és a titkos kulcsával készített aláírás (maga a titkos kulcs soha nem kerül elküldésre). Az app olvassa a számlája előzményeit. |
| Coinbase | Csak ha összekapcsolja a számláját | Rövid életű token, amelyet a privát kulcsával írtak alá (api.coinbase.com felé; maga a privát kulcs soha nem kerül elküldésre). Az app olvassa a számláit és azok tranzakcióit. |
| Binance | Csak ha összekapcsolja a számláját | Az Ön API-kulcsa (api.binance.com felé) és a titkos kulccsal készített aláírás (maga a titkos kulcs soha nem kerül elküldésre). Az app olvassa a tranzakcióit, befizetéseit, kifizetéseit és jutalmait. Emellett a Binance nyilvános árfolyam-szolgáltatásától (kulcs nélkül) coinárfolyamokat kér, hogy a két coin közötti tranzakciók értékét kiszámolja. |

Mint bármely weboldal, ezek a szolgáltatások is látják az eszköze IP-címét, és saját adatvédelmi szabályzatuk szerint naplózhatják a kéréseket. Az app soha nem küldi el nekik az Ön nevét, e-mail-címét vagy bármilyen eszközazonosítót. A brókerétől letöltött adatokat az app csak a fent leírt módon tárolja.

## Amit nem teszek

- Nem gyűjtöm, nem adom el és nem osztom meg az adatait.
- Nem használok reklám-, analitikai vagy követőeszközöket, sem olyan harmadik féltől származó kódot, amely adatokat küld a készítőjének.
- Nem kapcsolom össze az adatait az Ön személyazonosságával, és nem követem Önt más cégek appjaiban vagy weboldalain.

Ha az iOS beállításaiban bekapcsolta a „Megosztás az appfejlesztőkkel” lehetőséget, az Apple névtelen összeomlási jelentéseket és használati statisztikákat küldhet nekem. Ezt a megosztást az Apple szabályozza, és Ön kikapcsolhatja a Beállítások → Adatvédelem és biztonság → Elemzés és fejlesztések menüpontban.

## Az Ön lehetőségei

- **Adatok törlése az appban** a pozíciók vagy tranzakciók törlésével. Az app törlése mindent eltávolít, amit az eszközén tárolt.
- **Az iCloud-szinkronizálás kikapcsolása** az app beállításaiban. Az iCloudban már meglévő adatok törléséhez nyissa meg az iOS Beállítások → [az Ön neve] → iCloud → Fióktárhely kezelése menüpontot.
- **API-kulcs eltávolítása** a mezője kiürítésével az app beállításaiban.

## Gyermekek

Az app nem gyermekeknek szól.

## Az Ön jogai

A GDPR (általános adatvédelmi rendelet) és hasonló jogszabályok alapján Önt jogok illetik meg személyes adataival kapcsolatban: hozzáférhet hozzájuk, helyesbítheti és törölheti őket, és másolatot kérhet róluk. Mivel én semmilyen adatát nem tárolom, nincs mit átadnom vagy törölnöm: minden az Ön eszközén és iCloud-fiókjában van, ahol Ön rendelkezik felettük. A fent felsorolt szolgáltatásoknál tárolt adatok ügyében forduljon közvetlenül hozzájuk. Panaszt tehet a lakóhelye szerinti ország adatvédelmi hatóságánál, vagy Ausztriában, ahol székhelyem van, a [Datenschutzbehörde](https://www.dsb.gv.at) (osztrák adatvédelmi hatóság) előtt.

## A szabályzat módosítása

Ha ez a szabályzat megváltozik, frissítem ezt az oldalt és a fenti dátumot. Ha a változás jelentős, az app kiadási megjegyzéseiben is megemlítem.

## Kapcsolat

moonfolio.support@gmail.com

---

<a id="cs"></a>

# Zásady ochrany osobních údajů – Moonfolio

*Poslední aktualizace: 21. prosince 2026*

Moonfolio je aplikace pro iPhone ke sledování investičního portfolia, kterou vytvořil Jorge Garmendia Gutierrez, samostatný vývojář („já“, „mě“). Tyto zásady vysvětlují, co se děje s vašimi daty, když používáte aplikaci a její widget.

## Ve zkratce

- Nemusíte si zakládat žádný účet a aplikace neobsahuje žádné reklamy, analytiku ani sledování.
- Neprovozuji žádný server. Vaše obchody, pozice, částky a klíče se ke mně nikdy nedostanou.
- Vaše portfolio je uloženo ve vašem zařízení. Pokud zapnete synchronizaci s iCloudem, je uloženo také ve vašem vlastním účtu iCloud.
- Kvůli zobrazení cen se aplikace dotazuje veřejných služeb s tržními daty na kotace. Tyto dotazy obsahují symboly, nikdy množství ani částky.

## Co aplikace ukládá a kam

- **Vaše portfolio** (pozice, obchody, hotovostní účty, limity a nastavení) je uloženo ve vašem zařízení.
- **Synchronizace s iCloudem (volitelná).** Když je zapnutá, vaše portfolio se ukládá také do vaší soukromé databáze na iCloudu a tři nastavení (základní měna, limit na pozici a daňová sazba) se ukládají do úložiště klíčů a hodnot na iCloudu. Apple tato data uchovává pod vaším Apple účtem. Já k nim nemám přístup. Platí [zásady ochrany osobních údajů společnosti Apple](https://www.apple.com/legal/privacy/).
- **API klíče a tokeny** pro EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase a Binance jsou uloženy v Klíčence vašeho zařízení. Zůstávají na tomto zařízení: nesynchronizují se na iCloud ani se nepřenášejí na nové zařízení a odesílají se pouze službě, ke které patří.
- **Widget** čte souhrn vašeho portfolia z kontejneru ve vašem zařízení, který sdílí s aplikací.
- **Zálohy** se vytvářejí jen tehdy, když nějakou exportujete, a ukládají se tam, kam zvolíte. Záloha je obyčejný soubor JSON s celým vaším portfoliem, proto ji uchovávejte na bezpečném místě.

## Služby, ke kterým se aplikace připojuje

Aplikace se k těmto službám připojuje přímo z vašeho zařízení. Nic neprochází žádným mým serverem.

| Služba | Kdy | Co aplikace odesílá |
|---|---|---|
| Yahoo Finance | Ceny, historie cen, splity akcií a vyhledávání akcií, ETF a fondů | Symboly, názvy kryptoměn a text, který zadáte do vyhledávání |
| EODHD | Pouze pokud ji zvolíte jako zdroj cen | Symboly a váš klíč EODHD |
| CoinGecko | Ceny kryptoměn a vyhledávání kryptoměn | Identifikátory kryptoměn, měny, text, který zadáte do vyhledávání, a váš klíč, pokud jste ho přidali |
| Frankfurter (kurzy Evropské centrální banky) | Směnné kurzy | Kódy měn a data |
| OpenFIGI | Import souboru od brokera | Kódy ISIN v daném souboru |
| Trading 212 | Pouze pokud připojíte svůj účet | Váš API klíč a secret. Aplikace stahuje vaše výkazy transakcí. |
| Interactive Brokers | Pouze pokud připojíte svůj účet | Váš Flex token a Query ID. Aplikace stahuje váš Flex výpis. |
| Kraken | Pouze pokud připojíte svůj účet | Váš API klíč a podpis vytvořený vaším soukromým klíčem (samotný soukromý klíč se nikdy neodesílá). Aplikace čte vaše záznamy z ledgeru. |
| Bitpanda | Pouze pokud připojíte svůj účet | Váš API klíč (pro api.public.bitpanda.com). Aplikace čte vaši historii transakcí. |
| Bitvavo | Pouze pokud připojíte svůj účet | Váš API klíč (pro api.bitvavo.com) a podpis vytvořený vaším secretem (samotný secret se nikdy neodesílá). Aplikace čte historii vašeho účtu. |
| Coinbase | Pouze pokud připojíte svůj účet | Krátkodobý token podepsaný vaším soukromým klíčem (pro api.coinbase.com; samotný soukromý klíč se nikdy neodesílá). Aplikace čte vaše účty a jejich transakce. |
| Binance | Pouze pokud připojíte svůj účet | Váš API klíč (pro api.binance.com) a podpis vytvořený vaším secretem (samotný secret se nikdy neodesílá). Aplikace čte vaše obchody, vklady, výběry a odměny. Dále se u veřejné cenové služby Binance (bez klíče) dotazuje na ceny mincí, aby mohla ocenit obchody mezi dvěma kryptoměnami. |

Jako každý web i tyto služby vidí IP adresu vašeho zařízení a mohou dotazy zaznamenávat podle svých vlastních zásad ochrany osobních údajů. Aplikace jim nikdy neodesílá vaše jméno, e-mailovou adresu ani žádný identifikátor zařízení. Data, která aplikace stáhne od vašeho brokera, se ukládají pouze tak, jak je popsáno výše.

## Co nedělám

- Neshromažďuji, neprodávám ani nesdílím vaše data.
- Nepoužívám reklamní, analytické ani sledovací nástroje ani žádný kód třetích stran, který odesílá data svému tvůrci.
- Nepropojuji vaše data s vaší identitou a nesleduji vás napříč aplikacemi a weby jiných společností.

Pokud jste v nastavení iOS zapnuli „Sdílet s vývojáři aplikací“, může mi Apple posílat anonymní hlášení o pádech a statistiky používání. Toto sdílení řídí Apple a můžete ho vypnout v Nastavení → Soukromí a zabezpečení → Analýza a vylepšení.

## Vaše možnosti

- **Smažte data v aplikaci** smazáním pozic nebo obchodů. Smazáním aplikace odstraníte vše, co uložila ve vašem zařízení.
- **Vypněte synchronizaci s iCloudem** v Nastavení aplikace. Chcete-li smazat data, která už jsou na iCloudu, přejděte do Nastavení iOS → [vaše jméno] → iCloud → Spravovat úložiště účtu.
- **Odstraňte API klíč** vymazáním jeho pole v Nastavení aplikace.

## Děti

Aplikace není určena dětem.

## Vaše práva

Podle obecného nařízení o ochraně osobních údajů (GDPR) a podobných předpisů máte práva ke svým osobním údajům: právo na přístup k nim, na jejich opravu, výmaz a získání jejich kopie. Protože u sebe nemám žádná vaše data, nemám vám co předat ani vymazat: vše je ve vašem zařízení a ve vašem účtu iCloud, kde je máte pod kontrolou. Ohledně dat, která uchovávají výše uvedené služby, se obracejte přímo na ně. Stížnost můžete podat také u dozorového úřadu pro ochranu osobních údajů v zemi, kde žijete, nebo u úřadu v Rakousku, kde působím: [Datenschutzbehörde](https://www.dsb.gv.at) (rakouský Úřad pro ochranu osobních údajů).

## Změny těchto zásad

Pokud se tyto zásady změní, aktualizuji tuto stránku a datum nahoře. Pokud bude změna důležitá, zmíním ji také v poznámkách k vydání aplikace.

## Kontakt

moonfolio.support@gmail.com

---

<a id="sk"></a>

# Zásady ochrany súkromia – Moonfolio

*Posledná aktualizácia: 21. decembra 2026*

Moonfolio je apka pre iPhone na sledovanie investičného portfólia, ktorú vytvoril Jorge Garmendia Gutierrez, samostatný vývojár („ja“). Tieto zásady vysvetľujú, čo sa deje s vašimi údajmi, keď používate apku a jej widget.

## Stručne

- Nemusíte si vytvárať žiadny účet a apka nemá reklamy, analytiku ani sledovanie.
- Neprevádzkujem žiadny server. Vaše transakcie, pozície, sumy a kľúče sa ku mne nikdy nedostanú.
- Vaše portfólio sa uchováva vo vašom zariadení. Ak zapnete synchronizáciu s iCloudom, uchováva sa aj vo vašom vlastnom účte iCloud.
- Na zobrazenie cien apka žiada o kotácie verejné služby s trhovými údajmi. Tieto požiadavky obsahujú symboly, nikdy nie počty kusov ani sumy.

## Čo apka ukladá a kde

- **Vaše portfólio** (pozície, transakcie, hotovostné účty, limity a nastavenia) sa ukladá vo vašom zariadení.
- **Synchronizácia s iCloudom (voliteľná).** Keď je zapnutá, vaše portfólio sa ukladá aj vo vašej súkromnej databáze iCloud a tri nastavenia (základná mena, strop pozície a sadzba dane) sa ukladajú v úložisku kľúčov a hodnôt iCloudu. Apple tieto údaje uchováva pod vaším Apple účtom. Nemám k nim prístup. Platia [zásady ochrany súkromia spoločnosti Apple](https://www.apple.com/legal/privacy/).
- **API kľúče a tokeny** pre EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase a Binance sa uchovávajú v Kľúčenke vášho zariadenia. Zostávajú na tomto zariadení: nesynchronizujú sa s iCloudom ani sa neprenášajú na nové zariadenie a odosielajú sa iba službe, ku ktorej patria.
- **Widget** číta súhrn vášho portfólia z kontajnera vo vašom zariadení, ktorý zdieľa s apkou.
- **Zálohy** sa vytvárajú iba vtedy, keď nejakú exportujete, a ukladajú sa tam, kam si zvolíte. Záloha je obyčajný súbor JSON s celým vaším portfóliom, preto ju uchovávajte na bezpečnom mieste.

## Služby, ku ktorým sa apka pripája

Apka sa k týmto službám pripája priamo z vášho zariadenia. Nič neprechádza cez žiadny môj server.

| Služba | Kedy | Čo apka odosiela |
|---|---|---|
| Yahoo Finance | Ceny, história cien, splity akcií a vyhľadávanie akcií, ETF a fondov | Symboly, názvy kryptomien a text, ktorý zadáte do vyhľadávania |
| EODHD | Iba ak si ju zvolíte ako zdroj cien | Symboly a váš kľúč EODHD |
| CoinGecko | Ceny kryptomien a vyhľadávanie kryptomien | Identifikátory mincí, meny, text, ktorý zadáte do vyhľadávania, a váš kľúč, ak ste ho pridali |
| Frankfurter (kurzy Európskej centrálnej banky) | Výmenné kurzy | Kódy mien a dátumy |
| OpenFIGI | Import súboru od brokera | Kódy ISIN v danom súbore |
| Trading 212 | Iba ak pripojíte svoj účet | Váš API kľúč a secret. Apka stiahne vaše reporty transakcií. |
| Interactive Brokers | Iba ak pripojíte svoj účet | Váš Flex token a Query ID. Apka stiahne váš Flex výpis. |
| Kraken | Iba ak pripojíte svoj účet | Váš API kľúč a podpis vytvorený vaším súkromným kľúčom (samotný súkromný kľúč sa nikdy neodosiela). Apka číta vaše záznamy z ledgeru. |
| Bitpanda | Iba ak pripojíte svoj účet | Váš API kľúč (pre api.public.bitpanda.com). Apka číta vašu históriu transakcií. |
| Bitvavo | Iba ak pripojíte svoj účet | Váš API kľúč (pre api.bitvavo.com) a podpis vytvorený vaším secretom (samotný secret sa nikdy neodosiela). Apka číta históriu vášho účtu. |
| Coinbase | Iba ak pripojíte svoj účet | Krátkodobý token podpísaný vaším súkromným kľúčom (pre api.coinbase.com; samotný súkromný kľúč sa nikdy neodosiela). Apka číta vaše účty a ich transakcie. |
| Binance | Iba ak pripojíte svoj účet | Váš API kľúč (pre api.binance.com) a podpis vytvorený vaším secretom (samotný secret sa nikdy neodosiela). Apka číta vaše obchody, vklady, výbery a odmeny. Ďalej sa pri verejnej cenovej službe Binance (bez kľúča) pýta na ceny mincí, aby mohla oceniť obchody medzi dvoma kryptomenami. |

Ako každá webová stránka, aj tieto služby vidia IP adresu vášho zariadenia a môžu zaznamenávať požiadavky podľa svojich vlastných zásad ochrany súkromia. Apka im nikdy neodosiela vaše meno, e‑mailovú adresu ani žiadny identifikátor zariadenia. Údaje, ktoré apka stiahne od vášho brokera, sa ukladajú iba tak, ako je opísané vyššie.

## Čo nerobím

- Nezhromažďujem, nepredávam ani nezdieľam vaše údaje.
- Nepoužívam reklamu, analytické ani sledovacie nástroje ani žiadny kód tretích strán, ktorý odosiela údaje svojmu tvorcovi.
- Nespájam vaše údaje s vašou identitou a nesledujem vás v apkách ani na webových stránkach iných spoločností.

Ak ste v nastaveniach iOS zapli možnosť „Zdieľať s vývojármi apiek“, Apple mi môže posielať anonymné hlásenia o zlyhaniach a štatistiky používania. Toto zdieľanie riadi Apple a môžete ho vypnúť v Nastaveniach → Súkromie a bezpečnosť → Analýza a vylepšenia.

## Vaše možnosti

- **Vymažte údaje v apke** vymazaním pozícií alebo transakcií. Vymazaním apky sa odstráni všetko, čo uložila vo vašom zariadení.
- **Vypnite synchronizáciu s iCloudom** v Nastaveniach apky. Ak chcete vymazať údaje, ktoré už sú v iCloude, prejdite do Nastavení iOS → [vaše meno] → iCloud → Spravovať úložisko účtu.
- **Odstráňte API kľúč** vymazaním jeho poľa v Nastaveniach apky.

## Deti

Apka nie je určená deťom.

## Vaše práva

Podľa všeobecného nariadenia o ochrane údajov (GDPR) a podobných zákonov máte práva týkajúce sa vašich osobných údajov: právo na prístup k nim, ich opravu, vymazanie a získanie ich kópie. Keďže neuchovávam žiadne vaše údaje, nemám vám čo odovzdať ani vymazať: všetko je vo vašom zariadení a vo vašom účte iCloud, kde ich máte pod kontrolou. V prípade údajov, ktoré uchovávajú vyššie uvedené služby, sa obráťte priamo na ne. Sťažnosť môžete podať aj dozornému orgánu pre ochranu údajov v krajine, kde žijete, alebo v Rakúsku, kde sídlim: [Datenschutzbehörde](https://www.dsb.gv.at) (rakúsky úrad na ochranu osobných údajov).

## Zmeny týchto zásad

Ak sa tieto zásady zmenia, aktualizujem túto stránku a dátum v jej hornej časti. Ak pôjde o dôležitú zmenu, uvediem ju aj v poznámkach k vydaniu apky.

## Kontakt

moonfolio.support@gmail.com

---

<a id="pl"></a>

# Polityka prywatności — Moonfolio

*Ostatnia aktualizacja: 21 grudnia 2026*

Moonfolio to aplikacja na iPhone’a do śledzenia portfela inwestycyjnego. Jej twórcą jest Jorge Garmendia Gutierrez, niezależny deweloper („ja”). Niniejsza polityka wyjaśnia, co dzieje się z twoimi danymi, gdy korzystasz z aplikacji i jej widżetu.

## W skrócie

- Nie trzeba zakładać konta, a aplikacja nie zawiera reklam, analityki ani śledzenia.
- Nie prowadzę żadnego serwera. Twoje transakcje, pozycje, kwoty i klucze nigdy do mnie nie trafiają.
- Twój portfel jest przechowywany na twoim urządzeniu. Jeśli włączysz synchronizację iCloud, jest on przechowywany również na twoim własnym koncie iCloud.
- Aby wyświetlać ceny, aplikacja pobiera notowania z publicznych serwisów danych rynkowych. Te zapytania zawierają symbole, nigdy ilości ani kwoty.

## Co aplikacja przechowuje i gdzie

- **Twój portfel** (pozycje, transakcje, konta gotówkowe, limity i ustawienia) jest przechowywany na twoim urządzeniu.
- **Synchronizacja iCloud (opcjonalna).** Gdy jest włączona, twój portfel jest przechowywany również w twojej prywatnej bazie danych iCloud, a trzy ustawienia (waluta bazowa, limit na pozycję i stawka podatku) w magazynie klucz–wartość iCloud. Apple przechowuje te dane w ramach twojego konta Apple. Nie mam do nich dostępu. Obowiązuje [polityka prywatności Apple](https://www.apple.com/legal/privacy/).
- **Klucze API i tokeny** do EODHD, CoinGecko, Trading 212, Interactive Brokers, Kraken, Bitpanda, Bitvavo, Coinbase i Binance są przechowywane w pęku kluczy na twoim urządzeniu. Pozostają na tym urządzeniu: nie są synchronizowane z iCloud ani przenoszone na nowe urządzenie, i są wysyłane wyłącznie do usługi, do której należą.
- **Widżet** odczytuje podsumowanie twojego portfela z kontenera na twoim urządzeniu, który współdzieli z aplikacją.
- **Kopie zapasowe** są tworzone tylko wtedy, gdy je eksportujesz, i zapisywane w wybranym przez ciebie miejscu. Kopia zapasowa to zwykły plik JSON z całym twoim portfelem, więc przechowuj ją w bezpiecznym miejscu.

## Usługi, z którymi łączy się aplikacja

Aplikacja łączy się z tymi usługami bezpośrednio z twojego urządzenia. Nic nie przechodzi przez mój serwer.

| Usługa | Kiedy | Co wysyła aplikacja |
|---|---|---|
| Yahoo Finance | Ceny, historia cen, splity akcji oraz wyszukiwanie akcji, ETF-ów i funduszy | Symbole, nazwy kryptowalut oraz tekst wpisany w wyszukiwarce |
| EODHD | Tylko jeśli wybierzesz ją jako źródło cen | Symbole i twój klucz EODHD |
| CoinGecko | Ceny kryptowalut i wyszukiwanie kryptowalut | Identyfikatory kryptowalut, waluty, tekst wpisany w wyszukiwarce oraz twój klucz, jeśli go dodasz |
| Frankfurter (kursy Europejskiego Banku Centralnego) | Kursy walutowe | Kody walut i daty |
| OpenFIGI | Import pliku od brokera | Numery ISIN z tego pliku |
| Trading 212 | Tylko jeśli połączysz swoje konto | Twój klucz API i sekret. Aplikacja pobiera twoje raporty transakcji. |
| Interactive Brokers | Tylko jeśli połączysz swoje konto | Twój token Flex i Query ID. Aplikacja pobiera twój wyciąg Flex. |
| Kraken | Tylko jeśli połączysz swoje konto | Twój klucz API oraz podpis utworzony kluczem prywatnym (sam klucz prywatny nigdy nie jest wysyłany). Aplikacja odczytuje twoje wpisy z ledgera. |
| Bitpanda | Tylko jeśli połączysz swoje konto | Twój klucz API (do api.public.bitpanda.com). Aplikacja odczytuje twoją historię transakcji. |
| Bitvavo | Tylko jeśli połączysz swoje konto | Twój klucz API (do api.bitvavo.com) i podpis wykonany twoim sekretem (sam sekret nigdy nie jest wysyłany). Aplikacja odczytuje historię twojego konta. |
| Coinbase | Tylko jeśli połączysz swoje konto | Krótkotrwały token podpisany twoim kluczem prywatnym (do api.coinbase.com; sam klucz prywatny nigdy nie jest wysyłany). Aplikacja odczytuje twoje konta i ich transakcje. |
| Binance | Tylko jeśli połączysz swoje konto | Twój klucz API (do api.binance.com) i podpis wykonany twoim sekretem (sam sekret nigdy nie jest wysyłany). Aplikacja odczytuje twoje transakcje, wpłaty, wypłaty i nagrody. Pyta też publiczną usługę cen Binance (bez klucza) o ceny monet, aby wycenić transakcje między dwiema kryptowalutami. |

Jak każda strona internetowa, usługi te widzą adres IP twojego urządzenia i mogą rejestrować zapytania zgodnie z własnymi politykami prywatności. Aplikacja nigdy nie wysyła im twojego imienia i nazwiska, adresu e-mail ani żadnego identyfikatora urządzenia. Dane pobrane przez aplikację od twojego brokera są przechowywane wyłącznie w sposób opisany powyżej.

## Czego nie robię

- Nie zbieram, nie sprzedaję i nie udostępniam twoich danych.
- Nie używam narzędzi reklamowych, analitycznych ani śledzących ani żadnego kodu stron trzecich, który wysyła dane swojemu twórcy.
- Nie łączę twoich danych z twoją tożsamością i nie śledzę cię w aplikacjach ani na stronach internetowych innych firm.

Jeśli w ustawieniach iOS włączono opcję „Udostępniaj twórcom aplikacji”, Apple może przesyłać mi anonimowe raporty o awariach i statystyki użytkowania. Apple kontroluje to udostępnianie, a możesz je wyłączyć w Ustawienia → Prywatność i ochrona → Analityka i ulepszenia.

## Twoje wybory

- **Usuń dane w aplikacji**, usuwając pozycje lub transakcje. Usunięcie aplikacji usuwa wszystko, co przechowywała na twoim urządzeniu.
- **Wyłącz synchronizację iCloud** w Ustawieniach aplikacji. Aby usunąć dane, które są już w iCloud, przejdź do Ustawienia iOS → [twoje imię i nazwisko] → iCloud → Zarządzaj miejscem na koncie.
- **Usuń klucz API**, czyszcząc jego pole w Ustawieniach aplikacji.

## Dzieci

Aplikacja nie jest skierowana do dzieci.

## Twoje prawa

Na mocy RODO i podobnych przepisów przysługują ci prawa do twoich danych osobowych: prawo dostępu do nich, ich sprostowania, usunięcia oraz uzyskania ich kopii. Ponieważ nie przechowuję żadnych twoich danych, nie mam czego przekazać ani usunąć: wszystkie znajdują się na twoim urządzeniu i na twoim koncie iCloud, gdzie masz nad nimi kontrolę. W przypadku danych przechowywanych przez wymienione wyżej usługi skontaktuj się z nimi bezpośrednio. Możesz też złożyć skargę do organu ochrony danych w kraju zamieszkania lub do organu w Austrii, gdzie mam siedzibę: [Datenschutzbehörde](https://www.dsb.gv.at) (austriacki organ ochrony danych osobowych).

## Zmiany niniejszej polityki

Jeśli ta polityka się zmieni, zaktualizuję tę stronę i datę na górze. Jeśli zmiana będzie istotna, wspomnę o niej również w informacjach o wersji aplikacji.

## Kontakt

moonfolio.support@gmail.com
