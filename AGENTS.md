# AGENTS.md

## Cursor Cloud specific instructions

This is a NestJS (TypeScript) blockchain indexes API server. It queries an Ethereum smart contract via Web3 and exposes REST endpoints (blocks, groups, indexes) with Swagger documentation.

### Running the application

The app requires the `WEB3_HTTP_ENDPOINT` environment variable (a valid Ethereum JSON-RPC HTTP URL). Without it, Joi config validation will reject startup.

```bash
WEB3_HTTP_ENDPOINT=https://eth.llamarpc.com npm run start:dev
```

Standard scripts are in `package.json`: `start:dev` (watch mode), `test`, `test:e2e`, `lint`, `lint:ci`, `build`.

### Key caveats

- **Unit tests** (`npm test`) do not need a real RPC endpoint; CI uses `WEB3_HTTP_ENDPOINT=https://foo.bar.` as a dummy value.
- **E2E tests** (`npm run test:e2e`) require a valid `WEB3_HTTP_ENDPOINT` with access to the smart contract. The contract at `0x4f7f1380239450AAD5af611DB3c3c1bb51049c29` no longer has code on Ethereum mainnet, so e2e tests against mainnet will fail on contract-specific endpoints.
- The root path (`/`) redirects (302) to the Swagger UI at `/docs`.
- In-memory caching (5 sec TTL) is enabled; no external cache service is needed.
- No database or Docker dependencies exist.
