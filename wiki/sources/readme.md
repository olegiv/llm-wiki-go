# README (oCMS)

## Summary

Top-level project README for oCMS. Describes features across content management, taxonomy, forms, themes, modules, REST API, SEO, administration, multi-language, webhooks, import/export, and performance. Documents prerequisites (Go 1.27.5+, Node.js, sqlc, templ, goose, Dart Sass, libvips), installation, Docker setup, the full `OCMS_*` environment variable reference (55+ variables, including production-gate `OCMS_REQUIRE_*` flags), the `make` command surface, REST API endpoints, theme and module developer guides, repository layout, and the technology stack. Licensed under GPL-3.0-or-later.

The [Rattle section](../topics/formal-verification-with-rattle.md) explains how stable ID ordering handles a tie at the page boundary and links to the reference and its Go test. The 302 saved results allow ordinary tests to run without Rattle.

The v0.38.0 stack includes Go 1.27.5+, SQLite + goose, sqlc-generated queries, templ templates, HTMX + Alpine.js, TinyMCE 8 editor, Argon2id password hashing, SCS sessions, optional Redis caching, libvips for image processing.

## Sources

- Origin: `raw/ocms-go.core/top-level/README.md`
