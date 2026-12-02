---
title: Lærerveiledning - Installere Halison Code
author: Tor Einar Enne
language: nb
---


# Om oppgaven {.activity}

Dette er en veiledning for den voksne som gjør maskinene klare. Elevene trenger
ikke installere selv. Halison Code er en mod til Minecraft Java Edition som gir
elevene en robot de programmerer i nettleseren. Veiledningen går gjennom
nedlasting av Halison Code-filen, installasjon av en modlaster (Fabric eller
NeoForge), og en test i en ny verden.

## Oppgaven passer til: {.check}

__Fag__: Programmering, teknologi (for den som forbereder undervisningen)

__Anbefalte trinn__: Gjøres av lærer eller annen voksen. Kurset ellers passer
for 5. til 10. trinn.

__Tema__: Installasjon, modlaster, Minecraft

__Nivå__: 1

__Tidsbruk__: Omtrent ti minutter per maskin. Regn med mer første gang, og når
mange maskiner laster ned samtidig.

## Kompetansemål {.challenge}

Kompetansemål er ikke knyttet til denne oppgaven. Den er en praktisk
forberedelse til kurset. Hent eventuelle mål fra [læreplanverket på
udir.no](https://www.udir.no/laring-og-trivsel/lareplanverket/) for oppgavene
som følger.

## Forslag til læringsmål {.challenge}

Oppgaven er for den voksne, så den har ikke egne læringsmål for elevene. Er
dette en del av en undervisning for eldre elever, kan de ha disse målene:

- [ ] Eleven kan forklare hva en modlaster er.

- [ ] Eleven kan finne mappa `mods` og legge en mod i den.

## Forslag til vurderingskriterier {.challenge}

Ikke aktuelt for elevene. For den voksne: alle maskiner starter Minecraft med
modlasteren, og `/robot spawn` og `/halisoncode` virker.

## Forutsetninger og utstyr {.challenge}

- [ ] __Spill__: Minecraft Java Edition. Halison Code virker ikke i Bedrock,
  Education Edition, på mobil, nettbrett eller konsoll. Eleven trenger en konto
  som eier spillet, eller du kan bruke én felles konto etter lokale regler.

- [ ] __Versjoner__: Halison Code 0.1.0 virker med Minecraft 1.21.1 til 1.21.11
  og 26.1 til 26.3. Sjekk spillerveiledningen for gjeldende versjoner før du
  laster ned.

- [ ] __Modlaster__: Fabric Loader (med Fabric API) eller NeoForge. Veiledningen
  sier at Fabric Loader må være 0.20.1 eller nyere, og angir minste
  NeoForge-versjon for hver Minecraft-versjon. Sjekk den nåværende teksten.

- [ ] __Java__: Den vanlige Minecraft Launcher følger med riktig Java. Brukes en
  annen launcher som MultiMC, må du velge Java selv, se kurset Test moden med
  MultiMC.

- [ ] __Maskin__: Windows, macOS eller Linux. Oppgaven oppgir ikke krav til
  minne. Minecraft er avhengig av et par GB ledig minne, så test på en
  representativ maskin.

- [ ] __Nettleser__: Chrome, Edge eller Firefox. Editoren åpnes i nettleseren og
  lenken virker bare på maskinen der Minecraft kjører.

- [ ] __Tilgang__: Rettigheter til å installere programmer og skrive i
  `.minecraft`. Skolens IT må ofte hjelpe til.


# Fremgangsmåte {.activity}

## Før timen {.check}

- [ ] Installer alle maskiner på forhånd, og prøv `/robot spawn` og
  `/halisoncode` på hver av dem.

- [ ] Bruk samme Minecraft-versjon og samme Halison Code-fil overalt. Ulike
  versjoner kan ikke spille sammen.

- [ ] Hvis du har et nettverk som blokkerer nettsider, sjekk at nettleseren på
  maskinen kan åpne editoren når `/halisoncode` er skrevet.

## Steg 1: Filene {.check}

- [ ] Halison Code-filen heter
  `halisoncode-<modlaster>-<minecraftversjon>-...jar`. Velg filen som matcher
  både modlaster og versjon.

- [ ] Last ned fra utgivelsessida til Halison Code på GitHub, under Assets.

## Steg 2: Modlaster {.check}

- [ ] Følg installasjonsprogrammet for modlasteren. Trinnene står i
  spillerveiledningen til Halison Code.

- [ ] Start profilen modlasteren lager i Minecraft Launcher én gang, så mappa
  `mods` blir laget.

## Steg 3: Mappa mods {.check}

- [ ] Windows: `%appdata%\.minecraft\mods`. macOS og Linux har egne stier, som
  står i oppgaven.

- [ ] Fabric trenger Fabric API i tillegg, i samme mappe. NeoForge trenger det
  ikke.

## Steg 4: Test {.check}

- [ ] Lag en ny verden i Kreativ, helst Flat. Da ser eleven roboten tydelig, og
  den får blokker gratis.

- [ ] Skriv `/robot spawn` og trykk `H`. Se at roboten kommer og at editoren
  åpnes.

## Vanlige problemer {.protip}

- Programmene er borte: de lagres i nettleseren på maskinen eleven brukte.
  Åpne editoren i samme nettleser, eller hent inn `.mkcd`-filen eleven lagret
  med `Hent inn` på startsiden. På maskiner som nullstilles, må elevene lagre
  prosjektet som fil før timen slutter.

- Roboten står stille etter at eleven byttet vindu: Minecraft er på pause. Trykk
  `Fortsett spill`. Fra Halison Code 0.1.0 går nye verdener ikke på pause når
  vinduet mister fokus. I en eldre verden slår
  `/gamerule halisoncode:pause_on_lost_focus false` det av for hele verdenen.

- Chatkommandoen virker ikke: programmet må kjøre og editoren stå åpen. Trykk
  `Kjør` i editoren før eleven bytter til Minecraft.

- `/halisoncode` finnes ikke: Halison Code er ikke lastet. Sjekk at filen ligger
  i `mods` og at riktig profil er startet.

- "Editor link expired": Minecraft er startet på nytt. Skriv `/halisoncode` på
  nytt.

- "Not in a world": åpne en verden først.

- "... er ikke lastet" ("is not loaded"): skriv `/robot spawn`, eller gå nærmere
  roboten.

- Roboten venter og loggen sier at Minecraft er pauset: lukk pausemenyen.

- Feil filversjon: filnavnet må matche både modlaster og Minecraft-versjon.


## I klasserommet {.tip}

- Vil du at elevene bare skal bygge på et bestemt område, legg ut en
  `Deny`-blokk. Over den bygger ikke elever uten byggerett, og heller ikke
  robotene deres. Med spilleregelen `halisoncode:protect_world` kan de bare
  bygge over `Allow`-blokker. En `Border`-blokk gjør hele søylen til en usynlig
  vegg. Operatører gir byggerett med `/halisoncode builder add <navn>`.

- `/gamerule halisoncode:enabled false` slår av Halison Code i en verden uten å
  fjerne moden. Programmene stopper, og robotene blir stående.

- Har klassen laget prosjekter i MakeCode for Minecraft (Minecraft Education),
  kan de åpnes i editoren: `Hent inn` tar en `.mkcd`-fil eller en delt lenke.
  Prosjektet åpnes i JavaScript, og linjer med kall Halison Code ikke kjenner
  ennå, får en kommentar.


# Variasjoner {.activity}

- La en eldre elev eller en voksen i klubben installere selv som en introduksjon
  til modder og modlastere.

- La en elev lage en egen sjekkliste for installasjonen og teste den på en annen
  maskin.

- Se kurset Test moden med MultiMC hvis dere vil ha flere instanser på samme
  maskin.


# Eksterne ressurser {.activity}

- [Halison Code på GitHub](https://github.com/halisonworks/mod-halisoncode):
  kode og utgivelser.

- [Veiledning for
  spillere](https://github.com/halisonworks/mod-halisoncode/blob/develop/docs/player/guide-nb.md):
  installasjon og alle robotkommandoer.

- [Fabric](https://fabricmc.net/use/installer/): installasjonsprogram.

- [NeoForged](https://neoforged.net/): installasjonsprogram.
