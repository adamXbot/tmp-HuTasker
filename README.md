<p align="center">
  <img width="120" src="static/logo-hutasker.png" alt="HuTasker logo">
</p>

<h1 align="center">HuTasker</h1>

<p align="center">A Hugo site that builds its pages from an Airtable base at build time, shown as a task board.</p>

[![Project status](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FAdamXweb%2F.github%2Fmain%2Fbadges%2FHuTasker.json)](https://github.com/AdamXweb/.github/blob/main/STATUS.md#hutasker)
[![Licence: MIT](https://img.shields.io/github/license/AdamXweb/HuTasker)](LICENSE)

<!-- disclosure:start -->
> [!WARNING]
> **Pre-1.0 — no stable release yet.** Anything can change in any release, including a patch: APIs, CLI flags, config keys, file formats, and data already on disk. Keep your own backups.
> **Project status.** The badge above is generated from [my status list](https://github.com/AdamXweb/.github/blob/main/STATUS.md), which says what I promise for this project and every other one.
<!-- disclosure:end -->

---

HuTasker was an experiment in treating an Airtable base as the data source for a static site. Hugo
calls the Airtable REST API while it builds, and the records come out as pages: tasks, categories
and acknowledgements. Rebuild on a schedule and a static site tracks a spreadsheet that
non-technical people can edit.

Live demo: <https://hutasker.netlify.app>

I am not developing this any further. The last hand-written commit was in August 2022 — everything
since is an automated PageSpeed metrics update — and the only tagged release, `v0.1.5`, is a
pre-release. It is still here because the pattern is worth reading, and because forking it is a
reasonable way to start your own version.

![Demo of the HuTasker site](https://user-images.githubusercontent.com/6800453/184602822-d7ec9503-b002-41a1-9822-627271399372.gif)

Longer write-up of why it exists, what the approach suits, and where it breaks down:
[docs/background.md](docs/background.md).

## What it does

- Fetches Airtable records during the Hugo build with `getJSON`, sending `params.api.key` as the
  `Authorization` header. See `layouts/index.html`, `layouts/categories/`,
  `layouts/acknowledgements/list.html` and `layouts/partials/task/`.
- Selects rows per page through Airtable views: each content file sets `table` and `view` in its
  front matter (for example `content/tasks/_index.md`), so filtering happens server-side.
- Offers a second, offline route: `csv-json.py` downloads each table listed in `env.py` through the
  Airtable API, writes `data/<table>.csv` and `data/<table>.json`, and Hugo reads the JSON from
  `data/`. Run with `npm run csv`; needs the packages in `requirements.txt`. `env.py` is git-ignored
  and so is not in a fresh clone — copy `env-sample.py` to `env.py` and fill it in first.
- Ships the site chrome as Hugo layouts plus Bootstrap 5 SCSS in `assets/scss/`, with a dark mode
  toggle, lazysizes and instant.page in `assets/js/`.
- Deploys on Netlify (`netlify.toml`), with `.github/workflows/schedule-netlify-build.yml` hitting a
  Netlify build hook daily so the published site picks up Airtable edits.

## Get it

You need an Airtable base and a token before anything will build. Without them every templated page
fails its `getJSON` call and the build stops — that is still true today.

```sh
git clone https://github.com/AdamXweb/HuTasker.git
cd HuTasker
npm install   # postinstall downloads the pinned Hugo 0.101.0 extended binary into bin/
npm start     # hugo server on http://localhost:1313
```

Credentials go in `config/_default/params.toml` under `[api]` as `baseid` and `key`, or as the
environment variables `HUGOxPARAMSxAPIxBASEID` and `HUGOxPARAMSxAPIxKEY`, which is how `netlify.toml`
supplies them. `key` is passed through verbatim, so it has to include the `Bearer ` prefix.

Two things have moved on since this was written, and I have not reworked the code for either:

- The [wiki](https://github.com/AdamXweb/HuTasker/wiki) setup guide describes Airtable's original
  API-key flow, which Airtable has since
  [deprecated](https://support.airtable.com/docs/airtable-api-key-deprecation-notice) in favour of
  [personal access tokens](https://airtable.com/developers/web/api/authentication).
- Hugo's current documentation no longer lists `getJSON`. The version this repo pins, 0.101.0, still
  provides it, which is why the pin matters.

## Contributing

Conventions, commit format and local development notes are in
[CONTRIBUTING.md](CONTRIBUTING.md). Since I am not working on this, issues and pull requests may sit
without a reply — if you need changes, a fork is the faster path.

## Licence

MIT. See [LICENSE](LICENSE).
