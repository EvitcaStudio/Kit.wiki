# Importing JSON Resources

Depending on your development stack, importing JSON files may require specific configurations.

## TypeScript Users:
```typescript
import resourceJSON from './resource.json';
```
Ensure `resolveJsonModule` is enabled in your `tsconfig.json` and the `baseUrl` is configured:
```json
{
  "compilerOptions": {
    "baseUrl": "./",
    "resolveJsonModule": true
  }
}
```

## JavaScript Users:

If you're using a bundler (e.g., Bun, Webpack, or Rollup), JSON imports may be supported via the following syntax.

```javascript
import resourceJSON from './resource.json';
```

Otherwise use the experimental `assert { type: 'json' }` syntax:

```javascript
import resourceJSON from './resource.json' assert { type: 'json' };
```