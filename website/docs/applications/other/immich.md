---
title: "Immich"
---

Homepage: [https://immich.app/](https://immich.app/)

Self-hosted photo and video backup solution directly from your mobile phone.

## Usage

Set `immich_enabled: true` in your `inventories/<your_inventory>/group_vars/nas.yml` file.

Set all `immich_*` variables in `inventories/<your_inventory>/group_vars/all.yml`.

The Immich web interface can be found at [http://ansible_nas_host_or_ip:2283](http://ansible_nas_host_or_ip:2283).

Refer to [https://immich.app/docs/install/post-install](https://immich.app/docs/install/post-install) for post-install steps (Registering Admin User, adding users, etc.).

Optionally, you can install[Immich Power Tools](https://github.com/varun-raj/immich-power-tools).

Set `immich_install_power_tools: true` and `immich_api_key` in your `inventories/<your_inventory>/group_vars/nas.yml` file and run the playbook again.

The Immich Power Tools web interface can then be found at [http://ansible_nas_host_or_ip:3035](http://ansible_nas_host_or_ip:3035).

## Upgrading to Immich v4

The role deploys Immich v4 with PostgreSQL 19. For a fresh installation no extra steps are needed.

If you are upgrading an existing Immich v3 installation whose database was created by an older PostgreSQL major version (such as PostgreSQL 14), back up the database first, then run the role once with `immich_postgres_upgrade: true`. This switches the database container to the `-upgrade` image, which upgrades the database in place and keeps the previous cluster in a `.bak` folder next to it. Once the upgrade has completed, set `immich_postgres_upgrade: false` and run the role again to switch back to the regular image, then remove the `.bak` folder once everything works. You can also set `immich_postgres_tag` directly, for example to `"19-vectorchord1.5.0-upgrade"`.

Immich v4 mounts `immich_cache_directory` at `/cache` in the server container. Keep it on fast local storage, ideally an SSD; it holds downloadable data such as reverse geocoding data.

The Machine Learning container defaults to model revision `v2` in Immich v4 and downloads the new models on first start. For air-gapped installs, preload the models or set `MACHINE_LEARNING_MODEL_REVISION: "main"` in `immich_optional_env`. Immich v4 also enables helmet security headers by default; set `IMMICH_HELMET_FILE: "false"` in `immich_optional_env` only if you rely on the headers being absent. Any admin setting can be overridden with an `IMMICH_CONFIG_*` variable in `immich_optional_env`, for example `IMMICH_CONFIG_LOGGING_LEVEL: "debug"`.

## Specific Configuration

Please note the need for a CPU with AVX and AVX2 instruction set to run the Machine Learning container. Check [the relevant comment here](https://github.com/immich-app/immich/tree/c436c57cc9a2a23ae1fbd3ea52eeb947f32261cd#tensorflow-build-issue) for details.
