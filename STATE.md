# STATE — firepack

> **Frozen:** 2026-04-29 ~19:00
> **Branch:** develop
> **Last commit:** 3fcde07 · docs(site): add OG image + custom domain firepack.moinsen.dev
> **Dirty:** clean (working tree + index match HEAD)

## Last work-unit

**v0.0.15 published.** Closed all five v0.0.14-review-findings in two
commits: M10 (paths.dart codegen + Firestore-native `toFirestore`/
`fromFirestore` + `serverDefault: now` real-feature) and M11
(`firestoreProvider` single DI seam + `add(merge: bool)` for partial
writes).

Then went on the **public-launch push:**
- README revamped (hero, before/after demo, Mermaid graph, feature
  grid, comparison table, status, contributing). 366 lines.
- GitHub Pages landing at `firepack.moinsen.dev` — single
  `docs/index.html`, Tailwind via CDN, dark theme, fire-gradient,
  tab-switching code demo (post.dart / post_repository.dart /
  firestore.rules / indexes.json), 9-card feature grid, 4-step "how
  it works", install card.
- OG image (1200×630, hand-crafted SVG → PNG via rsvg-convert),
  meta tags wired.
- Custom domain `firepack.moinsen.dev` via Cloudflare DNS (CNAME
  unproxied → moinsen-dev.github.io). User flipped GitHub-Settings
  Pages → Custom domain.
- **History rewrite:** removed 3 WorkBrief-spec files
  (`example/workbrief.firepack.yaml`, `example/workbrief.mermaid.md`,
  `test/fixtures/workbrief.indexes.expected.json`) from every commit
  via `git filter-repo --invert-paths`, force-pushed (force-with-lease).
  Backup-Branch `backup-pre-filter` zeigt lokal noch auf alte SHA
  `796eefa` für 24h.

62/62 dart tests grün, `flutter analyze` clean on example/, `just
check` end-to-end green.

## Next intended step

User-Plan für morgen aus dem letzten Status-Talk:

1. **Show-HN / Twitter-Drop.** Repo-Hero-Screenshot + 30-sec-pitch +
   Link auf firepack.moinsen.dev. Treibt die Sterne, nicht das Tool.
2. **GitHub Action für CI.** Tests + analyze auf jeden PR. Macht den
   "62 tests passing"-Badge im README ehrlich (gerade hand-gepflegt).
   ~10 Min Aufwand.
3. **LinkedIn-Post draftet** — User hat ihn am Sessionende sehen
   wollen, English-Variante geliefert (~1450 chars, story-led mit
   9-file-fan-out hook, code block, feature list, soft star CTA).
   Noch nicht gepostet. User hat nicht zwischen DACH-german vs.
   English-OSS entschieden.

## Open friction

- **OG-Image-CTA-Flag** vom Validator (opengraph.xyz): "Missing a
  call-to-action in your image". Soft suggestion — aktuelle Card hat
  Title + Output-Strip + Footer-URL als impliziten CTA, das ist OK.
  User hat die Card-Preview gesehen und gefällt. Falls er den Flag
  trotzdem grün haben will: ~2 min Pill mit `→ firepack.moinsen.dev`
  unten rechts.
- **GitHub-Pages auto-TLS** kann 1-3 min nach Custom-Domain-Setup
  noch hängen — User hatte am Sessionende bestätigt dass die Card
  rendert, aber HTTPS-enforce-Häkchen muss er bei Bedarf manuell
  setzen.
- **Backup-Branch `backup-pre-filter`** liegt lokal — in 24h löschen
  mit `git branch -D backup-pre-filter` wenn nichts geknallt hat.

## Live context for the agent

- **firepack-Code:** 25 commits, v0.0.1 → v0.0.15, 62 tests, alle
  Codegen-Targets mit Snapshot-Tests.
- **Konsumenten:** WorkBrief (history-cleaned, narrativ noch in
  PHILOSOPHY/CHANGELOG/ROADMAP — Bootstrap-Prinzip ist Teil der
  Projekt-Identität, nicht Leak); example/ (Flutter+Riverpod mit
  Firebase-Emulator-Roundtrip + voll CRUD).
- **Public-Surface:**
  - GitHub: https://github.com/moinsen-dev/firepack (public,
    Topics + About-Description gesetzt)
  - Landing: https://firepack.moinsen.dev (Custom-Domain auf
    Cloudflare-DNS, GitHub-Pages-served, OG-Image gewired)
- **Open code-review findings (carry forward, dokumentiert in CLAUDE.md):**
  - Transactions / batch writes nicht generiert (Roadmap)
  - No multi-tenant-field support (alle collections müssen sich auf
    einen tenant-field einigen)
- **User mood:** Pushy + zufrieden. Hat viel geshipped heute, hat
  history-rewrite explizit angefordert (kein Schreck-moment),
  fragt nach LinkedIn-Post als letztes — also marketing-Mode.
- **DNA-Datapoint heute:** v0.0.14+v0.0.15+README+GitHub-Pages+
  OG-Image+Custom-Domain+History-Rewrite in einer langen Session
  (~3-4h Wallclock). 7 Commits auf `develop`. Calibration bestätigt
  weiter: was sich groß anfühlt ist mit AI-Loop in Stunden machbar.

## How to resume

User sagt **`weiter`** oder **`wo waren wir`** in firepack-Kontext:

1. Lies diese Datei.
2. Verifiziere:
   ```
   git log -5 --oneline
   git status -s
   dart test 2>&1 | tail -3
   ```
3. Drift-Check: Sind irgendwelche der 3 "Next steps" vom User
   zwischendurch erledigt? Z.B. LinkedIn-Post bereits live? CI-Action
   bereits committed?
4. 3-4 Sätze: "firepack ist auf v0.0.15 mit Public-Domain live. Heute
   geplant war Show-HN-Drop + CI-Action + LinkedIn-Post. Was zuerst?"
5. Auf User warten.
