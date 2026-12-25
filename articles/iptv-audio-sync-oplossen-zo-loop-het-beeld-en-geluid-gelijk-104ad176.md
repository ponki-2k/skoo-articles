# IPTV Audio Sync Oplossen: Zo Loop het Beeld en Geluid Gelijk

Audio die niet synchroon loopt met het beeld bij IPTV wordt bijna altijd veroorzaakt door een verkeerde audiodecoder-instelling in uw IPTV-app of door verwerkingsvertragingen op uw Smart TV of geluidsinstallatie. U kunt dit probleem in 90% van de gevallen direct verhelpen door te wisselen van hardware- naar software-audiodecodering of door een handmatige audiodelay in te stellen. Volg de onderstaande stappen om beeld en geluid weer perfect gelijk te krijgen.

## 1. De Audio Delay (Vertraging) Handmatig Aanpassen

Als het geluid steeds exact hetzelfde aantal milliseconden voorloopt of achterloopt op het beeld, is een handmatige correctie de snelste oplossing. Bijna elke geavanceerde mediaspeler biedt deze optie tijdens het afspelen.

1. Open de kanaalstream die uit synchronisatie loopt en druk op de **OK-knop** of tik op het scherm om het bedieningsmenu te openen.
2. Selecteer het pictogram voor **Instellingen** (het tandwiel) of het **Audio-icoon** (de luidspreker).
3. Zoek naar de optie **Audio Delay** of **Audiosynchronisatie**.
4. Pas de waarde aan in stappen van +50 ms (als het geluid te vroeg komt) of -50 ms (als het geluid te laat komt).
5. Druk op bevestigen en controleer de spraak van een presentator of nieuwslezer om te zien of de lippen gelijk lopen.

Helpt dit niet of verspringt de vertraging constant? Dan ligt de oorzaak dieper in het decoderen van het signaal.

## 2. Audio Decoder Wijzigen in uw IPTV Player

Mediaspelers gebruiken standaard de hardwarematige chip van uw apparaat om geluid te verwerken. Als deze chip moeite heeft met de audiocodec van de provider (zoals AAC of Dolby Digital), ontstaat er vertraging.

1. Ga naar het hoofdmenu van uw app (zoals TiviMate, IPTV Smarters Pro of XCIPTV) en open de algemene **Instellingen**.
2. Navigeer naar het menu **Afspelen** (Playback) of **Decoder**.
3. Zoek naar de optie **Audio Decoder**.
4. Verander de instelling van **Hardware (HW)** naar **Software (SW)**.
5. Sluit de app volledig af via het taakbeheer van uw apparaat en start deze opnieuw op.

Softwarematige decodering vraagt iets meer rekenkracht van de processor, maar verwerkt afwijkende geluidssporen vaak zonder tijdsverschil. Voor vragen over de compatibiliteit van afspeellijsten kunt u kijken hoe een [iptv-abonnement](https://iptvabonnementkopeen.nl/iptv-abonnement) wordt opgebouwd.

## 3. Pas de Passthrough-instellingen van uw TV aan

Maakt u gebruik van een soundbar, AV-receiver of een extern audiosysteem via een optische kabel of HDMI-ARC? Dan past de televisie vaak een eigen geluidsbewerking toe (zoals virtuele surround sound) die extra tijd kost.

1. Open het hoofdmenu van uw **Smart TV** (niet de IPTV-app) en kies **Geluid** of **Audio-instellingen**.
2. Zoek naar de optie **Digital Output Audio Format** of **Digitale Geluidsuitvoer**.
3. Zet deze instelling op **Pass Through** of **PCM** in plaats van *Auto* of *Dolby Digital*.
4. Schakel extra geluidsbewerkingsfuncties zoals *Auto Volume*, *Clear Voice* of *TruSurround* uit.

Door de TV het signaal onbewerkt (PCM of Passthrough) door te laten sturen naar uw soundbar, verdwijnt de verwerkingstijd die het geluid vertraagt.

## 4. Pas de Buffergrootte van de App aan

Wanneer uw internetverbinding korte schommelingen vertoont, probeert de IPTV-speler beeldframes op te vangen. Hierdoor kan het videospoor stotteren terwijl het audiospoor doorloopt.

1. Ga in uw IPTV-app naar **Instellingen** en kies **Afspelen**.
2. Zoek de optie **Buffergrootte** (Buffer Size).
3. Verander de waarde van *Geen* of *Klein* naar **Middel** of **Groot** (bijvoorbeeld 5 tot 10 seconden).
4. Herstart de stream.

Door een grotere buffer op te bouwen krijgt het apparaat meer tijd om zowel beeld als geluid tegelijk te verwerken, wat asynchronisatie door netwerkdipjes voorkomt.
