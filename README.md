Miniflux 2
==========

Miniflux is a minimalist and [opinionated](https://miniflux.app/opinionated.html) feed reader.
It's simple, fast, lightweight, and easy to install.

Website: <https://miniflux.app>

<a href="https://miniflux.app/screenshots.html">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://miniflux.app/images/overview-dark.png">
    <img src="https://miniflux.app/images/overview.png" alt="Miniflux">
  </picture>
</a>

Fork Additions
--------------

This is a personal fork of [miniflux/v2](https://github.com/miniflux/v2) (branch `homelab`, based on upstream release 2.3.7, tagged `2.3.7-homelab1`).
It keeps upstream behavior and adds the podcast/video playback features below.

The additions are meant for personal use and are **not** intended to be submitted upstream: they are largely AI-generated, opinionated about playback, and would be a maintenance burden for upstream maintainers. Upstream releases are merged into this fork regularly, so the code stays close to the latest release.

### What changed from upstream

- Playback is coordinated by an in-memory registry keyed by user and episode enclosure. It stores the active device, a short-lived lock, and a per-user pause sequence; state is intentionally not persisted across restarts.
- Playback sessions report and renew their lock with progress saves. Progress updates from devices that do not hold the lock are rejected, and a session can explicitly take over playback.
- A "Pause playback on all devices" action uses the pause sequence so the current lock holder pauses the episode remotely.
- The player is moved into a mini player that survives internal GET navigation via a soft page swap. State-changing requests, external links, downloads, and full page loads still perform normal navigation.
- New routes and UI wiring connect the registry, player, entry page, and sessions page. Static scripts and styles were extended, and the new UI strings were added to all shipped locales.
- The soft navigation satisfies the existing CSP/Trusted Types policy rather than relaxing it.

### Per-Episode Playback Lock

- An episode can be played on only one device at a time: the first player to start claims it, and the claim is renewed every 10 seconds with the progress save (30-second TTL).
- Starting the same episode elsewhere does not steal the session: the new device gets a banner and must take over explicitly, and progress writes from a device without the lock are refused.
- The player polls the session state, so pausing on the device that holds the lock pauses the same episode everywhere.
- The sessions page has a "Pause playback on all devices" button as a last resort.

### Playback Across Page Navigation

- Playing audio moves into a mini player pinned to the bottom of the page with the episode title and a close button, so it survives page changes.
- Internal GET links (menus, entry list, next/previous, keyboard shortcuts, browser back and forward) are handled with a soft navigation that swaps only the page content instead of reloading the whole document.
- The entry page keeps a placeholder where the player was; closing the mini player puts the player back in that spot and pauses it.
- Form submissions, external links, downloads and full page loads still reload the page and stop playback.

Features
--------

- Supports RSS, Atom, and JSON Feed. Imports and exports OPML.
- Removes pixel trackers and tracking parameters. Blocks external JavaScript.
- Fetches the full content of articles, with custom scraper and rewrite rules.
- Filters articles with regex rules.
- Keyboard shortcuts, touch gestures, and a responsive interface. No mobile app needed.
- 25+ integrations with third-party services, webhooks, and a REST API.
- Works with mobile apps that support the Fever or Google Reader API.
- Authentication with passwords, passkeys, OAuth2, OpenID Connect, or a reverse proxy.
- Single Go binary. Only PostgreSQL is required.
- Available in 24 languages.

See the [full list of features](https://miniflux.app/features.html).

Try It
------

```bash
curl -O https://raw.githubusercontent.com/miniflux/v2/main/contrib/docker-compose/basic.yml
docker compose -f basic.yml up -d
```

Open <http://localhost> and log in with `admin` / `test123`.

For a real installation, read the [installation instructions](https://miniflux.app/docs/installation.html). Miniflux is available as a Docker image, Debian and RPM packages, and precompiled binaries.

Documentation
-------------

- [Installation](https://miniflux.app/docs/installation.html)
- [Configuration](docs/configuration.md)
- [Command line usage](docs/cli.md)
- [Filter, rewrite, and scraper rules](docs/rules.md)
- [Webhooks](docs/webhooks.md)
- [Upgrade](https://miniflux.app/docs/upgrade.html)
- [API](https://miniflux.app/docs/api.html)
- [All documentation](https://miniflux.app/docs/)

Contributing
------------

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
Translations are documented in [internal/locale/README.md](internal/locale/README.md).
To report a security vulnerability, see [SECURITY.md](SECURITY.md).

License
-------

- Authors: Frédéric Guillot and [contributors](https://github.com/miniflux/v2/graphs/contributors)
- Distributed under the Apache 2.0 License
