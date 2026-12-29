# YouTube-koppeling

YouTube laat Claude vaak geen video ophalen. Google heeft zelf een officiële dienst die openbare YouTube-video's mag bekijken en
beluisteren, en die is gratis. Deze koppeling zit ertussen: Claude geeft de link door, Google bekijkt de video, en Claude krijgt een
verslag terug van wat er te zien, te lezen en te horen is. Claude kan daarna ook gericht laten kijken, bijvoorbeeld naar één moment.

Je merkt er weinig van: je deelt een YouTube-video zoals elke andere. Claude probeert eerst zelf te kijken, en alleen als YouTube
dat weigert, kijkt Google.

## Aanzetten

1. Open je eigen instelpagina. Die link kreeg je van Claude, en Claude geeft hem ook als je een YouTube-video deelt en de koppeling
   nog niet aanstaat.
2. Tik op **Open Google AI Studio**, log in, ga akkoord met de voorwaarden en kopieer je sleutel. Vul geen betaalkaart in.
3. Plak de sleutel op de instelpagina en tik op **Bewaar en test**.

Op dezelfde pagina kun je de sleutel later wissen of vervangen. Plak hem nooit in een chat.

## Goed om te weten

- Alleen openbare video's. Privé, verborgen of met leeftijdscontrole gaat niet.
- Een antwoord duurt meestal 10 tot 40 seconden. Verschillende modellen van Google kijken tegelijk: een paar goede en een vlug. Hebben
  de goede het te druk, dan krijg je het verslag van het vlugge. Dat geeft iets minder details.
- Google geeft per dag een gratis tegoed: 20 beurten per goed model, en samen hooguit 8 uur YouTube-video. Een korte video kost er
  meestal 2 tot 5. Zijn de goede modellen op, dan doet het vlugge verder. Rond 9 uur 's ochtends begint alles opnieuw.
- Namen die alleen uitgesproken worden, kan Google verkeerd spellen. Er staat dan "spelling onzeker" bij.
- In de [voorwaarden](https://ai.google.dev/gemini-api/terms) vraagt Google dat je minstens 18 jaar bent en dat je er zelf iets mee
  bouwt. Voor een app met andere gebruikers in Europa eist Google de betaalde versie. Gebruik de sleutel dus alleen voor jezelf.
- Google krijgt de link van de video en de vraag, verder niets. De sleutel staat versleuteld in je eigen Cloudflare-account.
- Het adres van de instelpagina is geheim, en het zit in jouw eigen `video-lezer.skill`. Deel die twee dus met niemand. In deze repo
  staan ze niet.

## Zelf plaatsen op een ander Cloudflare-account

1. Maak een KV-opslag en een Worker met [`worker.js`](worker.js). Koppel de opslag als `OPSLAG`.
2. Voeg een geheim `CODE` toe: een willekeurige reeks van minstens 24 letters en cijfers. Het adres wordt dan
   `https://<naam>.<jouw-subdomein>.workers.dev/<CODE>`.
3. Zet dat adres in `video-lezer/scripts/koppeling.json`, als `{"adres": "https://..."}`, en pak de map `video-lezer` opnieuw in als
   `video-lezer.skill`.

## Wat getest is

Op 29 december 2026, bij de echte Google:

- Volledige verslagen van video's van 19 seconden, 55 seconden, 3:33 en 18:40, klaar in 11 tot 41 seconden. Een lezing van een uur, met
  alleen het vlugge model: 18 seconden.
- Nagekeken naast een eigen uitschrijving van dezelfde video's: de tijden, de tekst in beeld en de uitspraken klopten, op een naam en
  een paar gemompelde woorden na.
- Een gerichte vraag over tien seconden uit een video, en een video die niet bestaat.
- Het hele verloop in Claude, van gedeelde link tot antwoord en notitie: 22 en 39 seconden.

Met een nagebootste Google: elke foutmelding die Google beschrijft, een model dat blijft hangen, een verbinding die halverwege wegvalt
en een dagtegoed dat op is.
