Balls and their Admirers
Formålet med denne opgave er at simulere mange bevægelige objekter (bolde), der “beundrer” hinanden ved at følge en tilfældig anden bold på skærmen. Programmet er skrevet i C og bruger raylib-biblioteket til at håndtere grafikken.
Hver bold har en række egenskaber: position (posx, posy), hastighed (velx, vely), radius, farve og en pointer til en anden bold, som den følger. Alle bolde initialiseres med tilfældige værdier for position, hastighed, farve og størrelse, samt en tilfældig "leder", de bevæger sig imod (dog ikke sig selv).
Simulationen kører som en uendelig løkke, hvor hver frame opdaterer:
Hvilken retning bolden skal bevæge sig (så den nærmer sig sin leder).

Boldens position ud fra dens hastighed.

Tegning af alle bolde på skærmen ved hjælp af DrawCircle().

For at holde bevægelsen kontinuerlig “wrap’er” positionerne rundt på skærmen – hvis en bold bevæger sig udenfor kanten, dukker den op på den modsatte side.
Der bruges raylib’s funktioner som InitWindow(), SetTargetFPS(), BeginDrawing() og EndDrawing() til at skabe og opdatere vinduet i realtid.
Resultatet er en farverig, dynamisk animation, hvor 100 bolde bevæger sig i forskellige retninger og konstant justerer sig efter hinanden. 

Opgaven demonstrerer forståelse for:
- Strukturer i C (struct med flere felter)

- Pointers (en bold “peger” på en anden)

- Tilfældighedsgenerering

- Grafisk programmering med raylib

- Simulation af bevægelse over tid
