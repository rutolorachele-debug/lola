---
name: limiti-sessione-cloud
description: Nella sessione cloud (claude.ai/code) Lola non apre il sito Vercel, non legge i link diretti delle anteprime, non cancella rami su GitHub e in Figma non vede le variabili locali; Rachele vuole capirne il perché più avanti
metadata:
  type: project
---

**Cosa.** Limiti visti nella sessione cloud del 2026-11-23/12-11 (non sul
pc di Rachele):
1. **Sito Vercel bloccato:** `otrorumbo.vercel.app` rifiutato dalla rete
   della sessione (proxy, HTTP 403, "host non permesso"). Non posso
   controllare il sito online né le anteprime: verifico in locale
   (`npm run dev` + Chrome a misura iPhone) e Rachele guarda online.
2. **Link diretto delle anteprime Vercel:** l'API "deployments" di GitHub
   risponde 403; ho solo il link al pannello Vercel (Rachele entra e
   preme Visit). Lo stato della pubblicazione invece si legge (`gh api
   .../commits/<sha>/status`).
3. **Cancellare un ramo su GitHub:** `git push origin --delete` → 403.
   Il ramo `prova-card-mobile` di `otro-rumbo` è rimasto (2026-12-11).
4. **Figma:** le librerie si cercano, ma le variabili locali del file
   (`get_variable_defs`) chiedono un elemento selezionato in Figma: da qui
   non si leggono.

**Why:** Rachele (2026-12-11): "arriverà il momento in cui cercherò di
capire perché non hai accesso a Figma e Vercel, nel frattempo appuntalo".

**How to apply:** quando ci lavora, partire da qui. Punti 1-2 si
risolvono probabilmente dalle impostazioni di rete dell'ambiente cloud
(host permessi); il 3 dai permessi di GitHub della sessione; il 4
selezionando un elemento in Figma dal Desktop. Da verificare, non
provato. Fino ad allora non promettere controlli online.
