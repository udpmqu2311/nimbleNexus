# nimbleNexus

![CI](https://img.shields.io/github/actions/workflow/status/udpmqu2311/nimbleNexus/ci.yml?branch=main&label=CI) ![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6) ![License](https://img.shields.io/github/license/udpmqu2311/nimbleNexus?color=blue) ![Version](https://img.shields.io/badge/version-3.5.2-green)

nimbleNexus is a fully typed TypeScript SDK with automatic retry, exponential backoff, and zero runtime dependencies. It provides a Client class with get/post/put/delete methods, configurable base URL, max retries, and typed request/response interfaces. Uses native fetch, works in Node.js and browsers, and ships with a Vitest test suite.

## Features

- Works in both Node.js and browser environments
- Client class with get/post/put/delete method wrappers
- Tree-shakeable and side-effect free for bundlers
- Zero runtime dependencies -- uses native fetch
- Vitest test suite with mocked responses
- Built with tsup for CJS + ESM dual output with .d.ts files

## Prerequisites

- Node.js 16 or higher
- TypeScript 5.0 or higher
- npm, yarn, or pnpm

## Installation

```bash
npm install nimbleNexus
# or
yarn add nimbleNexus
# or
pnpm add nimbleNexus
```

## Usage

```typescript
import { Client } from 'nimbleNexus';
import type { ApiResponse } from 'nimbleNexus';

const client = new Client({
  apiKey: process.env.API_KEY!,
  baseUrl: 'https://api.example.com',
  maxRetries: 3,
});

// GET request with typed response
const data = await client.get<ApiResponse<{ id: string; name: string }>>('/items/1');
console.log(data.data.name);

// POST request
const created = await client.post('/items', { name: 'New Item', value: 42 });

// Automatic retry with exponential backoff on failure
// The client retries up to maxRetries times with 2^attempt * 1000ms delay
```

## Project Structure

```
nimbleNexus/
├── src/
│   ├── client.ts
│   └── index.ts
├── tests/client.test.ts
├── package.json  tsconfig.json  tsup.config.ts
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
npm test
# watch mode
npm test -- --watch
```

## FAQ

**Is this production-ready?**
Yes, nimbleNexus includes tests, CI/CD, and documentation. However, you should review the code and adapt it to your specific needs before deploying.

**Can I use this in my project?**
Yes, nimbleNexus is licensed under the MIT. See the [LICENSE](LICENSE) file for details.

**How do I report a bug?**
Please [open an issue](https://github.com/udpmqu2311/nimbleNexus/issues/new?template=bug_report.md) using the bug report template.

**How do I request a feature?**
Please [open an issue](https://github.com/udpmqu2311/nimbleNexus/issues/new?template=feature_request.md) using the feature request template.

**How can I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the MIT -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 dmitri ali.
