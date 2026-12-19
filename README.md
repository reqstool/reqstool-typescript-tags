# reqstool-typescript-tags

[![Commit Activity](https://img.shields.io/github/commit-activity/m/reqstool/reqstool-typescript-tags?label=commits&style=for-the-badge)](https://github.com/reqstool/reqstool-typescript-tags/pulse)
[![GitHub Issues](https://img.shields.io/github/issues/reqstool/reqstool-typescript-tags?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-typescript-tags/issues)
[![License](https://img.shields.io/github/license/reqstool/reqstool-typescript-tags?style=for-the-badge&logo=opensourceinitiative)](LICENSE.md)
[![Build](https://img.shields.io/github/actions/workflow/status/reqstool/reqstool-typescript-tags/build.yml?style=for-the-badge&logo=github)](https://github.com/reqstool/reqstool-typescript-tags/actions/workflows/build.yml)
[![npm](https://img.shields.io/npm/v/@reqstool/reqstool-typescript-tags?style=for-the-badge&logo=npm)](https://www.npmjs.com/package/@reqstool/reqstool-typescript-tags)

Requirements traceability for developers and AI agents, from requirement to code to passing test.

reqstool-typescript-tags scans TypeScript code for `@Requirements` and `@SVCs` JSDoc tags and writes the `annotations.yml` that [reqstool](https://reqstool.github.io/reqstool-client/) reads. It can also assemble your dataset, annotations and test results into a publishable npm package.

## Install

Requires Node.js 22.12 or later.

```bash
npm install --save-dev @reqstool/reqstool-typescript-tags
```

## Example

Tag the code and the test with JSDoc:

```typescript
/**
 * @Requirements REQ_001
 */
export function greet(name: string): string {
    return `Hello, ${name}`
}

/**
 * @SVCs SVC_001
 */
test('greet_returns_greeting', () => {
    expect(greet('World')).toBe('Hello, World')
})
```

Generate `annotations.yml`:

```bash
npx reqstool-typescript-tags tags --inputs src,tests --output docs/reqstool/annotations.yml
```

## Documentation

The [reqstool-typescript-tags documentation](https://reqstool.github.io/reqstool-typescript-tags/) covers the tag syntax, matching JUnit results, the `package` subcommand and all options.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE.md](LICENSE.md).
