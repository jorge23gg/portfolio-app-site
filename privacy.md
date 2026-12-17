---
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy — Moonfolio

*Last updated: 17 December 2026* · [Deutsch](#de) · [Español](#es) · [Français](#fr) · [Italiano](#it)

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

---

<a id="de"></a>

# Datenschutzerklärung – Moonfolio

*Zuletzt aktualisiert: 17. Dezember 2026*

Moonfolio ist eine iPhone-App zur Verwaltung eines Anlageportfolios, entwickelt von Jorge Garmendia Gutierrez, einem einzelnen Entwickler („ich“, „mir“, „mich“). Diese Erklärung beschreibt, was mit deinen Daten geschieht, wenn du die App und ihr Widget verwendest.

## Kurz gesagt

- Du musst kein Konto anlegen, und die App enthält keine Werbung, keine Analysen und kein Tracking.
- Ich betreibe keinen Server. Deine Trades, Positionen, Beträge und Schlüssel erreichen mich nie.
- Dein Portfolio wird auf deinem Gerät gespeichert. Wenn du die iCloud-Synchronisierung aktivierst, wird es außerdem in deinem eigenen iCloud-Account gespeichert.
- Um Kurse anzuzeigen, fragt die App öffentliche Marktdatendienste nach Kursen. Diese Anfragen enthalten Symbole, niemals Stückzahlen oder Beträge.

## Was die App speichert und wo

- **Dein Portfolio** (Positionen, Trades, Geldkonten, Limits und Einstellungen) wird auf deinem Gerät gespeichert.
- **iCloud-Synchronisierung (optional).** Ist sie aktiviert, wird dein Portfolio auch in deiner privaten iCloud-Datenbank gespeichert, und drei Einstellungen (Basiswährung, Positionsobergrenze und Steuersatz) werden im Key-Value-Speicher von iCloud abgelegt. Apple verwahrt diese Daten unter deinem Apple Account. Ich habe keinen Zugriff darauf. Es gilt die [Datenschutzrichtlinie von Apple](https://www.apple.com/legal/privacy/).
- **API-Schlüssel und Tokens** für EODHD, CoinGecko, Trading 212 und Interactive Brokers werden im Schlüsselbund deines Geräts gespeichert. Sie werden nicht mit iCloud synchronisiert und nur an den Dienst gesendet, zu dem sie gehören.
- **Das Widget** liest eine Zusammenfassung deines Portfolios aus einem Container auf deinem Gerät, den es mit der App teilt.
- **Backups** werden nur erstellt, wenn du eines exportierst, und dort gespeichert, wo du es festlegst. Ein Backup ist eine einfache JSON-Datei mit deinem gesamten Portfolio, also bewahre es an einem sicheren Ort auf.

## Dienste, mit denen sich die App verbindet

Die App verbindet sich direkt von deinem Gerät aus mit diesen Diensten. Nichts läuft über einen Server von mir.

| Dienst | Wann | Was die App sendet |
|---|---|---|
| Yahoo Finance | Kurse, Kursverlauf, Aktiensplits sowie Suche nach Aktien, ETFs und Fonds | Symbole und den Text, den du in die Suche eingibst |
| EODHD | Nur wenn du es als Kursquelle auswählst | Symbole und deinen EODHD-Schlüssel |
| CoinGecko | Krypto-Kurse und Krypto-Suche | Coin-Kennungen, Währungen, den Text, den du in die Suche eingibst, und deinen Schlüssel, falls du einen hinzugefügt hast |
| Frankfurter (Kurse der Europäischen Zentralbank) | Wechselkurse | Währungscodes und Datumsangaben |
| OpenFIGI | Import einer Datei von einem Broker | Die ISINs in dieser Datei |
| Trading 212 | Nur wenn du dein Konto verbindest | Deinen API-Schlüssel und dein Secret. Die App lädt deine Transaktionsberichte herunter. |
| Interactive Brokers | Nur wenn du dein Konto verbindest | Deinen Flex-Token und deine Query-ID. Die App lädt deinen Flex-Kontoauszug herunter. |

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

*Dernière mise à jour : 17 décembre 2026*

Moonfolio est une app iPhone de suivi de portefeuille d'investissement, créée par Jorge Garmendia Gutierrez, un développeur individuel (« je », « me »). Cette politique explique ce qu'il advient de vos données lorsque vous utilisez l'app et son widget.

## En bref

- Il n'y a aucun compte à créer, et l'app ne contient ni publicité, ni outils d'analyse, ni pistage.
- Je n'exploite aucun serveur. Vos opérations, positions, montants et clés ne me parviennent jamais.
- Votre portefeuille est conservé sur votre appareil. Si vous activez la synchronisation iCloud, il est aussi conservé dans votre propre compte iCloud.
- Pour afficher les cours, l'app demande des cotations à des services publics de données de marché. Ces requêtes contiennent des symboles, jamais des quantités ni des montants.

## Ce que l'app stocke, et où

- **Votre portefeuille** (positions, opérations, comptes de liquidités, limites et réglages) est stocké sur votre appareil.
- **Synchronisation iCloud (facultative).** Lorsqu'elle est activée, votre portefeuille est aussi stocké dans votre base de données iCloud privée, et trois réglages (devise de référence, plafond par position et taux d'imposition) sont stockés dans le stockage clé-valeur d'iCloud. Apple conserve ces données sous votre compte Apple. Je n'y ai pas accès. La [politique de confidentialité d'Apple](https://www.apple.com/legal/privacy/) s'applique.
- **Les clés et jetons d'API** pour EODHD, CoinGecko, Trading 212 et Interactive Brokers sont conservés dans le trousseau de votre appareil. Ils ne sont pas synchronisés avec iCloud et ne sont envoyés qu'au service auquel ils appartiennent.
- **Le widget** lit un résumé de votre portefeuille dans un conteneur de votre appareil qu'il partage avec l'app.
- **Les sauvegardes** ne sont créées que lorsque vous en exportez une, et sont enregistrées à l'emplacement de votre choix. Une sauvegarde est un simple fichier JSON contenant l'intégralité de votre portefeuille : conservez-la donc en lieu sûr.

## Services auxquels l'app se connecte

L'app se connecte directement depuis votre appareil à ces services. Rien ne passe par un serveur qui m'appartienne.

| Service | Quand | Ce que l'app envoie |
|---|---|---|
| Yahoo Finance | Cours, historique des cours, divisions d'actions, et recherche d'actions, d'ETF et de fonds | Les symboles, et le texte que vous saisissez dans la recherche |
| EODHD | Uniquement si vous le choisissez comme source de cours | Les symboles et votre clé EODHD |
| CoinGecko | Cours des cryptomonnaies et recherche de cryptomonnaies | Les identifiants des cryptomonnaies, les devises, le texte que vous saisissez dans la recherche, et votre clé si vous en avez ajouté une |
| Frankfurter (taux de la Banque centrale européenne) | Taux de change | Les codes de devise et les dates |
| OpenFIGI | Import d'un fichier provenant d'un courtier | Les ISIN de ce fichier |
| Trading 212 | Uniquement si vous connectez votre compte | Votre clé API et votre secret API. L'app télécharge vos rapports de transactions. |
| Interactive Brokers | Uniquement si vous connectez votre compte | Votre jeton Flex et votre Query ID. L'app télécharge votre relevé Flex. |

Comme n'importe quel site web, ces services voient l'adresse IP de votre appareil et peuvent journaliser les requêtes conformément à leurs propres politiques de confidentialité. L'app ne leur envoie jamais votre nom, votre adresse e-mail ni aucun identifiant de l'appareil. Les données que l'app télécharge depuis votre courtier sont stockées uniquement de la manière décrite ci-dessus.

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

*Ultimo aggiornamento: 17 dicembre 2026*

Moonfolio è un'app per iPhone per monitorare un portafoglio di investimenti, realizzata da Jorge Garmendia Gutierrez, uno sviluppatore individuale ("io", "me"). Questa informativa spiega che cosa succede ai tuoi dati quando usi l'app e il suo widget.

## In breve

- Non c'è nessun account da creare, e l'app non ha pubblicità, né strumenti di analisi, né tracciamento.
- Non gestisco alcun server. Le tue operazioni, posizioni, importi e chiavi non arrivano mai a me.
- Il tuo portafoglio è conservato sul tuo dispositivo. Se attivi la sincronizzazione con iCloud, è conservato anche nel tuo account iCloud personale.
- Per mostrare i prezzi, l'app richiede le quotazioni a servizi pubblici di dati di mercato. Queste richieste contengono simboli, mai quantità né importi.

## Che cosa memorizza l'app, e dove

- **Il tuo portafoglio** (posizioni, operazioni, conti di liquidità, limiti e impostazioni) è memorizzato sul tuo dispositivo.
- **Sincronizzazione con iCloud (facoltativa).** Quando è attiva, il tuo portafoglio è memorizzato anche nel tuo database privato di iCloud, e tre impostazioni (valuta di base, limite per posizione e aliquota fiscale) sono memorizzate nell'archivio chiave-valore di iCloud. Apple conserva questi dati sotto il tuo Account Apple. Io non vi ho accesso. Si applica l'[informativa sulla privacy di Apple](https://www.apple.com/legal/privacy/).
- **Le chiavi API e i token** per EODHD, CoinGecko, Trading 212 e Interactive Brokers sono conservati nel Portachiavi del tuo dispositivo. Non vengono sincronizzati con iCloud e vengono inviati solo al servizio a cui appartengono.
- **Il widget** legge un riepilogo del tuo portafoglio da un contenitore sul tuo dispositivo che condivide con l'app.
- **I backup** vengono creati solo quando ne esporti uno, e vengono salvati dove scegli tu. Un backup è un semplice file JSON con il tuo intero portafoglio, quindi conservalo in un posto sicuro.

## Servizi a cui l'app si connette

L'app si connette direttamente dal tuo dispositivo a questi servizi. Nulla passa attraverso un mio server.

| Servizio | Quando | Che cosa invia l'app |
|---|---|---|
| Yahoo Finance | Prezzi, storico dei prezzi, frazionamenti azionari e ricerca di azioni, ETF e fondi | Simboli e il testo che digiti nella ricerca |
| EODHD | Solo se lo scegli come fonte dei prezzi | Simboli e la tua chiave EODHD |
| CoinGecko | Prezzi delle criptovalute e ricerca di criptovalute | Identificativi delle monete, valute, il testo che digiti nella ricerca e la tua chiave, se ne hai aggiunta una |
| Frankfurter (tassi della Banca centrale europea) | Tassi di cambio | Codici delle valute e date |
| OpenFIGI | Importazione di un file da un broker | Gli ISIN contenuti in quel file |
| Trading 212 | Solo se colleghi il tuo account | La tua chiave API e il tuo secret. L'app scarica i tuoi report delle transazioni. |
| Interactive Brokers | Solo se colleghi il tuo account | Il tuo token Flex e il Query ID. L'app scarica il tuo estratto conto Flex. |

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
