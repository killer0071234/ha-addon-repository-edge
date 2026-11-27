# Changelog since v0.4.0
- Merge pull request #41 from killer0071234/ci/pr-labels-concurrency

Fix PR label check failing right after a PR is opened 
- Read PR labels from the API instead of the event payload

Concurrency alone doesn't help: the opened and labeled runs start in the
same second and the wrong one can be cancelled. The action from the shared
workflow checks the labels of the event payload, which are empty for the
opened event. Check the current labels via the API after a short delay.

Claude-Session: https://claude.ai/code/session_014aMqxthjudLEvneLvEuKx4 
- Cancel outdated PR label checks

Dependabot (and gh pr create --label) add labels right after opening a
PR. The 'opened' run then fails with 'No labels defined' and can finish
after the 'labeled' run, leaving a red Verify check. A per-PR concurrency
group cancels the older run so the latest label state decides.

Claude-Session: https://claude.ai/code/session_014aMqxthjudLEvneLvEuKx4 
- Merge pull request #22 from killer0071234/dependabot/pip/cybroscgiserver/rootfs/usr/local/bin/scgi_server/watchdog-6.0.0

Bump watchdog from 4.0.0 to 6.0.0 in /cybroscgiserver/rootfs/usr/local/bin/scgi_server 
- Merge pull request #23 from killer0071234/dependabot/pip/cybroscgiserver/rootfs/usr/local/bin/scgi_server/aiomysql-0.3.2

Bump aiomysql from 0.2.0 to 0.3.2 in /cybroscgiserver/rootfs/usr/local/bin/scgi_server 
- Merge pull request #37 from killer0071234/dependabot/github_actions/hassio-addons/workflows/dot-github/workflows/app-ci.yaml-5.0.0

Bump hassio-addons/workflows/.github/workflows/app-ci.yaml from 4.0.0 to 5.0.0 
- Merge branch 'main' into dependabot/pip/cybroscgiserver/rootfs/usr/local/bin/scgi_server/watchdog-6.0.0 
- Merge branch 'main' into dependabot/pip/cybroscgiserver/rootfs/usr/local/bin/scgi_server/aiomysql-0.3.2 
- Merge branch 'main' into dependabot/github_actions/hassio-addons/workflows/dot-github/workflows/app-ci.yaml-5.0.0 
- Merge pull request #25 from killer0071234/dependabot/pip/cybroscgiserver/rootfs/usr/local/bin/scgi_server/django-6.1.1

Bump django from 5.2.17 to 6.1.3 in /cybroscgiserver/rootfs/usr/local/bin/scgi_server 
- Merge pull request #24 from killer0071234/dependabot/pip/cybroscgiserver/rootfs/usr/local/bin/scgi_server/pymysql-1.2.3

Bump pymysql from 1.1.1 to 1.2.4 in /cybroscgiserver/rootfs/usr/local/bin/scgi_server 
- Merge pull request #26 from killer0071234/dependabot/pip/cybroscgiserver/rootfs/usr/local/bin/scgi_server/paho-mqtt-2.1.0

Bump paho-mqtt from 2.0.0 to 2.2.0 in /cybroscgiserver/rootfs/usr/local/bin/scgi_server 
- Merge pull request #35 from killer0071234/dependabot/github_actions/hassio-addons/workflows/dot-github/workflows/lock.yaml-5.0.0

Bump hassio-addons/workflows/.github/workflows/lock.yaml from 4.0.0 to 5.0.0 
- Merge pull request #36 from killer0071234/dependabot/github_actions/hassio-addons/workflows/dot-github/workflows/app-deploy.yaml-5.0.0

Bump hassio-addons/workflows/.github/workflows/app-deploy.yaml from 4.0.0 to 5.0.0 
- Merge pull request #38 from killer0071234/dependabot/github_actions/hassio-addons/workflows/dot-github/workflows/labels.yaml-5.0.0

Bump hassio-addons/workflows/.github/workflows/labels.yaml from 4.0.0 to 5.0.0 
- Merge pull request #39 from killer0071234/dependabot/github_actions/hassio-addons/workflows/dot-github/workflows/pr-labels.yaml-5.0.0

Bump hassio-addons/workflows/.github/workflows/pr-labels.yaml from 4.0.0 to 5.0.0 
- Bump django in /cybroscgiserver/rootfs/usr/local/bin/scgi_server

Bumps [django](https://github.com/django/django) from 5.2.17 to 6.1.3.
- [Commits](https://github.com/django/django/compare/5.2.17...6.1.3)

---
updated-dependencies:
- dependency-name: django
  dependency-version: 6.1.1
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com> 
- Bump pymysql in /cybroscgiserver/rootfs/usr/local/bin/scgi_server

Bumps [pymysql](https://github.com/PyMySQL/PyMySQL) from 1.1.1 to 1.2.4.
- [Release notes](https://github.com/PyMySQL/PyMySQL/releases)
- [Changelog](https://github.com/PyMySQL/PyMySQL/blob/main/CHANGELOG.md)
- [Commits](https://github.com/PyMySQL/PyMySQL/compare/v1.1.1...v1.2.4)

---
updated-dependencies:
- dependency-name: pymysql
  dependency-version: 1.2.3
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com> 
- Bump paho-mqtt in /cybroscgiserver/rootfs/usr/local/bin/scgi_server

Bumps [paho-mqtt](https://github.com/eclipse-paho/paho.mqtt.python) from 2.0.0 to 2.2.0.
- [Release notes](https://github.com/eclipse-paho/paho.mqtt.python/releases)
- [Changelog](https://github.com/eclipse-paho/paho.mqtt.python/blob/master/ChangeLog.txt)
- [Commits](https://github.com/eclipse-paho/paho.mqtt.python/compare/v2.0.0...v2.2.0)

---
updated-dependencies:
- dependency-name: paho-mqtt
  dependency-version: 2.1.0
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com> 
- Bump hassio-addons/workflows/.github/workflows/labels.yaml

Bumps [hassio-addons/workflows/.github/workflows/labels.yaml](https://github.com/hassio-addons/workflows) from 4.0.0 to 5.0.0.
- [Release notes](https://github.com/hassio-addons/workflows/releases)
- [Commits](https://github.com/hassio-addons/workflows/compare/e0c532a7b0fb264b3ff0c718c2c0308a0c8c1390...adec4b96071354cc44924a6ef9975ff60cf9ddd9)

---
updated-dependencies:
- dependency-name: hassio-addons/workflows/.github/workflows/labels.yaml
  dependency-version: 5.0.0
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com> 
- Bump hassio-addons/workflows/.github/workflows/app-deploy.yaml

Bumps [hassio-addons/workflows/.github/workflows/app-deploy.yaml](https://github.com/hassio-addons/workflows) from 4.0.0 to 5.0.0.
- [Release notes](https://github.com/hassio-addons/workflows/releases)
- [Commits](https://github.com/hassio-addons/workflows/compare/e0c532a7b0fb264b3ff0c718c2c0308a0c8c1390...adec4b96071354cc44924a6ef9975ff60cf9ddd9)

---
updated-dependencies:
- dependency-name: hassio-addons/workflows/.github/workflows/app-deploy.yaml
  dependency-version: 5.0.0
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com> 
- Bump hassio-addons/workflows/.github/workflows/pr-labels.yaml

Bumps [hassio-addons/workflows/.github/workflows/pr-labels.yaml](https://github.com/hassio-addons/workflows) from 4.0.0 to 5.0.0.
- [Release notes](https://github.com/hassio-addons/workflows/releases)
- [Commits](https://github.com/hassio-addons/workflows/compare/e0c532a7b0fb264b3ff0c718c2c0308a0c8c1390...adec4b96071354cc44924a6ef9975ff60cf9ddd9)

---
updated-dependencies:
- dependency-name: hassio-addons/workflows/.github/workflows/pr-labels.yaml
  dependency-version: 5.0.0
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com> 
- Bump hassio-addons/workflows/.github/workflows/lock.yaml

Bumps [hassio-addons/workflows/.github/workflows/lock.yaml](https://github.com/hassio-addons/workflows) from 4.0.0 to 5.0.0.
- [Release notes](https://github.com/hassio-addons/workflows/releases)
- [Commits](https://github.com/hassio-addons/workflows/compare/e0c532a7b0fb264b3ff0c718c2c0308a0c8c1390...adec4b96071354cc44924a6ef9975ff60cf9ddd9)

---
updated-dependencies:
- dependency-name: hassio-addons/workflows/.github/workflows/lock.yaml
  dependency-version: 5.0.0
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com> 
- Merge pull request #40 from killer0071234/fix/base-image-21.1.0

Fix CI build: update base image to 21.1.0 
- Update base image to 21.1.0

The 21.0.7 base pins musl=1.2.6-r2 in /etc/apk/world, while the Alpine
repository now ships musl-dev 1.2.6-r3, so 'apk add build-base' fails
with 'unable to select packages'. 21.1.0 pins musl 1.2.6-r3.

Claude-Session: https://claude.ai/code/session_014aMqxthjudLEvneLvEuKx4 
- Bump hassio-addons/workflows/.github/workflows/app-ci.yaml

Bumps [hassio-addons/workflows/.github/workflows/app-ci.yaml](https://github.com/hassio-addons/workflows) from 4.0.0 to 5.0.0.
- [Release notes](https://github.com/hassio-addons/workflows/releases)
- [Commits](https://github.com/hassio-addons/workflows/compare/e0c532a7b0fb264b3ff0c718c2c0308a0c8c1390...adec4b96071354cc44924a6ef9975ff60cf9ddd9)

---
updated-dependencies:
- dependency-name: hassio-addons/workflows/.github/workflows/app-ci.yaml
  dependency-version: 5.0.0
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com> 
- Bump watchdog in /cybroscgiserver/rootfs/usr/local/bin/scgi_server

Bumps [watchdog](https://github.com/gorakhargosh/watchdog) from 4.0.0 to 6.0.0.
- [Release notes](https://github.com/gorakhargosh/watchdog/releases)
- [Changelog](https://github.com/gorakhargosh/watchdog/blob/master/changelog.rst)
- [Commits](https://github.com/gorakhargosh/watchdog/compare/v4.0.0...v6.0.0)

---
updated-dependencies:
- dependency-name: watchdog
  dependency-version: 6.0.0
  dependency-type: direct:production
  update-type: version-update:semver-major
...

Signed-off-by: dependabot[bot] <support@github.com> 
- Bump aiomysql in /cybroscgiserver/rootfs/usr/local/bin/scgi_server

Bumps [aiomysql](https://github.com/aio-libs/aiomysql) from 0.2.0 to 0.3.2.
- [Release notes](https://github.com/aio-libs/aiomysql/releases)
- [Changelog](https://github.com/aio-libs/aiomysql/blob/main/CHANGES.txt)
- [Commits](https://github.com/aio-libs/aiomysql/compare/v0.2.0...v0.3.2)

---
updated-dependencies:
- dependency-name: aiomysql
  dependency-version: 0.3.2
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <support@github.com> 
