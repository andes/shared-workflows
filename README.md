# shared-workflows

Workflows reutilizables de GitHub Actions para los repositorios de Andes. Cada repo los llama con `workflow_call` en lugar de copiar el YAML.

## Conflictos de merge

`.github/workflows/label-merge-conflicts.yml` pone un label cuando un pull request tiene conflictos de merge y lo saca cuando ya no los tiene. El nombre del label es un input; el default es `Conflictos`.

Ese label tiene que existir de antemano en el repositorio que llama. El token del workflow tiene `contents: read` y `pull-requests: write`: alcanza para poner y sacar labels en un pull request, y no para crear el label.

### Cómo llamarlo

El caller tiene que usar `pull_request` con los tipos `opened`, `synchronize` y `reopened`. Además, para re-chequear los PRs abiertos cuando avanza la rama base, tiene que agregar `push` a esa rama.

Los pull requests de estos repos salen de ramas del mismo repositorio. Con `pull-requests: write`, el token de `pull_request` puede etiquetar. Un pull request que viene de un fork sigue con el token de solo lectura y este workflow no le pone el label.

Este workflow solo consulta la API: no hace checkout del head del pull request y no ejecuta código del pull request. El caller tiene que mantener esa misma restricción.

GitHub calcula `mergeable_state` en segundo plano. En el payload del webhook el valor suele llegar `unknown` o `null`, así que el workflow vuelve a pedir el pull request y reintenta hasta tener un estado definitivo. `dirty` significa que hay conflictos.

En el evento `push`, el workflow lista los PRs abiertos cuya base es la rama pusheada y actualiza el label de cada uno. Sin este trigger, un PR puede quedar con el label viejo cuando la rama base avanza y el PR no recibe un `synchronize`.

```yaml
name: Label merge conflicts

on:
  pull_request:
    types: [opened, synchronize, reopened]
  push:
    branches: [master] # la rama base del repositorio

permissions:
  contents: read
  pull-requests: write

jobs:
  conflicts:
    uses: andes/shared-workflows/.github/workflows/label-merge-conflicts.yml@v1
    with:
      label: Conflictos
```

`with.label` es opcional.

## Cambios requeridos y aprobado

`.github/workflows/label-changes-requested.yml` mantiene los labels de revisión: pone `Cambio Requerido` cuando la última review de algún usuario pide cambios, y pone `Aprobado` cuando hay la cantidad de aprobaciones pedida y el pull request no está `En desarrollo`. Mientras una de las dos condiciones no se cumpla, saca el label que no corresponde.

Los labels tienen que existir de antemano en el repositorio que llama. El token tiene `contents: read` y `pull-requests: write`, igual que el de conflictos.

El caller lo dispara con `pull_request_review` (`submitted`, `edited`, `dismissed`). No hace checkout del head: solo consulta la API de reviews.

```yaml
name: Changes requested y Aprobado label

on:
  pull_request_review:
    types: [submitted, edited, dismissed]

permissions:
  contents: read
  pull-requests: write

jobs:
  changes-requested:
    uses: andes/shared-workflows/.github/workflows/label-changes-requested.yml@v1
    with:
      changes_requested_label: Cambio Requerido
      approved_label: Aprobado
      in_progress_label: En desarrollo
      min_approvals: 2
```

`min_approvals` es `number`, con default `2`. Los tres labels de `with` son opcionales y coinciden con los defaults.

## Pull request vinculado a Andes

`.github/workflows/label-andes.yml` pone el label `Andes` cuando el body del pull request linkea un pull request de `andes/app` o `andes/api`, y lo saca cuando deja de hacerlo. El patrón es fijo: `https://github.com/andes/(app|api)/pull/<n>`.

El caller lo dispara con `pull_request` (`opened`, `edited`, `synchronize`, `reopened`). El label es un input con default `Andes`.

```yaml
name: Andes linked PR label

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write

jobs:
  andes-linked:
    uses: andes/shared-workflows/.github/workflows/label-andes.yml@v1
    with:
      label: Andes
```

## Labeler

`.github/workflows/labeler.yml` aplica labels según los archivos que toca el pull request. Usa `actions/labeler` v7.0.0 pinneado (`bf12e9b00b37c5c0ca2b87b79b2daf7891dbda13`) en `ubuntu-26.04`. La config de globs no vive acá: cada repo mantiene su `.github/labeler.yml` en el formato de v7.

```yaml
name: Pull Request Labeler

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  triage:
    uses: andes/shared-workflows/.github/workflows/labeler.yml@v1
```

En api el archivo de globs queda así:

```yaml
script:
  - changed-files:
      - any-glob-to-any-file: scripts/*
config:
  - changed-files:
      - any-glob-to-any-file: config.private.ts.example
```

`configuration-path`, `sync-labels` y `dot` son inputs. Los defaults son `.github/labeler.yml`, `false` y `true`.

## Node CI

`.github/workflows/node-ci.yml` hace checkout, instala Node y corre los comandos del caller. No incluye el `cp` de la config ni el límite de memoria de `tsc`: eso es de api y entra en `commands`. El runner default es `ubuntu-26.04`. api pasa `ubuntu-22.04` para conservar el build actual. Node default es `22.x` y el install default es `npm ci`. `cache` default es vacío y no pide caché explícita. Acepta `npm`, `yarn` o `pnpm`. app pasa `npm` para cachear el lockfile.

```yaml
name: Build and test

on: [push]

permissions:
  contents: read

jobs:
  build:
    uses: andes/shared-workflows/.github/workflows/node-ci.yml@v1
    with:
      runner: ubuntu-22.04
      node-version: 22.x
      commands: |
        cp config.private.ts.example config.private.ts
        npm run lint
        NODE_OPTIONS=--max-old-space-size=4096 npm run tsc
        npm run test
```

Los comandos llegan por variable de entorno y se ejecutan con `bash -euo pipefail`.

El ref es el tag flotante `v1`. Cada release 1.x lo mueve al commit publicado, así que los callers siguen en la versión 1 sin cambiar el YAML. El tag aparece con el primer release estable 1.x.

Si este repositorio es privado, en Settings → Actions → General → Access hay que permitir que lo usen los demás repositorios de la organización.

## Semantic release

`.github/workflows/semantic-release.yml` publica en GitHub a partir de commits convencionales (`feat`, `fix`, y `BREAKING CHANGE` para un major). En este repo, `.releaserc.json` también publica un patch por los bumps de Dependabot (`build(deps)` y `chore(deps)`), así el tag `v1` se mueve y los callers reciben el pin nuevo. El default no publica en npm. Corre en `ubuntu-26.04`, con Node 22, y el token tiene `contents: write`, `issues: write` y `pull-requests: write`.

`floating_tag` default es `false`: no mueve tags. En `true`, después de un release estable mueve `v<major>` a ese commit. Un prerelease no lo mueve. Este repo lo prende en su caller para que `v1` siga la línea 1.x. Un 2.0.0 mueve `v2` y deja `v1` quieto.

`.github/workflows/release.yml` lo dispara en cada push a `main`, llamando al archivo de este mismo commit. La llamada de este repo a `andes/shared-workflows/.github/workflows/semantic-release.yml@v1` queda pendiente: el tag todavía no existe.

`branches` default es `['main']` y pisa el `branches` de la config del repo. `skip_npm` default es `true`: con eso no se publica en npm y se reemplazan los plugins de esa config. En `false` usa los plugins de la config del repo y corre `npm ci` solo si hay `package-lock.json`. `dry_run` default es `false`. En `true` analiza y no publica. El tag flotante, si está prendido, tampoco se mueve: la action igual informa un release, así que ese paso mira los dos inputs. Si publicó y no es dry run, el workflow devuelve `published`, `version` (sin la `v`, por ejemplo `5.148.1`), `sha` y `short_sha`. Si no publicó, quedan vacíos. `npm_token` hace falta solo cuando el paquete se publica. `release_token` es opcional; si no está, se usa el `GITHUB_TOKEN` del caller.

api y app publican desde `master`. El caller tiene que pasar esa rama. Esos repos ya tienen la config de semantic-release en `package.json` (`changelog`, `git`, `npmPublish: false`) y el secreto `DEPLOY_TOKEN`, así que no hay que crear otro.

```yaml
jobs:
  release:
    uses: andes/shared-workflows/.github/workflows/semantic-release.yml@v1
    secrets:
      release_token: ${{ secrets.DEPLOY_TOKEN }}
    with:
      branches: "['master']"
      skip_npm: false
      dry_run: true
```

`skip_npm: false` deja los plugins del `package.json`. `dry_run: true` sirve para probar ese análisis en `master` sin publicar. El cron de cada repo queda en el caller.

## Título del pull request

`.github/workflows/pr-title.yml` falla el pull request si el título no es un commit convencional: `tipo(scope): descripción`. El tipo va en minúscula y el scope es opcional. El subject no puede quedar vacío. `Feat:` y `Chore:` fallan.

Cuando el merge es squash, GitHub usa ese título como mensaje del commit. semantic-release solo lee la primera línea, así que el título es el mensaje que publica.

El revert que arma GitHub se llama `Revert "..."`. Ese título falla. Hay que retitularlo a `revert:` antes de mergear. `revert: feat(scope): descripción` pasa.

`.github/workflows/pr-title-check.yml` llama al archivo de este mismo commit en `pull_request` (`opened`, `edited`, `synchronize`, `reopened`). No corre en un push a `main`.

```yaml
name: PR title

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions:
  pull-requests: read

jobs:
  title:
    uses: andes/shared-workflows/.github/workflows/pr-title.yml@v1
```

## Imagen de Docker

`.github/workflows/docker-image.yml` construye una imagen y la publica en Docker Hub. El registry es Docker Hub, en el namespace `andesnqn`. No es GHCR ni Artifactory. El nombre de la imagen llega por input; el workflow no lo deja fijo.

El primer caller es `andes/api`: imagen `andesnqn/api`, Dockerfile en la raíz del repo. `dockerfile` default es `Dockerfile` y `context` default es `.`, así que ese caller no los pasa.

Corre en `ubuntu-latest`. Los repos son públicos. El token tiene `contents: read`. Hace checkout del repo que llama, con `persist-credentials: false`, entra a Docker Hub, y hace build y push de `linux/amd64`. El push no es opcional. `ref` es opcional: si viene, el checkout usa ese commit. Si no, usa el del caller. El release pasa el commit que publicó.

`image` es el nombre en Docker Hub, sin tag y en minúsculas. `tags` es uno o más tags separados por coma. Cada tag tiene que matchear `^[A-Za-z0-9_][A-Za-z0-9_.-]{0,127}$`. Si alguno no matchea, el job falla antes del build. `feat/PACS-7` no es un tag válido. El caller pasa el SHA corto del commit.

Los secrets `dockerhub_username` y `dockerhub_token` son requeridos. El caller los pasa desde `secrets.DOCKERHUB_USERNAME` y `secrets.DOCKERHUB_TOKEN` de su propio repo. Este repositorio no los declara.

El tag flotante `v1` está en `4c9413a` y no incluye este archivo hasta el próximo release 1.x. El caller de prueba apunta al SHA del commit, no a `@v1`. Después de ese release, el ref pasa a `@v1`.

```yaml
name: Docker image

on:
  push:
    branches: [master]

permissions:
  contents: read

jobs:
  sha:
    runs-on: ubuntu-latest
    outputs:
      short: ${{ steps.out.outputs.short }}
    steps:
      - id: out
        run: echo "short=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

  image:
    needs: sha
    uses: andes/shared-workflows/.github/workflows/docker-image.yml@v1
    with:
      image: andesnqn/api
      tags: ${{ needs.sha.outputs.short }}
    secrets:
      dockerhub_username: ${{ secrets.DOCKERHUB_USERNAME }}
      dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}
```

## Publicar en npm

`.github/workflows/npm-publish.yml` publica un paquete en npm con Trusted Publishing (OIDC). No usa `NPM_TOKEN`: el job pide un token de identidad a GitHub y npm lo valida. Corre en `ubuntu-26.04` con Node 24, que trae npm 11. Trusted Publishing necesita npm 11.5.1 o superior y el workflow lo verifica antes de publicar. La provenance se genera con `--provenance`.

### Configurar npm (una vez por paquete)

En npmjs.com → paquete → Settings → Trusted Publisher → GitHub Actions:

- Organization: `andes`
- Repository: el repo que llama
- Workflow filename: el del **caller** (`publish.yml`), no `npm-publish.yml`. npm valida el workflow que dispara el run, no el reusable.
- Environment: vacío, salvo que el job lo declare.
- Allowed actions: solo publicar directo. El dist-tag se fija en el mismo `npm publish`, así que no hace falta manejar dist-tags.

El repo tiene que ser público para que se genere la provenance, y `repository.url` de `package.json` tiene que apuntar a ese repo.

### Inputs

`version` default vacío: usa la de `package.json`. Acepta una `v` inicial. `prerelease_id` agrega `-<id>` a la versión y no se puede combinar con `dist_tag: latest`. `dist_tag` default `latest`. `ref` default vacío: usa el commit del caller. `install` y `build` default vacío: no corren nada. `package_dir` default `.`: es la carpeta del paquete a publicar, por ejemplo `dist` cuando el build lo genera ahí. `build_node_version` default vacío: si se pasa, `install` y `build` corren con esa versión de Node (por ejemplo `18` para Angular) y la publicación siempre corre con `node-version`. `dry_run` default `false`. Devuelve `version`, la versión publicada.

### Cómo llamarlo

npm acepta un solo workflow por paquete, así que prod y dev salen del mismo `publish.yml`. Prod corre semantic-release en cada push a la rama base y, si hay release, publica esa versión con `latest`: el job `prod` usa los outputs `published`, `version` y `sha` del release, así que no depende de que un release de GitHub dispare otro workflow. Dev publica un prerelease con el dist-tag `dev` cuando el pull request lleva el label `publish-dev`.

```yaml
name: Publish

on:
  push:
    branches: [master]
  pull_request:
    types: [labeled, synchronize, reopened]

permissions:
  contents: read

concurrency:
  group: publish-${{ github.ref }}
  cancel-in-progress: false

jobs:
  release:
    if: github.event_name == 'push'
    permissions:
      contents: write
      issues: write
      pull-requests: write
    uses: andes/shared-workflows/.github/workflows/semantic-release.yml@v1
    with:
      branches: "['master']"

  prod:
    needs: release
    if: needs.release.outputs.published == 'true'
    permissions:
      contents: read
      id-token: write
    uses: andes/shared-workflows/.github/workflows/npm-publish.yml@v1
    with:
      version: ${{ needs.release.outputs.version }}
      ref: ${{ needs.release.outputs.sha }}

  dev:
    if: >
      github.event_name == 'pull_request' &&
      github.event.pull_request.head.repo.full_name == github.repository &&
      (github.event.action != 'labeled' || github.event.label.name == 'publish-dev') &&
      contains(github.event.pull_request.labels.*.name, 'publish-dev')
    permissions:
      contents: read
      id-token: write
    uses: andes/shared-workflows/.github/workflows/npm-publish.yml@v1
    with:
      ref: ${{ github.event.pull_request.head.sha }}
      prerelease_id: dev.${{ github.event.pull_request.number }}.${{ github.run_number }}
      dist_tag: dev
```

semantic-release no sube la versión en `package.json`: `npm-publish.yml` la fija al publicar.

El job dev solo corre con pull requests del mismo repositorio: un fork no recibe `id-token`. El label lo pone alguien con permisos de triage, y funciona como compuerta.

Cada push a un pull request con el label publica otro prerelease, porque `github.run_number` cambia. Un prerelease `X.Y.Z-dev.N.M` no mueve `latest`.

## Terraform

`.github/workflows/terraform.yml` corre en el runner group `central-docker` (label `docker-central`).

Usa actions estándar:

- `hashicorp/setup-terraform` (wrapper off)
- `nhedger/setup-sops` cuando `install_sops: true`

Lo andes-específico queda en steps chicos: validar `/opt/andes/terraform-state/<name>`, cargar el dotenv de Infisical a `GITHUB_ENV`, y opcionalmente `pre_script` / `post_apply_script` del caller. Un `pre_script` que necesite exports para Terraform tiene que escribirlos en `GITHUB_ENV`.

En `command: plan` sobre un `pull_request`, por default publica un **comment sticky** en el PR (`<!-- andes-terraform-plan -->`) con el resumen `Plan: …` y el detalle en un `<details>`. Se actualiza en cada push. Apagar con `post_plan_comment: false`. El caller necesita `pull-requests: write`.

Inputs requeridos: `command` (`plan`|`apply`), `working_directory`, `state_name`, `infisical_env_file`.  
Opcionales: `terraform_version` (default `1.17.2`), `require_existing_state`, `export_project_id`, `install_sops`, `sops_version`, `pre_script`, `post_apply_script`, `post_plan_comment` (default `true`).

El caller mantiene `concurrency`, los `if` de plan/apply y el nombre del group. Un solo state: `cancel-in-progress: false`.

```yaml
name: Terraform

on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: terraform-cloudflare
  cancel-in-progress: false

permissions:
  contents: read
  pull-requests: write

jobs:
  plan:
    if: github.event_name == 'pull_request'
    uses: andes/shared-workflows/.github/workflows/terraform.yml@v1
    with:
      command: plan
      working_directory: dns
      state_name: cloudflare
      infisical_env_file: /home/runner-deployer/.config/infisical/cloudflare.env

  apply:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    uses: andes/shared-workflows/.github/workflows/terraform.yml@v1
    with:
      command: apply
      working_directory: dns
      state_name: cloudflare
      infisical_env_file: /home/runner-deployer/.config/infisical/cloudflare.env
```

## Lint

`.github/workflows/lint.yml` corre actionlint 1.7.12 en cada `push` y `pull_request`. Revisa la sintaxis de los workflows de este repositorio, las expresiones `${{ }}` y los scripts de `run`. El binario se baja del release y se verifica con SHA-256. Los errores quedan anotados en el diff con `.github/actionlint-matcher.json`.

actionlint 1.7.12 no conoce el runner `ubuntu-26.04`. `.github/actionlint.yaml` lo declara para que el check no falle por ese label.

## Dependabot

`.github/dependabot.yml` abre un pull request semanal con las actualizaciones de GitHub Actions, agrupadas en un solo PR. El mensaje es `fix(deps)`, que también publica un patch. Cada `uses` está pineado a un commit, con el comentario de versión en la misma línea (`# vX.Y.Z`). Dependabot usa ese comentario para proponer el bump, incluidos los majors.
