# adc-ci

CI de seguridad **centralizada** para todos los repos de `A-Digital-Cafe` (root
`ADC-platform` + presets). La lógica vive una sola vez aquí, como
[reusable workflow](.github/workflows/security-suite.yml); cada repo solo lleva
un caller fino ([`templates/security.yml`](templates/security.yml)).

> **Este repo debe ser PÚBLICO.** Un reusable workflow en repo privado no puede
> ser invocado por repos públicos. El workflow no contiene secrets; se inyectan
> en runtime (el caller pasa solo los secrets SMTP requeridos en el job weekly).

## Qué corre

| Herramienta | Qué hace | Cuándo |
| --- | --- | --- |
| **Semgrep** (`--config auto`) | SAST estático | PR aprobado · semanal |
| **OSV-Scanner** | Vulns de dependencias + **licencias** (alternativa libre a FOSSA) | PR aprobado · semanal |
| **Trivy** (`config`) | Misconfig de Dockerfiles / docker-compose (solo si el repo tiene) | PR aprobado · semanal |
| **OSSF Scorecard** | Prácticas de seguridad del repo (score 0-10 + recomendaciones por check) | semanal · manual |
| **Email** | Resumen por mail, **solo si hay algo que mirar** (ver abajo) | semanal · manual |

### Scorecard: qué checks se reportan

Solo los de `SCORECARD_CHECKS` (env del reusable): `Binary-Artifacts`,
`Branch-Protection`, `Dangerous-Workflow`, `License`, `Maintained`,
`Security-Policy`, `Token-Permissions`, `Vulnerabilities`. El score global del
resumen es la media de ese subconjunto.

> El recorte se aplica **al leer el JSON**, no al ejecutar: `ossf/scorecard-action`
> no permite elegir qué checks corre — no expone input `checks`, y su campo
> `EnabledChecks` (env `ENABLED_CHECKS`) se parsea pero nunca llega a
> `ScorecardOpts.ChecksToRun` (v2.4.0 y `main`); en scorecard v5 `ChecksToRun` solo
> se setea por el flag `--checks` del CLI. La action corre el set completo igual.
> Un check con score `-1` es *inconclusive* (ej. `Branch-Protection` sin PAT de
> admin en repo privado): se muestra como `n/a` y no cuenta como hallazgo.

### Cuándo llega el email

Para no spamear repos sanos, el modo `weekly` manda mail **solo** si hay:
hallazgos de Semgrep · vulnerabilidades de OSV · misconfiguraciones HIGH/CRITICAL
de Trivy · checks de Scorecard con score < 7 · o algún job en `failure`/`cancelled`
(una suite rota también avisa: el silencio se leería como "todo bien").
El asunto refleja el estado: `✅ OK` / `⚠️ N hallazgo(s)` / `❌ FALLÓ`.
El resumen completo queda **siempre** en el Job Summary del run, se mande o no.

### Modos / triggers (definidos en el caller)

- **PR aprobado** (`pull_request_review` = approved) → modo `pr`: Semgrep + OSV +
  Trivy como **gate** (el check falla si hay hallazgos). Corre en contexto del
  repo base, así que es seguro ante PRs de la comunidad (forks).
- **Periódico** (cron cada 4 días, 06:00 UTC) → modo `weekly`: suite completa +
  OSSF Scorecard, report-only + email.
- **Manual** (`workflow_dispatch` desde la pestaña Actions → "Run workflow") →
  report-only; elegís **qué job** correr con `only`
  (`all`/`scorecard`/`semgrep`/`osv`/`trivy`) y, opcional, `email`. Sin selector
  de modo: el manual siempre es report-only (no gatea).

Todos los modos escriben al **Job Summary** del run y, en PR, cada job aparece
como **check**.

> **Repos privados:** la query GraphQL `ListCommits` de Scorecard y su detección
> de SAST necesitan scopes de lectura extra (`actions`, `checks`, `issues`,
> `pull-requests`) además de `contents`+`id-token`. Como el caller solo puede
> acotar el token del reusable, esos scopes se conceden en **ambos** lados (job
> `scorecard` del reusable y jobs `scheduled`/`manual` del caller).
> Ref: <https://github.com/ossf/scorecard-action/issues/1248>.

## Setup (una sola vez)

1. **Crear este repo público** en la org: `A-Digital-Cafe/adc-ci`, y `git push`.
2. **Permitir acceso desde la org** (necesario para que los privados lo invoquen):
   `adc-ci` → Settings → Actions → General → *Access* →
   "Accessible from repositories in the A-Digital-Cafe organization".
3. **Política de Actions de la org**: Settings (org) → Actions → General → permitir
   actions de terceros usadas aquí, o pin por SHA (ya están pineadas).
4. **Secrets de org** (para el email semanal; el caller los pasa explícitos en weekly):
   `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SECURITY_REPORT_TO`.
   Sin estos, el semanal corre igual pero omite el email.
5. **En cada repo** (root + presets): copiar `templates/security.yml` a
   `.github/workflows/security.yml` — lo hace `scripts/distribute-security-ci.sh`
   del monorepo (ver "Cómo actualizar la suite").

## Cómo actualizar la suite

El caller de cada repo fija el reusable **por SHA completo** (Sonar lo exige), así
que un cambio en la lógica no llega solo: hay que re-pinear y redistribuir. Son
**dos commits en este repo** más uno por repo consumidor:

```bash
# 1. Editar la lógica y commitear SOLO el reusable.
git commit -- .github/workflows/security-suite.yml
SHA=$(git rev-parse HEAD)

# 2. Re-pinear el template con ese SHA (las 3 referencias: pr / scheduled / manual).
sed -i "s|security-suite.yml@[0-9a-f]\{40\}|security-suite.yml@$SHA|g" templates/security.yml

# 3. Copiar el caller a todos los repos (root + private + adc-ci + presets/* + desktop/*).
bash ../scripts/distribute-security-ci.sh

# 4. Commitear el re-pin acá (templates/ + el propio .github/workflows/) y en cada repo.
```

> **Orden de push:** `adc-ci` primero. Los callers apuntan a un SHA de este repo;
> si se pushean antes, referencian un commit inexistente y su CI falla.

Cambiar solo el caller (triggers, permisos, inputs) no necesita el paso 1: se edita
`templates/security.yml`, se redistribuye y se commitea. El `# main` del trailer de
cada `uses:` documenta de qué rama salió el SHA.

## SonarQube

SonarQube ya está configurado desde su web y postea sus propios checks en los PR
vía la GitHub App / análisis automático. **No** se añade ningún `sonar-scanner`
aquí para no duplicar ni pisar esa integración. Esta suite es complementaria.

## Licencias permitidas

La allowlist (env `ALLOWED_LICENSES` del reusable) es report-only. Ajustala ahí
si algún preset necesita otra licencia.
