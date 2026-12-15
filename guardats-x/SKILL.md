---
name: guardats-x
description: "Repassa els guardats (bookmarks) d'X nous i actualitza el doc Caixa d'eines · Guardats d'X."
whenToUse: "Activar quan l'Adrià digui 'repassa els guardats', 'resum dels guardats' o /guardats-x."
---

# Repassar guardats d'X → Caixa d'eines

Objectiu: llegir els guardats nous d'X (@agendatgn), filtrar-los pels projectes de l'Adrià i actualitzar el doc únic **Caixa d'eines · Guardats d'X** (https://claude.ai/code/artifact/2136ba0f-0da7-44a8-903a-7ed088af645c). Respon sempre en català, curt i directe. Prioritza el que sigui gratuït, simple i útil.

## 1. Llegir l'estat del doc
- Llegeix el doc amb el connector Claude Docs (`read` del project `2136ba0f-0da7-44a8-903a-7ed088af645c`, després el node del cos de la pestanya). Si és llarg, aplana l'XML amb Bash.
- Anota: ids de la Taula mestra, taula Descartats i Historial de revisions; l'enum de la columna Estat (index 0 = En ús, 1 = Per provar, 2 = Idea futura); i tots els enllaços x.com/…/status/… que ja hi són.

## 2. Recollir els guardats nous
- Amb Claude in Chrome, ves a https://x.com/i/bookmarks (pestanya Guardados). L'ordre és el de guardat, més recent primer.
- Amb javascript_tool, fes scroll i recull de cada `article`: URL del post, data, text (`[data-testid="tweetText"]`). Retorna la sortida en trossos petits.
- Para quan trobis un post que ja és al doc: els anteriors són els nous.
- Si un post està tallat, és una llista o el contingut és en un vídeo/imatge, obre'l i llegeix-lo (o mira la captura i les respostes de l'autor per trobar el nom de l'eina o el repo).

## 3. Classificar
Per a cada recurs (un post amb una llista pot donar diverses files):
- **Per provar**: útil ara per a un projecte en marxa (AgendaTGN / Primera Fila, web agendatgn.cat, dashboard, Tarraco Crea, Massa Mare, Danzamaat, La Il·lustríssima, BodegaOS, Observatori Cultural, Notícies Valdeorras, Seadur…).
- **Idea futura**: interessant però no ara.
- **Descartat**: genèric, clickbait, de pagament sense necessitat, redundant amb Claude/Notion/n8n, viola normes de plataformes, o duplicat. Sempre amb el motiu.
- Marca "comprovar preu" o "verificar" si no és clar que sigui gratuït o real.

## 4. Escriure al doc (connector Claude Docs, `update` amb engine prose)
- Files noves a la Taula mestra (`insert` amb `"as":"blocks"`): columnes Recurs · Tipus · Per a què serveix · Projectes · Estat (chip `{"type":"dropdown","attrs":{"enum":"<id enum>","index":N}}`) · Revisió (dd/mm) · Font (text amb mark link al post). Les "Per provar" després de l'última fila Per provar; les "Idea futura" al final de la taula.
- Descartats: files noves just després de la capçalera (Recurs amb enllaç · Motiu · Revisió).
- Historial: una fila nova just després de la capçalera (Data · Guardats revisats · Resultat).
- Genera el JSON amb un script de Python si hi ha moltes files.
- No toquis res més del doc tret que calgui afegir un apunt a una secció temàtica.

## 5. Resum a l'Adrià
En 4-6 línies: quants guardats nous, quants útils/descartats, i els 2-3 més urgents per a projectes en marxa, amb el perquè. Sense repetir tota la taula.
