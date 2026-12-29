# Video-lezer

Deel een video met Claude, en Claude bekijkt en beluistert hem helemaal. Je krijgt meteen te horen wat erin zit, en Claude
onthoudt de video voor later.

**Zo gebruik je het:** druk bij een video op **Delen → Claude → versturen**. Meer is het niet.

Daarna kun je gewoon verder praten, ook dagen later in een ander gesprek:

- "Pas dit toe bij Vibin."
- "Maak dit, maar dan voor mijn volleybalploeg."
- "Wat had ik ook alweer nodig voor dat recept van die reel?"

## Eén keer instellen

1. **Skill toevoegen.** Download [`video-lezer.skill`](video-lezer.skill) en voeg het toe op
   [claude.ai → Customize → Skills](https://claude.ai/customize/skills/yours) met **Add → Upload skill**. Kreeg je van Claude een
   eigen `video-lezer.skill`, met jouw YouTube-koppeling erin, gebruik dan dat bestand.
2. **Internet aanzetten.** Ga naar [Settings → Capabilities](https://claude.ai/settings/capabilities), zet bij code en bestanden
   **Use the internet while making files** aan en kies bij **Allowed websites → Manage** voor **Any website**. Zonder deze stap
   mag Claude de video niet ophalen.
3. **Google Drive koppelen**, als dat nog niet zo is. Daar komt je videogeheugen: een map `Video-geheugen` met per video één
   notitie. Vraagt Claude de eerste keer om toestemming, kies dan voor altijd toestaan.
4. **YouTube aanzetten.** Dit hoeft alleen als je YouTube-video's wilt delen. Je hebt er een gratis sleutel van Google voor nodig:
   zie [YouTube-koppeling](youtube-koppeling/README.md).

## Wat werkt en wat niet

| | |
|---|---|
| Werkt goed | TikTok, Instagram (reels, berichten, fotoreeksen), Facebook, X |
| Werkt ook | Pinterest, LinkedIn, Twitch-clips, Dailymotion, Imgur, 9gag, Streamable, Loom, VK, Bilibili, TED, SoundCloud, en veel andere sites |
| Lukt soms | **YouTube**: dat houdt vaak verzoeken vanuit datacenters tegen. Met de [YouTube-koppeling](youtube-koppeling/README.md) bekijkt Google de video dan voor Claude. Zonder koppeling krijg je alleen titel, maker en stilstaande beelden |
| Werkt niet | alles waarvoor je ingelogd moet zijn: privéaccounts, verhalen (stories), en ook Reddit en Vimeo |

Instagram zet vreemde bezoekers af en toe even op pauze. Een kwartiertje later lukt het dan weer.

Dit is getest op 29 december 2026. Platforms veranderen vaak iets, dus dit kan verschuiven. De downloader haalt daarom altijd de
nieuwste versie van zichzelf op.

## Wat het kost en waar je gegevens blijven

Het is gratis. Je hebt alleen je eigen Claude-abonnement nodig, en voor de YouTube-koppeling een gratis sleutel van Google. De video
wordt opgehaald en verwerkt op de tijdelijke machine van Claude zelf, ook het uitschrijven van het geluid. Alleen de notitie gaat
naar je eigen Google Drive. Volgcodes uit gedeelde links worden niet bewaard. Bekijkt Google een YouTube-video, dan krijgt Google
alleen de link van die video en de vraag die erbij hoort.

## Hoe het in elkaar zit

```
video-lezer/
  SKILL.md            wat Claude doet: bekijken, antwoorden, onthouden, toepassen
  scripts/video.py    het werk: video ophalen, beelden kiezen, geluid uitschrijven
video-lezer.skill     dezelfde map, ingepakt om toe te voegen aan Claude
youtube-koppeling/
  worker.js           klein programma op je eigen Cloudflare-account, dat Google naar een YouTube-video laat kijken
```

- Ophalen: [yt-dlp](https://github.com/yt-dlp/yt-dlp), zonder inloggen en zonder omwegen langs blokkades.
- Beelden: ffmpeg. Elk shot komt minstens één keer in beeld, met de tijd erboven.
- Geluid: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) met Parakeet (25 Europese talen, ook Nederlands) en Whisper voor
  de andere talen. Er wordt ook geluisterd naar muziek, tempo en geluiden.
- YouTube: lukt ophalen niet, dan vraagt het script een verslag aan Google, via de officiële dienst (Gemini API).

Los uitproberen kan met `python3 video-lezer/scripts/video.py bekijk '<link>'`.
