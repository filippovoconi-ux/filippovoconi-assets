# 📦 ASSET INVENTORY — filippovoconi.com v2

Catalogazione completa degli asset disponibili e mappatura su sezioni del sito.

---

## 1. 🛡️ LOGO ELITE TRADING ITALIA

### Varianti pronte all'uso

| File | Uso | Formato | Colore |
|---|---|---|---|
| `logos/eti_logo_white.svg` | **Sito v2 (sfondo nero)** | SVG vettoriale | Bianco |
| `logos/eti_logo_white.png` | Fallback raster, 2000px | PNG trasparente | Bianco |
| `logos/eti_logo_black.svg` | Documenti / sfondo bianco | SVG vettoriale | Nero |
| `logos/eti_logo_black.png` | Fallback raster | PNG trasparente | Nero |
| `logos/eti_logo_green.svg` | Hover state / accent variant | SVG vettoriale | #00D67F |
| `logos/eti_logo_green.png` | Fallback raster | PNG trasparente | Verde |

### Note tecniche
- Il logo originale era in DXF (formato CAD). Convertito in SVG con `ezdxf` mantenendo path precisi.
- Le 3 varianti colore sono lo stesso path con fill diverso — peso file identico ~10KB.
- **Aspect ratio:** ~3:1 (largo, contiene "ELITE TRADING ITALIA" inline).
- **Da fare ancora:** monogramma scudo isolato per favicon — il crop automatico ha incluso parte del testo. Si può rifare manualmente in Figma estraendo solo i primi path SVG.

### Dove va sul sito
- **Hero section:** non lo metterei nell'hero principale — il sito è personal brand di Filippo, non di ETI. ETI è il *brand commerciale* a cui Filippo manda traffico.
- **CTA Whop section (Prompt 10):** logo ETI prominente come "powered by"
- **Footer:** logo ETI piccolo nella sezione "BRAND" con link a Whop
- **Card "Community" del Three Pillars (se aggiungiamo):** logo ETI come icona

---

## 2. 📊 SCREENSHOT RISULTATI — 15 totali, 3 tier

### TIER S — HERO della sezione "Risultati documentati"
*I 3 più potenti, da mostrare GRANDI*

| File | Cifra chiave | Perché funziona |
|---|---|---|
| `results/tier_S/01_backtest_dashboard_120k.jpg` | **$120,270 net P&L · 73.33% win · 8.44 profit factor** | Dashboard professionale con dati DURI verificabili. Massima autorità. Da mettere in evidenza grande. |
| `results/tier_S/02_tradeify_payouts_77500.jpg` | **$77,500 Total Payouts** | Payout reale di una propfirm (Tradeify). Il "0.3 Lambos" è ironico ma rinforza la concretezza. |
| `results/tier_S/03_total_daily_pnl_67k.jpg` | **$67,141.20 Total Daily PnL** | Singolo dato impressionante. Buono come "stat callout" inline. |

### TIER A — Grid principale (8 medi)
*Mix di equity curve, calendar, dashboard multi-account*

| # | File | Contenuto |
|---|---|---|
| 1 | `results/tier_A/01_live_copytrading_58823.jpg` | "live" Copy Trading Group $58,823.10 (✅ email pixelata per privacy) |
| 2 | `results/tier_A/02_equity_curve_35R.jpg` | Daily P&L cumulative 35R con curva pulita |
| 3 | `results/tier_A/03_daily_cumulative_35k.jpg` | Daily cumulative $35K curva ascendente |
| 4 | `results/tier_A/04_calendar_sept_oct.jpg` | Trading Calendar Sep+Oct 2025 (verde dominante) |
| 5 | `results/tier_A/05_calendar_december.jpg` | Trading Calendar Dec 2025 (verdissimo, $2.1K-$12.5K daily) |
| 6 | `results/tier_A/06_dashboard_19accounts_178M.jpg` | Dashboard 19 accounts, $1,784,472 balance |
| 7 | `results/tier_A/07_tradesyncer_33accounts.jpg` | Tradesyncer 33 accounts, ●●● capital + profit |
| 8 | `results/tier_A/08_discord_setup_chart.jpg` | Setup reale Discord (autenticità community + chart NQ) |

### TIER B — Riempitivo (4 piccoli)
*Per dare profondità al masonry, non per evidenza*

| # | File | Contenuto |
|---|---|---|
| 1 | `results/tier_B/01_open_trades_570.jpg` | Lista trade aperti $570 ricorrente |
| 2 | `results/tier_B/02_today_group_19955.jpg` | Today's Group P&L $19,955.16 |
| 3 | `results/tier_B/03_multi_account_1445.jpg` | Multi-account scaling $1,445 ripetuto |
| 4 | `results/tier_B/04_dollar_pl_46k_list.jpg` | Lista P&L per account $46K-$48K |

---

## 3. 🎯 LAYOUT PROPOSTO — Sezione "Risultati documentati"

```
┌────────────────────────────────────────────────────────────┐
│  EYEBROW: RISULTATI DOCUMENTATI                            │
│  H2:      Operazioni reali. Payout reali.                  │
│  SUB:     Niente cherry-picking. Niente promesse.          │
│           Solo realtà operativa.                           │
└────────────────────────────────────────────────────────────┘

┌──────────────────────────────────┬───────────────────────┐
│                                  │                       │
│  TIER S #1 — Backtest Dashboard  │  TIER S #2 — Tradeify │
│  (large, 60% width)              │  $77,500 (40% width)  │
│                                  │                       │
└──────────────────────────────────┴───────────────────────┘

┌──────────┬──────────┬──────────┬──────────┐
│          │          │          │          │
│ TIER A 1 │ TIER A 2 │ TIER A 3 │ TIER A 4 │
│ live $58K│  35R     │  $35K    │ Calendar │
│          │          │          │  Sep/Oct │
└──────────┴──────────┴──────────┴──────────┘

┌──────────┬──────────┬──────────┬──────────┐
│          │          │          │          │
│ TIER A 5 │ TIER A 6 │ TIER A 7 │ TIER A 8 │
│ Calendar │ 19 acc.  │ 33 acc.  │ Discord  │
│  Dec '25 │ $1.78M   │ Trades.  │ chart    │
└──────────┴──────────┴──────────┴──────────┘

┌──────┬──────┬──────┬──────┐
│      │      │      │      │
│Tier B│Tier B│Tier B│Tier B│
│ #1   │  #2  │  #3  │  #4  │
└──────┴──────┴──────┴──────┘

┌────────────────────────────────────────────────────────────┐
│  Tutti i risultati completi sono pubblicati nelle storie   │
│  in evidenza del mio Instagram → @fil1ppovocon1            │
└────────────────────────────────────────────────────────────┘
```

---

## 4. 🔄 PROMPT 7 AGGIORNATO (sostituisce quello del playbook)

Da incollare in Claude Design quando arrivi alla sezione Risultati:

```
Add a "Real Results" section. Anchor id "risultati".

HEADER (centered):
- Eyebrow: "RISULTATI DOCUMENTATI" tracked uppercase 12px accent green
- H2: "Operazioni reali. Payout reali." 56px Geist Bold white
- Subtitle: "Niente cherry-picking. Niente promesse. Solo realtà operativa, 
  documentata nel tempo." 18px slate max-width 600px

TIER S BLOCK (right below header):
Two columns 60/40 split (stack mobile):
- LEFT: Large card with image {URL_TIER_S_01_backtest_dashboard.jpg}, 
  border 1px #1F2937, radius 12px, no padding (full image visible), 
  caption below image: "BACKTEST · NQ · 30 trades · 73.33% win rate · 
  Profit factor 8.44" in 13px slate uppercase tracked
- RIGHT: Card with image {URL_TIER_S_02_tradeify_payouts.jpg}, same styling, 
  caption: "TRADEIFY · TOTAL PAYOUTS · $77,500"

Below, full-width strip with stat callout:
- Image small (300px max width) {URL_TIER_S_03_total_daily_pnl.jpg}
- Big text next to it: "$67,141.20" in JetBrains Mono 64px green
- Label below: "TOTAL DAILY PnL · GROUP RECORD"

TIER A GRID:
Masonry layout, 4 columns desktop, 2 tablet, 1 mobile.
8 cards using these images sequentially:
1. {URL_TIER_A_01_live_copytrading.jpg} — caption "Group P&L $58,823 · day record"
2. {URL_TIER_A_02_equity_curve_35R.jpg} — caption "35R cumulative · backtest"
3. {URL_TIER_A_03_daily_cumulative_35k.jpg} — caption "Daily cumulative $35K"
4. {URL_TIER_A_04_calendar_sept_oct.jpg} — caption "Sept-Oct 2025"
5. {URL_TIER_A_05_calendar_december.jpg} — caption "December 2025"
6. {URL_TIER_A_06_dashboard_19accounts.jpg} — caption "19 accounts · $1.78M balance"
7. {URL_TIER_A_07_tradesyncer_33accounts.jpg} — caption "Tradesyncer · 33 funded accounts"
8. {URL_TIER_A_08_discord_setup_chart.jpg} — caption "Setup live · Discord community"

Each card:
- Image with object-fit: cover, aspect ratio preserved
- Border 1px #1F2937, radius 12px
- Caption below 13px slate uppercase tracked
- Hover: lift 4px with shadow + border accent green

TIER B FOOTER ROW:
4 small cards in single row (stack mobile):
1. {URL_TIER_B_01_open_trades.jpg}
2. {URL_TIER_B_02_today_group_19955.jpg}
3. {URL_TIER_B_03_multi_account.jpg}
4. {URL_TIER_B_04_dollar_pl_list.jpg}
No captions for tier B (visual rhythm only).

CTA AT BOTTOM:
Caption centered: "Tutti i risultati completi sono pubblicati nelle 
storie in evidenza del mio Instagram"
Button outlined white: "Guarda i risultati su Instagram →"
Link: https://www.instagram.com/fil1ppovocon1/
```

---

## 5. ✅ CHECKLIST PRE-BUILD

- [x] Logo ETI in 3 varianti (white/black/green) SVG + PNG
- [x] 15 screenshot risultati organizzati in 3 tier
- [x] Privacy fix: email oscurata su screenshot live copy trading
- [x] Naming convention chiaro per ogni file
- [ ] Foto Filippo HD ritratto (mancante — anche da IG va bene, 800×800px+)
- [ ] Logo Prop Firm: TPT, Topstep, Apex, Top One Futures, FTMO, NinjaTrader, TradingView, Tradovate
- [ ] Decidere claim numerici per Trust Strip (250+ trader, 4.8/5, $15→$500K mantenuti?)
- [ ] Repo GitHub `filippovoconi-assets` per hostare tutto (asset di pagina + i video futuri)

---

## 6. 🚀 PROSSIMA AZIONE

L'utente ha indicato: **video lo lasciamo vuoto per ora.**

→ Possiamo iniziare il build del sito SUBITO con placeholder neri/gradient al posto dei video di sfondo. I video si aggiungono dopo.

**Proposta sequenza ottimale:**

1. **Crea repo GitHub** `filippovoconi-assets` (5 min)
2. **Push tutti gli asset di questa cartella** su GitHub via web upload (15 min)
3. **Sostituisci i `{URL_*}` nei prompt** con gli URL raw GitHub corrispondenti
4. **Apri claude.ai/design** e inizia con Prompt 1A (Hero) usando placeholder gradient invece di video
5. **Iterazione build** sezione per sezione

Quando i video saranno pronti, basterà un singolo prompt per sezione: 
*"Replace the placeholder background in the Hero section with this video URL: {URL}"*

Tempo totale stimato per arrivare al sito v2 deployabile: **2 sessioni da 2-3h ciascuna**.

---

**Last update:** 03/05/2026
