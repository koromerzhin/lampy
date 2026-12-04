# lampy

[![Continuous Integration](https://github.com/koromerzhin/lampy/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/koromerzhin/lampy/actions)
[![Version](https://img.shields.io/github/package-json/v/koromerzhin/lampy)](CHANGELOG.md)

> Stack LAMP locale sur Docker Swarm — MariaDB, Redis, Mercure, Mailpit,
> phpMyAdmin, Portainer et Traefik — pilotée par [Task](https://taskfile.dev/).

## Services

| Service | Image | Accès |
| ------- | ----- | ----- |
| `traefik` | `traefik:v3.8.0` | <https://proxy.traefik.me> (dashboard) |
| `mercure` | `dunglas/mercure:v1.1.7` | interne (`/.well-known/mercure`) |
| `redis` | `redis:8.12.0` | interne |
| `mariadb` | `mariadb:13.1.2` | `127.0.0.1:3306` |
| `mailtest` | `axllent/mailpit:v1.34.1` | <https://mailtest.traefik.me> |
| `phpmyadmin` | `phpmyadmin/phpmyadmin:5.2.3` | <https://phpmyadmin.traefik.me> |
| `portainer` | `portainer/portainer-ce:2.45.4` | <https://portainer.traefik.me> |
| `reverse` | `alpine:3.25` | one-shot : certificats `traefik.me` |

`reverse` génère les certificats dans le volume `traefik_certs`, puis s'arrête.
Les frontaux sont sur le réseau overlay `proxylampy`, les backends sur
`serverlampy` (voir `docker-compose.yml`).

## Prérequis

- [Task](https://taskfile.dev/) et Docker en mode Swarm
- Node.js 22 (`nvm use`, version dans `.nvmrc`) pour le lint et la release
- `openssl` pour le hash du dashboard
- `go` pour `actionlint` (`task lint:action`)

## Installation

```sh
git clone --recursive https://github.com/koromerzhin/lampy.git
cd lampy
npm ci
```

`taskfiles/` est un sous-module Git : clonez avec `--recursive`, ou lancez
`git submodule update --init` après coup.

## Configuration

```sh
task env:init       # crée .env depuis .env.example, sans écraser l'existant
task env:validate
```

Le fichier `.env` n'est jamais committé. Renseignez les mots de passe et les
clés JWT Mercure (`openssl rand -hex 32`).

`ADVERTISEADDR` peut rester vide : l'adresse d'annonce Swarm est alors
auto-détectée. Une valeur fournie mais absente des interfaces locales est
ignorée au profit de l'adresse détectée.

Mot de passe du dashboard Traefik (utilisateur `admin`) :

```sh
task dashboard-password
task dashboard-password DASHBOARD_PASSWORD='mon-secret'
```

Le hash APR1 est réécrit dans `traefik/middlewares.yml` ; redéployez ensuite
avec `task deploy`.

Validation finale :

```sh
task env:validate
docker compose config --quiet
```

## Déploiement

Tout-en-un :

```sh
task exec
```

Enchaîne : initialisation Swarm → réseaux `proxylampy`/`serverlampy` → pull
des images → `docker stack deploy` → attente des 7 services → liste.

Étapes séparées (utile pour redéployer après une modification) :

```sh
task swarm-init
task create-network
task getpull-image
task deploy
task waiting
task ls
```

Les montages `${PWD}` de `docker-compose.yml` supposent un lancement depuis la
racine du dépôt.

## Import SQL

```sh
task sql FILE=mariadb_init/01_django.sql
task sql FILE=../django/database_init/01_django.sql
task exec SQL_FILE=mariadb_init/01_django.sql
```

Le fichier est lu depuis l'hôte puis envoyé via stdin : il n'a pas besoin
d'être copié dans `mariadb_init/`. `SQL_FILE` est optionnel sur `task exec`.

## Usage quotidien

```sh
task ls              # état des services de la stack
task waiting         # attend que chaque service soit 1/1
task bash:mariadb    # shell dans un service (mariadb, redis, mercure, …)
task --list          # liste complète des tâches
```

Certificats locaux (`traefik.me`, auto-signés) : `task trust-cert` les ajoute
au trust store système et aux navigateurs, `task untrust-cert` les retire.

## Qualité

```sh
npm ci
task lint:all
```

`lint:all` enchaîne `lint:yml`, `lint:md`, `lint:action` et `lint:docker` ; les
fichiers de `taskfiles/` sont ignorés pour YAML et Markdown. La CI
(`.github/workflows/ci.yml`) exécute aussi un déploiement complet dans le job
`launch`, afin de détecter un `.env` incomplet ou une image cassée.

## Publication

```sh
npm run release
```

`release-it` exige la branche `main`, lance `task lint:all` avant de versionner
et met à jour `CHANGELOG.md`.

## ⚠️ Usage local uniquement

Cette stack est calibrée pour un poste de développement : hub Mercure ouvert
(`ALLOW_ANONYMOUS`, CORS `*`), certificats `traefik.me` générés en local et
dashboard Traefik protégé par un simple basic-auth. Ne l'exposez pas telle
quelle sur un réseau non maîtrisé.

## 🤝 Contribution

Contributions, issues et demandes de fonctionnalités sont bienvenues :
[issues](https://github.com/koromerzhin/lampy/issues).

## 📝 Licence

Projet sous licence MIT, © 2019 [koromerzhin](https://github.com/koromerzhin).

## ✨ Contributeurs

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/koromerzhin"><img src="https://avatars0.githubusercontent.com/u/308012?v=4" width="100px;" alt=""/><br /><sub><b>Le TOULLEC Martial</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apps/mend-bolt-for-github"><img src="https://avatars.githubusercontent.com/in/16809?v=4" width="100px;" alt=""/><br /><sub><b>mend-bolt-for-github[bot]</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apps/renovate"><img src="https://avatars.githubusercontent.com/in/2740?v=4" width="100px;" alt=""/><br /><sub><b>renovate[bot]</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/apps/dependabot"><img src="https://avatars.githubusercontent.com/in/29110?v=4" width="100px;" alt=""/><br /><sub><b>dependabot[bot]</b></sub></a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://www.mend.io/free-developer-tools/renovate/"><img src="https://avatars.githubusercontent.com/u/25180681?v=4" width="100px;" alt=""/><br /><sub><b>Mend Renovate</b></sub></a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->
