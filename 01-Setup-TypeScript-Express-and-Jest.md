# Setup TypeScript, Express, and Jest

### Create a new Node project

```bash
mkdir neo4j-api
cd neo4j-api
npm init -y
```

### Install required packages

```bash
npm install dotenv express neo4j-driver ts-node-dev
```

```bash
npm install --save-dev @types/express @types/jest jest jest-extended testcontainers ts-jest typescript
```

### Open Visual Studio Code

```bash
code .
```

### Git Ignore and Init

```bash
code ./.gitignore
```

```
node_modules/
.env
.neo4jContainerConfig.json
```

```bash
git init
```

### TypeScript Config

```bash
code ./tsconfig.json
```

```json
{
  "compilerOptions": {
    "target": "es2021",                                  /* Set the JavaScript language version for emitted JavaScript and include compatible library declarations. */
    "module": "commonjs",                                /* Specify what module code is generated. */
    "rootDir": "./src",                                  /* Specify the root folder within your source files. */
    "outDir": "./build",                                 /* Specify an output folder for all emitted files. */
    "esModuleInterop": true,                             /* Emit additional JavaScript to ease support for importing CommonJS modules. This enables 'allowSyntheticDefaultImports' for type compatibility. */
    "forceConsistentCasingInFileNames": true,            /* Ensure that casing is correct in imports. */
    "strict": true,                                      /* Enable all strict type-checking options. */
    "skipLibCheck": true                                 /* Skip type checking all .d.ts files. */
  }
}
```

### Jest Config

```bash
code ./jest.config.ts
```

```ts
import type { Config } from 'jest';
import { defaults } from 'jest-config';

const config: Config = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  setupFilesAfterEnv: ['jest-extended/all'],
  moduleFileExtensions: [...defaults.moduleFileExtensions, 'cypher'],
};

export default config;
```

```bash
code ./src/global.d.ts
```

```ts
import 'jest-extended';
```

### Node Config

```bash
code ./package.json
```

```json
{
  ...
  "scripts": {
    "dev": "ts-node-dev --respawn --transpile-only ./src/index.ts",
    "test": "jest"
  },
  ...
}
```

### Basic Test

```bash
code ./src/graphApi/movies.test.ts
```

```ts
import { moviesApi } from './movies';

describe('moviesApi', () => {
  it('should return upcoming movies data', async () => {
    const result = await moviesApi().getMovies();
    expect(result).toEqual('Upcoming movies data');
  });
});
```

```bash
npm test # Should fail
```

### Basic API

```bash
code ./src/graphApi/movies.ts
```

```ts
export const moviesApi = () => ({
  getMovies: async () => {
    return 'Upcoming movies data';
  },
});
```

### Express App

```bash
code ./src/index.ts
```

```ts
import express from 'express';
import dotenv from 'dotenv';
import { moviesApi } from './graphApi/movies';

dotenv.config();

const main = async () => {
  const port = process.env.PORT || 8000;
  const app = express();

  app.get('/', async (req, res) => {
    const result = await moviesApi().getMovies();
    res.send(result);
  });

  app.listen(port, () => {
    console.log(`App listening on port ${port}.`);
  });
};

main();
```

```bash
npm run dev
```

### Test Result

```bash
npm test # Should pass
```

```
> neo4j-api-tutorial@1.0.0 test
> jest

 PASS  src/graphApi/movies.test.ts
  moviesApi
    ✓ should return upcoming movies data (1 ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        0.568 s, estimated 1 s
Ran all test suites.
```

### Commit

```bash
git add .
git commit -m "Setup TypeScript, Express, and Jest"
```

### Next step

[Setup Testcontainers Neo4j](02-Setup-Testcontainers-Neo4j)