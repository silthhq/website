# Roadmap

The site follows the framework: a public API change there comes with a page here. The order of the whole project is in the [framework's roadmap](https://github.com/silthhq/framework/blob/main/ROADMAP.md).

## Done ✅

- [x] Landing page in English and French, documentation with search, `llms.txt` and a sitemap
- [x] Documentation of `main` in `docs/`, releases frozen in `versions/X.Y/` (`bin/cli docs:release`): `0.1` is served at `/docs`, `main` at `/docs/edge`
- [x] `/install.sh`, read from the framework
- [x] Static export, built by the CI
- [x] Pages for the 0.2 work already on the framework's `main`: decimals and dates, Argon2id, worker processes, `silth check`, read-only SQL, upgrading

## 1. Release 0.2.0

- [ ] `server.threads` and `silth check --watch` (written, in [#2](https://github.com/silthhq/website/pull/2); merge after [framework#2](https://github.com/silthhq/framework/pull/2))
- [ ] `bin/cli docs:release 0.2`, at the same time as the framework's tag

## 2. Publishing

- [ ] Describe in the README how the export reaches silth.dev: the CI only keeps it as an artifact, and no workflow here publishes it
- [ ] Rebuild when the framework changes: `ci.yml` listens for `framework-updated`, the framework has to send it

## 3. The other projects

- [ ] `admin`: installation, resources, filters and actions, once its API has settled
- [ ] `metrics`: what the framework exports and how to connect an application, next to the OpenTelemetry page
- [ ] `deploy`: from the deployment page, when to stay on the open `silth deploy` and when to use the product
- [ ] A page on the site for each paid product, when it opens to customers
