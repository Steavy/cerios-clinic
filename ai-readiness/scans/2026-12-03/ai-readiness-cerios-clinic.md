# AI Readiness Scan: Cerios Clinic
**Datum:** 2026-12-03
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

*Overall-score ongewijzigd t.o.v. 2026-11-12 (51.7%); de correctie van
E&K-6 (geen externe reviews) blijft verwerkt. `git log --since=2026-11-12`
toont alleen `a9cd357` (2026-11-13, "Update AGENTS.md with mandatory session
start checklist") en de revert `31e322b` (2026-11-13) — netto geen inhoudelijke
wijziging in AI-docs, self-heal-markeringen of evaluatieprocedures. Werkboom was
bij aanvang schoon. Alle 60 vragen zijn opnieuw via de quality-coach MCP-server
beantwoord. De indexregel voor 2026-11-26 claimt rapporten, maar
`ai-readiness/scans/2026-11-26/` is leeg; deze run is de eerste sinds 2026-11-12
met opgeslagen rapportbestanden.

Externe signalen deze run: pipeline-gezondheid **93.3%** over 30 runs
(Ø **98.5s**, was 100.0% / Ø 96.1s; gemelde failure-run `46780383952`);
defect-trend **35 issues / 13 open** (alle `medium`; ander queryvenster dan
eerdere runs); `gh-workflow-fix` **12 ketens afgerond / 1 uitgeput**, laatste
event **2026-12-03 00:53 UTC**. Branch protection `main` antwoordt met
`HTTP/2.0 200`: `required_status_checks.strict = true`, contexts
`["Type-check, Lint & Format","Unit Tests"]`,
`required_conversation_resolution = true`, maar
`required_pull_request_reviews = null` en `enforce_admins = null`. Dat bevestigt:
verplichte checks én opgeloste conversaties, maar geen afdwingbare menselijke
approve. `quality_gate_check(pull_request)` blijft
`all_required_passed: false` (Code Review, Tests Passing en No Critical Issues
`false`; Coverage `true` met `threshold: 70`, `actual: null`).*

## Sterke punten
- **AI-visie en bestuur gedocumenteerd (S&G +0,+1,+3,+4,+6,+10,+11,+7):**
  `docs/ai-vision.md` legt visie, eigenaarschap (AI Owner, Data Owner,
  Review Board), use-cases, gedragscode, risicoclassificatie, AI Act/AVG-lijn,
  enablement en een kwartaalreview vast; `docs/data-retention.md` benoemt de
  data-eigenaar en retentie. De wekelijkse scan + incident-leerlus blijven
  operationeel (deze run is opnieuw zo'n cyclus).
- **Data & Infrastructuur (66.7%, 8/12):** gescheiden omgevingen
  (docker-compose demo, Minikube/K3s, productie), `docs/data-retention.md` met
  KEEP_DAYS/retentie, betrouwbare CI-infrastructuur (self-hosted runners,
  GHCR i.p.v. Docker Hub voor Mailpit sinds PR #74, 1 replica in PR #75,
  Keycloak-hostname in PR #76), versiebeheer op fixtures en compute-capaciteit.
- **Modelkeuze, versies en tracking (M&E +0,+1,+2,+4,+5,+10):**
  `docs/ai-development.md` beschrijft probleem/succesdefinitie,
  modelkeuze-afweging, promptstructuur, versies en actie-pad; de actie is
  gepind op `anomalyco/opencode/github@v1.18.32` en `/oc` is beperkt tot
  `Steavy`. Per-run state/report bestaan in de self-heal-bediening, net als in
  de gedeelde `Steavy/opencode-fix`-inhoud (16 prompts, laatste push
  2026-09-25).
- **Herhaalbare evaluatieprocedure aanwezig (E&K +2,+9):** `docs/ai-evaluation.md`
  beschrijft de herhaalbare prompt-injectietest, de
  relevantie/coherentie/hallucinatie-checks, de steekproef met menselijke
  domeinexpert en de kwantitatieve/kwalitatieve livegangdrempel; de
  actuele-repo-tabel markeert de procedure nog als "nog geen" toegepast. De
  technische evaluatie is wel sterk: `vitest` met `vitest.config.ts`,
  `stryker.config.mjs` met mutant thresholds 80/60, packages/tests, lint/format
  en type-check in CI.
- **Monitoring, audit en rollback (M&R +0,+2,+4,+5,+6,+7,+8,+11):**
  `docs/ai-rollback.md`, monitoringkoppeling, per-sessie logs/reports,
  tokenverbruik-dashboard, endpoint-healthchecks en chaos-smoke-tests; 16
  workflows waarvan 9 met `# self-heal: true` (`ci`, `unit-ci`, `dast`, `sast`,
  `docker-publish`, `stryker-pages`, `allure-pages`, `mobile-build-publish`,
  `mobile-build-publish-emulator`); test- en kwaliteitsrapportage via Allure,
  SAST/DAST en Stryker. De keten blijft actief (12 afgerond, 1 uitgeput).
- **Traceerbare documentatie-PR's:** de AI-docs zijn via PR #43–#48 en #49
  gemerged en de infrastructuurfixes via PR #74–#76; alle wijzigingen zijn in
  `git log` en PR-titels terug te vinden.

## Aandachtspunten
- **Evaluatie & Kwaliteit (16.7%, 2/12): laagste domein en ongewijzigd sinds de
  E&K-6-correctie op 2026-11-12.** De procedures bestaan op papier
  (`docs/ai-evaluation.md`), maar `review-steekproef`, injectietestresultaten,
  bias-, hallucinatie- en domeinexpert-beoordeling zijn niet als uitgevoerd
  vastgelegd; livegangdrempel en evaluatiedataset ontbreken in de actuele-repo-
  tabel. De PR-data maken dat zwart-op-wit zichtbaar: PR #43 heeft alleen een
  self-review (`COMMENTED`, 2026-09-25 07:13:42Z) en PR's #44–#50, #54 en
  #74–#76 zijn gemerged met **0 reviews / 0 comments**. Ook de nog open
  scan-PR's #51, #52, #53, #55 en #77 en de CI-PR #78 hebben 0 reviews/0
  comments. Branch protection eist wel twee checks en opgeloste conversaties,
  maar geen approve (`required_pull_request_reviews = null`).
- **Strategie & Governance (58.3%, 7/12):** wel visie, eigenaarschap,
  risicoclassificatie, gedragscode, enablement en kwartaalreview. Nog "nee":
  geen businesscase/ROI, geen formeel AI-impact-assessment per use-case, geen
  AI-risicoregister met eigenaar en status, geen expliciete
  leveranciers-/model-exitstrategie en geen periodieke toetsing van de visie
tegen gerealiseerde resultaten. De wekelijkse scan levert wel cadans, maar
de indexregel 2026-11-26 is nu als index-only gemarkeerd omdat de
rapportbestanden ontbreken.
- **Data & Infrastructuur (66.7%, 8/12):** gaten blijven datakwaliteitsmeting,
  versiebeheer van trainingsdata, een geautomatiseerde data-pipeline en
  bias/representativiteitsmonitoring. De GHCR-wijziging (PR #74) en
  replica-fix (PR #75) zijn operationeel relevant, maar niet als
  AI-datakwaliteitsmaatregel gedocumenteerd.
- **Modelontwikkeling & Experimentatie (50.0%, 6/12):** sterk op
  probleemdefinitie, tracking, versies, prompt engineering, techniekeuze en
  modelkeuze-documentatie. Nog "nee": dataset-herkomst, vaste
  seeds/reproduceerbaarheid, modelregistratie, baselinevergelijking,
  iteraties met eindgebruikers en formele validatie door domeinexperts.
- **Monitoring & Rapportage (66.7%, 8/12):** gaten blijven drift-detectie,
  gestructureerde feedback van fixer-prestaties naar teams,
  gebruikersfeedback-loop en gekwantificeerde businesswaarde van de
  self-healing. De pipeline daalde van 100.0% naar 93.3% met één gemelde
  failure-run (`46780383952`); dat vraagt opvolging maar is geen
  kwaliteitsgate-opslag op zich.
- **Publicatieachterstand:** vijf scan-PR's (#51, #52, #53, #55, #77) en de
  CI-retry-PR #78 staan al weken open zonder review. Dat verzwakt de
  traceerbaarheid van eerdere scans ondanks de aanwezige documentatie.

## Recommendations
- [CRITICAL] Maak de beschreven evaluatieprocedure **aantoonbaar uitgevoerd**:
  registreer per kwartaal de injectietest, relevantie/coherentie/hallucinatie-
  beoordeling, de menselijke steekproef en de kwantitatieve én kwalitatieve
  liveganguitspraak in een versiebeheerd eval-logboek; vul de tabel in
  `docs/ai-evaluation.md` niet langer als "nog geen" in. Zonder dit blijft
  E&K op 16.7% en de kwaliteitspoort op `false`.
- [CRITICAL] Maak menselijke review afdwingbaar: zet
  `required_pull_request_reviews` met minimaal 1 approve op `main` (of een
  equivalent beleid als GitHub-Free dit blokkeert) en neem een steekproef van
  AI-afkomstige PR's op in de review-board-agenda. De huidige data (alleen
  self-review op #43, 0 approves op de rest) ondersteunen dit direct.
- [HIGH] Werk de open scan-PR's #51, #52, #53, #55 en #77 bij of sluit ze met
  een expliciete reden; open voor deze run een nieuwe PR
  `docs/ai-readiness-scan-2026-12-03` zodat de keten van index → rapport → PR
  weer compleet is.
- [HIGH] Kwantificeer de businesswaarde van de self-healing (uren bespaard,
  aantal geslaagde herstellingen, tokenkosten per week) en rapporteer die naast
  de ketenstatus in het AI-dashboard; koppel de tokenverbruik-data aan
  `docs/ai-development.md`.
- [HIGH] Onderzoek de ene gefaalde run (`46780383952`) en de stijging van de
  gemiddelde duur; leg de uitkomst vast als observatie in de volgende scan.
- [MEDIUM] Breid `docs/ai-vision.md` uit met een risicoregister (risico,
  eigenaar, status, reviewdatum) en een exitstrategie voor de
  `anomalyco/opencode/github`-actie inclusief versie-pin-beleid.
- [MEDIUM] Definieer datakwaliteitsindicatoren en een
  representativiteitscheck voor de fixtures; documenteer de GHCR/replica-
  wijzigingen als onderdeel van de AI-infrastructuur in `docs/data-retention.md`.

## Bronnen & geanalyseerd
- `docs/ai-vision.md`, `docs/ai-development.md`, `docs/ai-evaluation.md`,
  `docs/ai-rollback.md`, `docs/data-retention.md`, `DEVELOPMENT.md`,
  `AGENTS.md`, `TEST-AUTOMATION.md`, `MOBILE.md`, `README.md`
- `.github/workflows/` — 16 workflows, waarvan 9 met `# self-heal: true`:
  `ci`, `unit-ci`, `dast`, `sast`, `docker-publish`, `stryker-pages`,
  `allure-pages`, `mobile-build-publish`, `mobile-build-publish-emulator`;
  `opencode.yml` met `anomalyco/opencode/github@v1.18.32` en `/oc`-allowlist
  `Steavy`
- `vitest.config.ts`, `stryker.config.mjs` (thresholds 80/60), packages/tests,
  Allure-, SAST- en DAST-rapportage
- `git log --since=2026-11-12`: `a9cd357` en `31e322b` (beide 2026-11-13,
  AGENTS.md update + revert); `git status --short` bij aanvang leeg
- GitHub-API: branch protection `main` → `HTTP/2.0 200`,
  `required_status_checks.strict = true`, contexts
  `["Type-check, Lint & Format","Unit Tests"]`,
  `required_conversation_resolution = true`,
  `required_pull_request_reviews = null`, `enforce_admins = null`
- PR-reviews: #43 `COMMENTED` door Steavy (self-review, 2026-09-25);
  #44–#50, #54, #74–#76 gemerged met 0 reviews/0 comments; #51, #52, #53,
  #55, #77, #78 open met 0 reviews/0 comments
- `github.com/Steavy/opencode-fix` (16 prompts, laatste push 2026-09-25)
- MCP-tools (quality-coach): `ai_readiness_scan` (60 vragen, overall 51.7%);
  `pipeline_health` (93.3%, 30 runs, Ø 98.5s, failure-run 46780383952);
  `defect_trend_analysis` (35 issues, 13 open, alle `medium`);
  `quality_gate_check` pull_request (Code Review/Tests/No Critical Issues
  `false`, `all_required_passed: false`); `gh-workflow-fix_health` (12 ketens
  afgerond, 1 uitgeput; laatste event 2026-12-03 00:53 UTC)

---
*Generated by Quality Transformation Coach MCP Server*
