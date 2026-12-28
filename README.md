# tree-sitter-prisma

[![CI](https://github.com/grammar-grove/tree-sitter-prisma/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-prisma/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Prisma schema files, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [LumaKernel/tree-sitter-prisma](https://github.com/LumaKernel/tree-sitter-prisma) and detached from its fork
network. Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the
last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- Only `datasource`, `generator`, `model` and `enum` blocks are parsed; `type`, `view` and any later block kinds are
  errors.
- A `datasource` or `generator` block requires at least one assignment, and a `model` or `enum` requires at least one
  member.
- Attributes parse as generic `attribute_specifier` names; known Prisma attributes (`@id`, `@relation`, ...) are not
  validated or given specialized nodes.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream author's copyright retained.
