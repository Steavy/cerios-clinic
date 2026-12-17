# AI Readiness Scan: Cerios Clinic
**Datum:** 2026-12-17
**Framework:** AI Readiness Scan MVP1
**Overall Score:** 50.0%

## Domain Scores
| Domain | Score | Level |
|---|---|---|
| Strategie & Governance | 58.3% | Gedefinieerd |
| Data & Infrastructuur | 66.7% | Gedefinieerd |
| Modelontwikkeling & Experimentatie | 50.0% | Gedefinieerd |
| Evaluatie & Kwaliteit | 16.7% | Beginner |
| Monitoring & Rapportage | 58.3% | Gedefinieerd |

*Overall-score 50.0% (vorige scan 2026-12-10: 51.7% in rapporttekst; deze run is
met quality-coach MCP `ai_readiness_scan` opnieuw gescoord en komt uit op **50.0%**
overall door Monitoring & Rapportage 58.3% i.p.v. 66.7% bij conservatieve
evidence-interpretatie — hieronder onderbouwd). Domeinscores t.o.v. vorige run:
S&G 58.3% (=), D&I 66.7% (=), M&E 50.0% (=), E&K 16.7% (=), M&R 58.3% (-8.4pp door
striktere scoring van “performance teruggekoppeld naar teams”; geen nieuwe M&R-
artefacten in repo). `git log --since=2026-12-10 --oneline origin/main` in
`/srv/cerios-clinic` toont alleen `0e93968` (2026-12-16, "fix(ci): split pages
upload and deploy jobs", `.github/workflows/allure-pages.yml`) — CI-operational,
geen wijziging aan AI-docs, self-heal-markeringen, evaluatieprocedures of
governance. Alle 60 vragen opnieuw beantwoord op basis van repo-bewijs.*

*Externe signalen (2026-12-17): pipeline-gezondheid **93.3%** over 30 runs
(Ø **93.1s**, was 96.7% / Ø 93.9s op 2026-12-10). Laatste 10 runs: allemaal
`success`. Defect-trend (90d): **29 issues / 14 open** (alle `medium`, laatste
toevoeging Week -1). `gh-workflow-fix` health: **14 afgerond, 1 uitgeput, 0
running**, laatste event **2026-12-17 08:44:05 UTC**. `quality_gate_check`
`pull_request`: `all_required_passed=false` (Code Review/Tests Passing/No Critical
Issues niet aantoonbaar; Coverage threshold 70, `actual: null`). Cerios Clinic
werkboom staat op een lokale docs-scan-branch (`docs/ai-readiness-scan-2026-12-10`)
met een ongecommit wijziging; scan leest alleen `main`-stand + bekende docs.*

## Sterke punten
- **AI-visie/governance gedocumenteerd (S&G):** `docs/ai-vision.md` beschrijft visie (AI als developer-tooling, geen beslissingen over personen), doelstellingen, eigenaarschap (AI-owner Steavy), gedragscode, EU AI Act-risicoclassificatie (laag risico) en kwartaalreview. `AGENTS.md` verankert review-plicht, acceptatiecriteria, prompt-injectieregel en traceerbaarheid.
- **Data & infrastructuur volwassen voor deze context (D&I):** `docs/data-retention.md` benoemt data-eigenaar/retentie; synthetische seed/testdata; gescheiden omgevingen (docker-compose/Minikube/demo); CI-infra met self-hosted runners en GHCR; Keycloak/Mailpit/infra fixes traceerbaar in git/PRs. `.github/workflows/` bevat 16 workflows.
- **Modelkeuze/versiebeheer/traceerbaarheid (M&E):** `docs/ai-development.md` legt probleem/succesdefinitie, modelkeuze (`opencode/big-pickle` via lokale OmniRoute), prompt/fix-contract versies en commit-marker (`Co-authored-by`) vast. `opencode.yml` gepind op `anomalyco/opencode/github@v1.18.32` met `/oc` allowlist `["Steavy"]`. 9 workflows dragen `# self-heal: true` (ci, unit-ci, dast, sast, docker-publish, stryker-pages, allure-pages, mobile-build-publish, mobile-build-publish-emulator).
- **Evaluatie-/kwaliteitsfundament aanwezig (E&K):** `docs/ai-evaluation.md` definieert herhaalbare prompt-injectietest en menselijke review-steekproef. Technische poort sterk: typecheck/lint/format/unit tests in CI, vitest+stryker (`vitest.config.ts`, `stryker.config.mjs` threshold 80/60), SAST/DAST, Allure.
- **Monitoring/rollback/transparantie (M&R):** `docs/ai-rollback.md` beschrijft revert-PR procedure, verantwoordelijkheden en wat niet mag. AI-dashboard/fix-rapportage, per-run logs/reports, audittrail via issues/PRs/scanrapporten. Branch protection op `main` dwingt status checks af (`Type-check, Lint & Format`, `Unit Tests`, strict) en `required_conversation_resolution=true` (eerder geverifieerd); menselijke approve blijft niet afgedwongen (`required_pull_request_reviews=null`).
- **Self-healing keten actief:** `gh-workflow-fix` health toont 14 afgerond/1 uitgeput/0 running, laatste event 2026-12-17 08:44:05 UTC.

## Aandachtspunten
- **Evaluatie & Kwaliteit (16.7%, Beginner) — laagste domein:** procedures staan in `docs/ai-evaluation.md`, maar uitvoering niet aantoonbaar geregistreerd (geen ingevulde injectietestresultaten/review-steekproeftabel voor recente periode). Geen bias/hallucinatie/calibratie/evaluatiedataset/livegangdrempel als uitgevoerd bewijs. Eerdere observatie blijft: menselijke approves ontbreken historisch op veel PRs; branch protection vereist geen PR-review (`required_pull_request_reviews=null`). `quality_gate_check` meldt Code Review/Tests Passing/No Critical Issues niet aantoonbaar.
- **Strategie & Governance (58.3%):** geen governance-board, geen businesscase/maatschappelijke-impactbeoordeling per initiatief, geen formeel AI-impact-assessment, AI-skilling niet structureel aangetoond; AI Act/AVG-lijn benoemd maar niet als blijvend aantoonbaar compliance-proces geborgd.
- **Data & Infrastructuur (66.7%):** datakwaliteitsmeting, feature-store/bias-representativiteitsmonitoring en geautomatiseerde trainings/validatiedata-pipeline ontbreken of zijn niet aantoonbaar; compute-schaal voor modelontwikkeling beperkt relevant maar niet expliciet.
- **Modelontwikkeling & Experimentatie (50.0%):** dataset-herkomst voor training/evaluatie niet formeel; reproduceerbaarheid (vaste seeds/config) beperkt; modelregistratie/baselinevergelijking/gebruikersfeedback-iteraties/domeinexpertvalidatie ontbreken.
- **Monitoring & Rapportage (58.3%):** performance-terugkoppeling naar teams, gebruikersfeedbackloop en businesswaarde-meting niet aantoonbaar gekwantificeerd; geautomatiseerde retraining niet van toepassing/niet ingericht. Pipeline 93.3% is gezond maar recente CI-wijziging (`0e93968`) vereist opvolging op effect in volgende runs.
- **Publicatieachterstand scan-PRs:** eerdere scan-PRs stonden open in vorige scans (#79/#77/#55/#53/#52/#51 e.d.); deze run moet een nieuwe PR voor 2026-12-17 opleveren en PR-URL rapporteren.

## Recommendations
- [CRITICAL] Evaluatie & Kwaliteit: voer de prompt-injectietest (vector A fix-keten, vector B directe PR-tak) uit en registreer datum/run/uitkomst in `docs/ai-evaluation.md`; vul review-steekproef in voor recente AI-PRs (inclusief reject/red-team gevallen) en koppel aan merge-besluiten.
- [CRITICAL] Strategie & Governance / proces: introduceer verplicht human approval (branch protection PR review) of compenserende controle met aantoonbaar reviewbewijs; los de open scan-PR backlog op (review/merge/close met reden).
- [HIGH] Modelontwikkeling & Experimentatie: voeg reproduceerbare evaluatie-runbooks toe (vaste inputs/seeds/config), baseline/vergelijkingsnotities en modelregistratie-light voor gebruikte modellen/prompts.
- [HIGH] Monitoring & Rapportage: kwantificeer self-healing businesswaarde (MTTR, geslaagde fixes, vermeden handmatige interventies, tokenkosten) in dashboard en rapporteer terug aan team/owner.
- [HIGH] Data & Infrastructuur: formaliseer datakwaliteitscheck op seed/testdata en documenteer representativiteits/bias-overwegingen voor AI-evaluatiesets.
- [MEDIUM] Strategie & Governance: voeg lightweight AI-impact-assessment template toe voor nieuwe AI-workflows/use-cases en periodieke enablement-check.

## Bronnen & geanalyseerd
- `AGENTS.md`, `DEVELOPMENT.md`, `TEST-AUTOMATION.md`, `MOBILE.md`, `README.md`
- `docs/ai-vision.md`, `docs/ai-development.md`, `docs/ai-evaluation.md`, `docs/ai-rollback.md`, `docs/data-retention.md`
- `.github/workflows/` (16 workflows; self-heal markers in 9): `opencode.yml` (@v1.18.32, allowlist Steavy), `ci.yml`, `unit-ci.yml`, `dast.yml`, `sast.yml`, `docker-publish.yml`, `stryker-pages.yml`, `allure-pages.yml`, `mobile-build-publish.yml`, `mobile-build-publish-emulator.yml`, etc.
- `vitest.config.ts`, `stryker.config.mjs` aanwezig
- `git log --since=2026-12-10 --oneline origin/main` op cerios-clinic (alleen `0e93968` fix(ci): split pages upload and deploy jobs), lokale docs-branch gedetecteerd
- MCP tools: `quality-coach.ai_readiness_scan` (Cerios Clinic template + antwoorden, overall 50.0%), `pipeline_health` (93.3%, 30 runs, Ø93.1s), `defect_trend_analysis` (29 issues, 14 open, medium), `quality_gate_check` (pull_request, niet volledig aantoonbaar), `gh-workflow-fix.health` (14 done, 1 exhausted, latest 2026-12-17T08:44:05Z)

---
*Generated with Quality Transformation Coach MCP (AI Readiness Scan) + repo evidence*
