## What and why

<!-- What changes, and the reason. Link the issue or ADR if there is one. -->

## Checklist

- [ ] The title is a conventional commit (`feat(scope): …`, `fix(scope): …`)
- [ ] The repository's checks pass locally (`make check`, and `pnpm check` for `web/`; Pint, Larastan and PHPUnit for dier-site)
- [ ] Docs, ADRs, the OpenAPI spec or migrations are updated with the change, if it touches them
- [ ] No secrets, `.env` files, dumps or personal data are committed
