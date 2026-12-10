# AI Readiness Scan: Cerios Clinic
**Datum:** 2026-12-10
**Framework:** AI Readiness Scan MVP1
**Overall Score:** 51.7%

## Domain Scores
| Domain | Score | Level |
|---|---|---|
| Strategie & Governance | 58.3% | Gedefinieerd |
| Data & Infrastructuur | 66.7% | Gedefinieerd |
| Modelontwikkeling & Experimentatie | 50.0% | Gedefinieerd |
| Evaluatie & Kwaliteit | 16.7% | Beginner |
| Monitoring & Rapportage | 66.7% | Gedefinieerd |

*Overall-score ongewijzigd t.o.v. 2026-12-03 (51.7%); domeinscores gelijk
(S&G 58.3%, D&I 66.7%, M&E 50.0%, E&K 16.7%, M&R 66.7%). `git log --since=2026-12-03`
op `origin/main` toont alleen `a18895b` (2026-12-03, "docs: AI Readiness scan 2026-12-03",
aanwezig op de scan-branch) en eerder `31e322b`/`a9cd357` (2026-11-13, AGENTS.md update+revert)
al verrekend in vorige scans. Geen inhoudelijke wijziging aan AI-docs, self-heal-markeringen,
workflows of evaluatieprocedures sinds 2026-12-03. Alle 60 vragen opnieuw beantwoord via
quality-coach MCP `ai_readiness_scan` voor Cerios Clinic op basis van repo-bewijs.*

*Externe signalen (2026-12-10): pipeline-gezondheid **96.7%** over 30 runs
(Ø **93.9s**, was 93.3% / Ø 98.5s op 2026-12-03). Laatste runs tonen 1 failure
(run 48508002381) gevolgd door success; verdere recente runs overwegend success.
Defect-trend: **36 issues / 14 open** (alle `medium`). `gh-workflow-fix` health:
**12 afgerond, 1 uitgeput, 1 running**, laatste event **2026-12-10 08:48:03 UTC**.
Branch protection `main` (eerder 200): required status checks strict met contexts
`Type-check, Lint & Format` en `Unit Tests`, `required_conversation_resolution=true`,
maar `required_pull_request_reviews=null` en `enforce_admins=null` — checks afgedwongen,
menselijke approve niet. `quality_gate_check` `pull_request`: `all_required_passed=false`
(Code Review/Tests Passing/No Critical Issues niet aantoonbaar; Coverage threshold 70,
actual null).*

## Sterke punten
- **AI-visie/governance gedocumenteerd (S&G):** `docs/ai-vision.md` beschrijft visie (AI als developer-tooling, geen beslissingen over personen), doelstellingen, eigenaarschap (AI-owner Steavy), gedragscode, EU AI Act-risicoclassificatie (laag risico) en kwartaalreview. `AGENTS.md` verankert review-plicht, acceptatiecriteria, prompt-injectieregel en traceerbaarheid.
- **Data & infrastructuur volwassen voor deze context (D&I):** `docs/data-retention.md` benoemt data-eigenaar/retentie; synthetische seed/testdata; gescheiden omgevingen (docker-compose/Minikube/demo); CI-infra met self-hosted runners en GHCR; Keycloak/Mailpit/infra fixes traceerbaar in git/PRs. `.github/workflows/` bevat 16 workflows.
- **Modelkeuze/versiebeheer/traceerbaarheid (M&E):** `docs/ai-development.md` legt probleem/succesdefinitie, modelkeuze (`opencode/big-pickle` via lokale OmniRoute), prompt/fix-contract versies en commit-marker (`Co-authored-by`) vast. `opencode.yml` gepind op `anomalyco/opencode/github@v1.18.32` met `/oc` allowlist `["Steavy"]`. 9 workflows dragen `# self-heal: true` (ci, unit-ci, dast, sast, docker-publish, stryker-pages, allure-pages, mobile-build-publish, mobile-build-publish-emulator).
- **Evaluatie-/kwaliteitsfundament aanwezig (E&K):** `docs/ai-evaluation.md` definieert herhaalbare prompt-injectietest en menselijke review-steekproef. Technische poort sterk: typecheck/lint/format/unit tests in CI, vitest+stryker (`vitest.config.ts`, `stryker.config.mjs` threshold 80/60), SAST/DAST, Allure.
- **Monitoring/rollback/transparantie (M&R):** `docs/ai-rollback.md` beschrijft revert-PR procedure, verantwoordelijkheden en wat niet mag. AI-dashboard/fix-rapportage, per-run logs/reports, audittrail via issues/PRs/scanrapporten. Branch protection dwingt CI-checks en conversation resolution af.
- **Self-healing keten actief:** `gh-workflow-fix` health toont 12 afgerond/1 uitgeput/1 running, laatste event 2026-12-10 08:48:03 UTC.

## Aandachtspunten
- **Evaluatie & Kwaliteit (16.7%, Beginner) — laagste domein:** procedures staan in `docs/ai-evaluation.md`, maar uitvoering niet aantoonbaar geregistreerd (geen ingevulde injectietestresultaten/review-steekproeftabel voor recente periode). Geen bias/hallucinatie/calibratie/evaluatiedataset/livegangdrempel als uitgevoerd bewijs. Eerdere observatie blijft: menselijke approves ontbreken historisch op veel PRs; branch protection vereist geen PR-review (`required_pull_request_reviews=null`). `quality_gate_check` meldt Code Review/Tests Passing/No Critical Issues niet aantoonbaar.
- **Strategie & Governance (58.3%):** geen governance-board, geen businesscase/maatschappelijke-impactbeoordeling per initiatief, geen formeel AI-impact-assessment, AI-skilling niet structureel aangetoond; AI Act/AVG-lijn benoemd maar niet als blijvend aantoonbaar compliance-proces geborgd.
- **Data & Infrastructuur (66.7%):** datakwaliteitsmeting, feature-store/bias-representativiteitsmonitoring en geautomatiseerde trainings/validatiedata-pipeline ontbreken of zijn niet aantoonbaar; compute-schaal voor modelontwikkeling beperkt relevant maar niet expliciet.
- **Modelontwikkeling & Experimentatie (50.0%):** dataset-herkomst voor training/evaluatie niet formeel; reproduceerbaarheid (vaste seeds/config) beperkt; modelregistratie/baselinevergelijking/gebruikersfeedback-iteraties/domeinexpertvalidatie ontbreken.
- **Monitoring & Rapportage (66.7%):** performance-terugkoppeling naar teams, gebruikersfeedbackloop en businesswaarde-meting niet aantoonbaar gekwantificeerd; geautomatiseerde retraining niet van toepassing/niet ingericht. Eén recente CI-failure (run 48508002381) vraagt opvolging ondanks 96.7% overall.
- **Publicatieachterstand scan-PRs:** open docs-PRs #79/#77/#55/#53/#52/#51 (en #78 CI) staan open; 2026-12-03 PR #79 nog niet gemerged. Dit vertraagt zichtbaarheid in cerios-clinic repo.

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
- `git log --since=2026-12-03 --oneline` op cerios-clinic (alleen `a18895b` op scan-branch), status schoon
- MCP tools: `quality-coach.ai_readiness_scan` (Cerios Clinic template + antwoorden), `pipeline_health` (96.7%, 30 runs, Ø93.9s, laatste failure 48508002381), `defect_trend_analysis` (36 issues, 14 open, medium), `quality_gate_check` (pull_request, niet volledig aantoonbaar), `gh-workflow-fix.health` (12 done, 1 exhausted, 1 running, latest 2026-12-10T08:48:03Z)
- GitHub context: open PRs #79/#78/#77/#55/#53/#52/#51/#38/#32/#31 (o.a. open scan-PR backlog)

---
*Generated with Quality Transformation Coach MCP (AI Readiness Scan) + repo evidence*
