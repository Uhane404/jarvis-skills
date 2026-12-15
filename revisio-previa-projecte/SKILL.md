---
name: revisio-previa-projecte
description: "Abans de començar o continuar un projecte, bot o automatització de l'Adrià: inventari (inclosa la Caixa d'eines), recerca actual, comparativa i proposta validada amb la solució més simple, robusta i gratuïta."
whenToUse: "Activar quan comenci un projecte nou (bot, automatització, web, flux de contingut, eina interna, publicació), en continuar-ne un amb problema estructural, en revisió periòdica de projectes que depenen d'IA/APIs, o quan l'Adrià digui 'mira-ho a fons', 'abans de començar', 'revisió prèvia', 'quina és la millor manera'."
---

# Revisió prèvia de projecte

**Principi:** no es construeix ni es continua res sense haver mirat abans, amb dades d'avui, quina és la manera més **directa, clara, efectiva, eficient i gratuïta (0 €)** de fer-ho. Millor 30 minuts de revisió que 3 hores apagant focs.

Idioma: català, to informal i concís. Cada fase acaba amb un resultat concret.

## 0 · Quan s'activa

- **Projecte nou**: bot, automatització, web, flux de contingut, eina interna, publicació.
- **Continuar un projecte** quan apareix un problema estructural: quota esgotada, model o API retirats, errors que es repeteixen, execucions massa llargues, massa passos manuals.
- **Revisió periòdica** de projectes actius que depenen d'IA o d'APIs externes.
- Quan l'Adrià diu: "mira-ho a fons", "abans de començar", "revisió prèvia", "quina és la millor manera".

Si és un canvi petit i clar (un text, un bug puntual), **no** cal la revisió completa: n'hi ha prou amb les fases 2.1 i 3 en versió curta.

## 1 · Fitxa del projecte (màx. 8 línies)

Omplir abans de res: **Objectiu**; **Entrada → procés → sortida**; **Freqüència i volum**; **Qui hi intervé**; **On viu**; **Idiomes**; **Restriccions** (0 €, temps, privacitat, marca); **Èxit mesurable**. Si falta una dada essencial, preguntar-la amb **AskUserQuestion** (màx. 1-2 preguntes).

## 2 · Inventari del que ja tenim (abans de buscar fora)

### 2.1 · Caixa d'eines de l'Adrià (SEMPRE el primer pas)

L'Adrià recull eines, repos, skills i estratègies dels seus **guardats d'X** i dels **TikToks i Instagrams** al doc viu **Caixa d'eines · Guardats d'X** → https://claude.ai/code/artifact/2136ba0f-0da7-44a8-903a-7ed088af645c

- Llegir-lo amb el connector **Claude Docs** (`read` del project `2136ba0f-0da7-44a8-903a-7ed088af645c`, després el node del cos; si és llarg, aplanar l'XML amb Bash).
- Revisar la **Taula mestra**: files **En ús** (reaprofitar-les primer), **Per provar** (candidates prioritàries), **Idea futura**; columna **Projectes**; taula **Descartats**.
- Si hi ha guardats nous sense revisar i el projecte ho justifica, proposar abans la skill **guardats-x**.

**Resultat:** llista "de la Caixa d'eines ens serveix: ..." (amb enllaç a la font).

### 2.2 · Resta d'inventari

- **Memòria i projectes de l'Adrià**: llegir el fitxer de l'àrea corresponent (`/areas/...`).
- **Connectors de Cowork disponibles**: Notion, Gmail, Google Calendar, Google Drive, Canva, Hostinger Mail, Claude Docs, navegador, memòria.
- **Capacitats de Cowork**: tasques programades, artifacts publicats, skills, subagents/workflows (només si ho demana explícitament).
- **Eines pròpies**: n8n, Notion, Canva, Telegram + Whisper, WordPress (Hostinger), Obsidian, NotebookLM.
- **GitHub**: repos, workflows, secrets i variables, límits de GitHub Actions.
- **Comptes i claus existents**: no demanar ni mostrar mai claus en clar.
- **Plantilles i actius**: fonts, colors, logos, plantilles de Canva, textos de marca.

**Resultat:** llista curta "tenim / ens falta".

## 3 · Recerca actual (cerca web obligatòria)

Sempre buscar, mai fiar-se de la memòria. Cerques en paral·lel i citar fonts.

### 3.1 · IA (text)
Per cada proveïdor candidat (Gemini, Groq, OpenRouter models free, Mistral, Cerebras, Cloudflare Workers AI…): té pla gratuït avui? cal targeta? noms exactes dels models vigents (preferir àlies `-latest`); límits (crides/minut, dia, tokens/minut); estabilitat (503/429); qualitat per a la tasca i l'idioma (gallec/català); API compatible amb OpenAI?

### 3.2 · Altres peces segons el projecte
Orquestració (GitHub Actions vs Cowork vs Notion vs n8n/Make), imatges, publicació (APIs oficials gratuïtes), fonts de dades (RSS, Google News, APIs públiques), eines de la Caixa d'eines "comprovar preu".

### 3.3 · Verificació ràpida
Comprovar en directe (panell, documentació oficial, una crida de prova) que el model i els límits existeixen.

**Resultat:** taula de dades amb fonts.

## 4 · Comparativa i decisió

Taula de 3-4 opcions màxim: Opció · Cost · Complexitat · Fiabilitat · Límits · Manteniment · Pros · Contres.

Criteris per ordre de pes: 1) **0 €**; 2) **Simplicitat**; 3) **Fiabilitat**; 4) **Qualitat del resultat**; 5) **Manteniment**. A igualtat, preferir el que ja és **En ús**. Repartir la feina segons quota/qualitat.

**Resultat:** UNA recomanació + pla B, justificat en 2-3 línies.

## 5 · Requisits de robustesa (obligatoris)

- **Filtre previ sense IA** (paraules clau, dates, duplicats).
- **Límit de volum i de temps** per execució.
- **Timeouts** curts a totes les crides externes.
- **Errors:** 429 de quota diària → plegar; 429 per minut → esperar un cop; 5xx → reintent curt; 4xx de configuració → plegar a la primera.
- **Fallback automàtic** a una segona IA/proveïdor.
- **Mai crear dades buides** si la IA falla: saltar l'element.
- **Logs visibles en directe** (`PYTHONUNBUFFERED: "1"`), una línia per element.
- **Avís per Telegram** quan alguna cosa falla o s'atura.
- **Configuració fora del codi**: models i paràmetres en `vars`, claus en secrets.
- `timeout-minutes` ajustat a cada workflow.

## 6 · Proposta a l'Adrià i validació

Presentar curt: fitxa del projecte; què aprofitem; taula comparativa + recomanació + pla B; què canvia; **què ha de fer ell** (passos numerats); temps estimat. **No construir res fins que digui que sí.** Si treballa desatès, triar l'opció recomanada, dir-ho a dalt i continuar.

## 7 · Construcció i lliurament

- Fitxers complets i llestos per pujar (no fragments), amb SendUserFile.
- Comprovar sintaxi (`py_compile`, YAML vàlid).
- Pas a pas des del navegador (GitHub web): editar amb el llapis → Ctrl+A → enganxar → Commit; cada fitxer al seu lloc; els `.yml` a `.github/workflows/`.
- Indicar exactament on posar secrets i variables (Settings → Secrets and variables → Actions).

## 8 · Prova i seguiment

- Executar manualment (Run workflow) i revisar el log.
- Comprovar que la destinació (Notion, Telegram…) té dades correctes.
- Revisar la primera execució programada.
- Anotar a la memòria de l'àrea: decisió, models, data de revisió.
- Si una eina de la Caixa d'eines s'ha fet servir o descartat, proposar actualitzar-ne l'**Estat**.

## Lliçons apreses (no repetir)

- **Valdeorras Hoxe (oct. 2026)**: model retirat, reintents llargs amb sleep, logs buits per buffering, fitxers barrejats, fitxes buides a Notion quan la IA fallava, quota esgotada, 503 sense pla B, massa notícies irrellevants, no es va consultar la Caixa d'eines. → Ho cobreixen les fases 2.1, 3 i 5.
