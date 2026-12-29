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
- Google geeft per dag een gratis tegoed, met hooguit 8 uur YouTube-video. Is het op, dan begint het rond 9 uur 's ochtends opnieuw.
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

Op 29 december 2026: de koppeling met een nagebootste Google, met elke foutmelding die Google beschrijft, en de vorm van elke vraag
bij de echte Google. Nog niet getest: een echt verslag, want daarvoor is eerst een sleutel nodig.
