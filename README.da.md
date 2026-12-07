# Braille Gamer

[English](README.md) · [Français](README.fr.md) · Dansk

Spil til et punktdisplay. Braille Gamer gør et punktdisplay og en Raspberry
Pi 3 til en lille spillekonsol for blinde børn og voksne: otte spil, fra at
fange en bold, der falder, og reparere et jernbanespor til at gætte et tal og
rydde et minefelt.

- **Intet at lære.** Sæt displayet og strømmen til. Der er ingen menuer:
  displayet hilser på spilleren ved navn, og det første spil er ét tastetryk
  væk.
- **Én USB-nøgle pr. spiller.** Nøglen indeholder spillerens licens, spil,
  indstillinger og rekorder. Flere spillere deler én enhed, hver med sin nøgle.
- **Også for begyndere.** De enkleste spil kræver ikke, at man kan læse. En
  hjælper vælger, hvilke spil hver spiller ser.
- **Venner kan være med.** Med en skærm eller et fjernsyn i HDMI-porten vises
  det, displayet viser, også på skærmen.
- **Træk bare stikket ud.** Ingen behøver at lukke enheden ned.
- **Dansk, engelsk og fransk**, hver med sin punktskrift.

> Den første version er ikke udgivet endnu. Installationskommandoen nedenfor
> virker fra den første udgivelse.

## Det skal du bruge

- En Raspberry Pi 3 med strømforsyning og et microSD-kort.
- Et punktdisplay, der tilsluttes med USB.
- En USB-nøgle til hver spiller.
- Kun til installationen: internet, et tastatur og en skærm.

## Installation

1. Skriv Raspberry Pi OS Lite til microSD-kortet med Raspberry Pi Imager. Vælg
   et brugernavn og en adgangskode i indstillingerne, og angiv dit wi-fi.
2. Start Pi'en, log ind, og skriv dette på én linje (`da` for dansk; `en` eller
   `fr` for engelsk eller fransk):

   ```bash
   curl -fsSL https://github.com/finnpedersenkazes/braille-gamer-releases/releases/latest/download/install.sh | bash -s -- --autostart --language da
   ```

3. Når der står `Done`, skriv `sudo reboot`.

Efter genstarten starter spillene af sig selv, og microSD-kortet er beskyttet:
strømmen kan tages når som helst.

## En licens til hver spiller

Uden licens kan de to første spil prøves, med eller uden USB-nøgle. En licens
giver en spiller alle spil, sin egen liste over spil og sit navn i hilsenen.
Den gælder for én spiller og én USB-nøgle.

1. Sæt USB-nøglen i enheden. Enheden skriver filen `Brailleshell/Licence.md`
   på nøglen.
2. Åbn filen på en computer. Send dens linjer til sælgeren med spillerens navn
   og institutionen udfyldt.
3. Du modtager den underskrevne licens, nogle få linjer tekst. Gem dem som
   `Brailleshell/Licence.md` på nøglen i stedet for den første fil.
4. Sæt nøglen i enheden. Den hilser på spilleren ved navn, og alle spil er
   der.

## Vælg en spillers spil

Enheden skriver `Brailleshell/Menu.md` på en nøgle med licens. Åbn den på en
computer: `[x]` sætter et spil på spillerens liste, `[ ]` tager det af, og
linjernes rækkefølge er listens rækkefølge.

```markdown
# Menu

- [x] fang
- [x] reparer
- [ ] hop
```

## Opdatering

Kør installationskommandoen to gange med `sudo reboot` efter hver: først med
`--unlock` i stedet for `--autostart --language da`, derefter som den står
ovenfor.

## Licens

Braille Gamer er proprietær software. Copyright (c) 2026 Finn Pedersen. Alle
rettigheder forbeholdes. Dette arkiv indeholder kun udgivelser.
