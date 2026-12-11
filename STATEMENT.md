
## 1.1.1 — the guild bank kills the shift-click hook (STATEMENT, 2026-12-12 00:1x, awaiting his GO)
### Requirement
Shift-click on a recipe must keep adding to the list for the whole session, including after the guild bank has been opened.
### Root cause (convicted by the trap build, record 2026-12-11 23:55:09)
`Blizzard_GuildBankUI.xml:5` includes `..\..\FrameXML\ItemButtonTemplate.xml`, whose line 3 is `<Script file="ItemButtonTemplate.lua"/>`.
The first guild-bank open of a session loads that on-demand addon (stack: GuildBankFrame_LoadUI → UIParentLoadAddOn → LoadAddOn →
ItemButtonTemplate.lua:108 "in main chunk"), which RE-EXECUTES the file and redefines `HandleModifiedItemClick` — the global our
`hooksecurefunc` wrapped at ADDON_LOADED. Every hook on it (ours, Auc-Stat-Histogram's, Appraiser's) is silently dropped. Same file also
redefines SetItemButton* ; `UIPanelTemplates.xml` (line 4) redefines PanelTemplates_*/FauxScrollFrame_*/ScrollFrame_*/EditBox_*. Only
Blizzard_GuildBankUI does this in 3.3.5 (every on-demand addon's XML read from four archives). Of our addons' 14 hook targets, only this
one lives in a re-sourced file (sweep 2026-12-12 00:0x).
### Design
- At every `ADDON_LOADED`: if `HandleModifiedItemClick ~= SL.hooked` then `hooksecurefunc("HandleModifiedItemClick", SL.OnModifiedItemClick)`
  and `SL.hooked = HandleModifiedItemClick`. Generic on purpose: any future re-source is healed the same way; no addon name hard-coded.
- `/shop debug` kept (hook alive, tradeskill visible, items). The trap and `/shop trap` are NOT shipped (diagnostic only); `ShoppingListDB.trap`
  left alone (harmless) — cleared by `/shop clear`? No: untouched, it is his evidence.
- Version 1.1.1; the client's diagnostic build replaced by the release file; backup kept.
### Test plan
| # | Row | Pass |
|---|---|---|
| H1 | harness: redefine `HandleModifiedItemClick` as a fresh function, fire ADDON_LOADED "Blizzard_GuildBankUI", shift-click a recipe | item added |
| H2 | harness: ADDON_LOADED with the global unchanged | no second hook (hook count stays 1) |
| H3 | harness: all existing rows | 122/122 still |
| F1 | field: fresh login, shift-click adds; open the guild bank; shift-click adds again; `/shop debug` says hook alive true | PASS |
| F2 | field: `/reload` with the guild bank already loaded; shift-click adds | PASS |
| P1 | provenance: client == repo (3/3 cmp), tag v1.1.1 pushed to GiggleFizz/ShoppingList | done |

**RESULTS 2026-12-12:** H1–H3 PASS (harness 125/125), F1 PASS, F2 PASS (his, 00:3x), P1 done (47a08aa, v1.1.1). CLOSED.
