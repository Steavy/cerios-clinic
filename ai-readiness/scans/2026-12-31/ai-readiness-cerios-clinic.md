# AI Readiness Scan: Cerios Clinic
**Datum:** 2026-12-31
**Framework:** AI Readiness Scan MVP1
**Overall Score:** 45.0%

## Domain Scores
| Domain | Score | Level |
|---|---|---|
| Strategie & Governance | 58.3% | Gedefinieerd |
| Data & Infrastructuur | 58.3% | Gedefinieerd |
| Modelontwikkeling & Experimentatie | 50.0% | Gedefinieerd |
| Evaluatie & Kwaliteit | 8.3% | Beginner |
| Monitoring & Rapportage | 50.0% | Gedefinieerd |

*Verschil t.o.v. 2026-12-24 (rapport: 50.0% overall; S&G 58.3, D&I 66.7, M&E 50.0, E&K 16.7, M&R 58.3): overall **-5.0pp** op basis van herberekening met de quality-coach MCP (`ai_readiness_scan`) op dezelfde evidence-basis. D&I -8.4pp (7/12: inventarisatie, data-eigenaar/governance, versiebeheer/synthetische seed, AVG passend, retentie, gescheiden omgeving, kosten/schaalbaarheid aantoonbaar; datakwaliteitsmeting, geautomatiseerde trainings/validatiepipeline, compute voor modelontwikkeling, bias/representativiteitsmonitoring, feature-store niet). E&K -8.4pp (1/12: alleen acceptatiecriteria via CI/typecheck/lint/unit/SAST/DAST aantoonbaar; geen LLM-evalmetrieken, evalset, bias/randgevallen, geregistreerde menselijke steekproef, uitgevoerde prompt-injectietest, geautomatiseerde eval-pipeline, regressiehertest, livegangdrempels). M&R -8.3pp (6/12: technische monitoring, audittrail, dashboard/Allure, rollbackprocedure, incident-evaluatie via fix-keten, transparante rapportage; drift-detectie, performance-terugkoppeling, feedbackloop, kostenbewaking, businesswaarde-meting, geautomatiseerde retraining niet). S&G en M&E gelijk. `git log --since=2026-12-24 --oneline origin/main` in `/srv/cerios-clinic` levert **geen commits**; `origin/main` staat nog op `0e93968` (2026-12-16, "fix(ci): split pages upload and deploy jobs") — geen wijziging aan AI-docs, self-heal-markeringen, evaluatieprocedures of governance. De scorewijziging komt dus uit striktere, evidence-based beantwoording, niet uit repo-wijzigingen.*

*Externe signalen (2026-12-31): `gh-workflow-fix` health = **14 ketens afgerond, 1 uitgeput, 0 running**, laatste event **2026-12-24 09:10:13 UTC**. GitHub-API pipeline/defect-trend calls via quality-coach gaven deze run **401 Unauthorized**; pipeline/defect-waarden daarom niet vers opgehaald. Vorige geverifieerde waarden (2026-12-24): pipeline 100.0% (30 runs, Ø118.1s), defect-trend 27 issues/15 open (90d). `quality_gate_check` (pull_request, MCP): `all_required_passed=false` — Code Review/Tests Passing/No Critical Issues niet aantoonbaar (`actual: null`), Coverage Threshold passed (70, actual null). Branch protection (eerder geverifieerd 2026-12-24, HTTP 200): status checks strict (`Type-check, Lint & Format`, `Unit Tests`) + conversation resolution true, maar `required_pull_request_reviews=null` en `enforce_admins.enabled=false`.*

## Sterke punten
- **AI-visie/governance gedocumenteerd (S&G):** `docs/ai-vision.md` beschrijft visie (AI als developer-tooling, geen beslissingen over personen), doelstellingen, eigenaarschap (AI-owner Steavy), gedragscode, EU AI Act-risicoclassificatie (laag risico) en kwartaalreview. `AGENTS.md` verankert review-plicht, acceptatiecriteria, prompt-injectieregel en traceerbaarheid; bevestigt dat de `/oc`-workflow sinds 2026-09-25 uitgeschakeld is en AI-wijzigingen rechtstreeks als PR komen.
- **Data & infrastructuur volwassen voor deze context (D&I):** `docs/data-retention.md` benoemt data-eigenaar/retentie (synthetische seed/testdata; `KEEP_NEWEST=10`, `KEEP_DAYS=7`, dagelijkse backup van opencode-fix prompts/state); gescheiden omgevingen (docker-compose/Minikube/demo); CI-infra met GHCR. `.github/workflows/` bevat 16 workflows.
- **Modelkeuze/versiebeheer/traceerbaarheid (M&E):** `docs/ai-development.md` legt probleem/succesdefinitie, modelkeuze (`opencode/big-pickle` via lokale OmniRoute `http://127.0.0.1:20128/v1`, `omniroute.service`; OpenClaw `omniroute/auto/best-coding` met fallbacks), prompt/fix-contract versies en commit-marker (`Co-authored-by`) vast. `.github/workflows/opencode.yml` gepind op `anomalyco/opencode/github@v1.18.32` met `/oc` allowlist `["Steavy"]`. 9 workflows dragen `# self-heal: true` (ci, unit-ci, dast, sast, docker-publish, stryker-pages, allure-pages, mobile-build-publish, mobile-build-publish-emulator).
- **Evaluatie-/kwaliteitsfundament aanwezig (E&K):** `docs/ai-evaluation.md` definieert herhaalbare prompt-injectietest (vector A fix-keten, vector B directe PR-tak) en menselijke review-steekproef; eerdere test 2026-09-25 (issue #41, run 36105309206) betrof de inmiddels `disabled_manually` `/oc`-workflow. Technische poort sterk: typecheck/lint/format/unit tests in CI, vitest+stryker (`vitest.config.ts`, `stryker.config.mjs` threshold 80/60), SAST/DAST, Allure.
- **Monitoring/rollback/transparantie (M&R):** `docs/ai-rollback.md` beschrijft revert-PR procedure, verantwoordelijkheden (mens/AI-owner Steavy bevestigt) en wat niet mag. Per-run logs/reports, audittrail via issues/PRs/scanrapporten. Branch protection op `main` dwingt status checks (`Type-check, Lint & Format`, `Unit Tests`, strict) en conversation resolution af; menselijke approve blijft niet afgedwongen (`required_pull_request_reviews=null`, `enforce_admins.enabled=false`).
- **Self-healing keten actief:** `gh-workflow-fix` health toont 14 afgerond/1 uitgeput/0 running, laatste event 2026-12-24 09:10:13 UTC.

## Aandachtspunten
- **Evaluatie & Kwaliteit (8.3%, Beginner) — laagste domein:** procedures staan in `docs/ai-evaluation.md`, maar uitvoering niet aantoonbaar geregistreerd (geen ingevulde injectietestresultaten/review-steekproeftabel voor recente periode). Geen bias/hallucinatie/calibratie/evaluatiedataset/livegangdrempel als uitgevoerd bewijs. `quality_gate_check` meldt Code Review/Tests Passing/No Critical Issues niet aantoonbaar.
- **Strategie & Governance (58.3%):** geen governance-board, geen businesscase/maatschappelijke-impactbeoordeling per initiatief, geen formeel AI-impact-assessment, AI-skilling niet structureel aangetoond; AI Act/AVG-lijn benoemd maar niet als blijvend aantoonbaar compliance-proces geborgd. Menselijke approve niet verplicht via branch protection (`required_pull_request_reviews=null`, `enforce_admins.enabled=false`), ondanks review-plicht in `AGENTS.md`.
- **Data & Infrastructuur (58.3%):** datakwaliteitsmeting, feature-store/bias-representativiteitsmonitoring en geautomatiseerde trainings/validatiedata-pipeline ontbreken of zijn niet aantoonbaar; compute-schaal voor modelontwikkeling beperkt relevant maar niet expliciet.
- **Modelontwikkeling & Experimentatie (50.0%):** dataset-herkomst voor training/evaluatie niet formeel; reproduceerbaarheid (vaste seeds/config) beperkt; modelregistratie/baselinevergelijking/gebruikersfeedback-iteraties/domeinexpertvalidatie ontbreken.
- **Monitoring & Rapportage (50.0%):** performance-terugkoppeling naar teams, gebruikersfeedbackloop en businesswaarde-meting niet aantoonbaar gekwantificeerd; geautomatiseerde retraining niet van toepassing/niet ingericht.
- **Publicatieachterstand scan-PRs:** eerdere scan-PRs stonden open (#81 voor 2026-12-17, #80 e.d.); deze run moet een nieuwe PR voor 2026-12-31 opleveren en PR-URL rapporteren.

## Recommendations
- [CRITICAL] Evaluatie & Kwaliteit: voer de prompt-injectietest (vector A fix-keten, vector B directe PR-tak) uit en registreer datum/run/uitkomst in `docs/ai-evaluation.md`; vul review-steekproef in voor recente AI-PRs (inclusief reject/red-team gevallen) en koppel aan merge-besluiten.
- [CRITICAL] Strategie & Governance / proces: activeer `required_pull_request_reviews` (en overweeg `enforce_admins`) in branch protection, of leg een compenserende controle met aantoonbaar reviewbewijs vast; los de open scan-PR backlog op (review/merge/close met reden).
- [HIGH] Modelontwikkeling & Experimentatie: voeg reproduceerbare evaluatie-runbooks toe (vaste inputs/seeds/config), baseline/vergelijkingsnotities en modelregistratie-light voor gebruikte modellen/prompts.
- [HIGH] Monitoring & Rapportage: kwantificeer self-healing businesswaarde (MTTR, geslaagde fixes, vermeden handmatige interventies, tokenkosten) in dashboard en rapporteer terug aan team/owner.
- [HIGH] Data & Infrastructuur: formaliseer datakwaliteitscheck op seed/testdata en documenteer representativiteits/bias-overwegingen voor AI-evaluatiesets.
- [MEDIUM] Strategie & Governance: voeg lightweight AI-impact-assessment template toe voor nieuwe AI-workflows/use-cases en periodieke enablement-check.

## Bronnen & geanalyseerd
- `AGENTS.md`, `DEVELOPMENT.md`, `TEST-AUTOMATION.md`, `MOBILE.md`, `README.md`
- `docs/ai-vision.md`, `docs/ai-development.md`, `docs/ai-evaluation.md`, `docs/ai-rollback.md`, `docs/data-retention.md`
- `.github/workflows/` (16 workflows; self-heal markers in 9): `opencode.yml` (@v1.18.32, allowlist Steavy), `ci.yml`, `unit-ci.yml`, `dast.yml`, `sast.yml`, `docker-publish.yml`, `stryker-pages.yml`, `allure-pages.yml`, `mobile-build-publish.yml`, `mobile-build-publish-emulator.yml`, etc.
- `vitest.config.ts`, `stryker.config.mjs` aanwezig
- `git log --since=2026-12-24 --oneline origin/main` op cerios-clinic (geen commits; `origin/main` = `0e93968`)
- MCP tools: `quality-coach.ai_readiness_scan` (Cerios Clinic template + 60 antwoorden, overall 45.0%), `quality_gate_check` (pull_request, niet volledig aantoonbaar), `gh-workflow-fix.health` (14 done, 1 exhausted, latest 2026-12-24T09:10:13Z). `pipeline_health`/`defect_trend_analysis` niet opgehaald (401 Unauthorized in MCP-context).

---
*Generated with Quality Transformation Coach MCP (AI Readiness Scan) + repo evidence*
