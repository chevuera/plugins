# Schrijfhoek

Een Claude Code-plugin met één skill, `schrijven`: een vriendelijke schrijfcoach voor **Jadah (8)** en **Gyanna (9)**. Samen schrijven ze brieven, kaartjes, gedichten, versjes, verhaaltjes, dagboekbladzijden en meer, in het Nederlands.

## Hoe het werkt

- Het kind schrijft zelf; de coach helpt met ideeën, rijmwoorden, een begin of een zachte spellingtip.
- Taal en tempo passen bij 8 of 9 jaar.
- Altijd eerst een compliment, daarna hoogstens drie verbeterpunten.
- Geen adressen, telefoonnummers, scholen of achternamen in teksten.
- Afgeronde teksten kunnen worden opgeslagen in de map `schrijfhoek/`, bv. `jadah-brief-aan-oma.md`.

## Gebruik

```
/schrijfhoek:schrijven Jadah brief aan oma
/schrijfhoek:schrijven Gyanna gedicht over de zee
/schrijfhoek:schrijven samen een verhaal
```

Of zeg gewoon: "Ik wil een gedicht schrijven." De skill wordt dan vanzelf geladen.

## Bestanden

```
skills/schrijven/SKILL.md              coachregels, veiligheid, sessiestappen
skills/schrijven/references/brieven.md              brieven en kaartjes
skills/schrijven/references/gedichten.md            gedichten, rijm, rap
skills/schrijven/references/verhalen-en-meer.md     verhalen, dagboek, spelletjes
```
