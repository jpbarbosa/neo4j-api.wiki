# Setup Testcontainers Neo4j

### Test Cypher queries

```bash
code ./src/graphApi/movies.test.ts
```

```ts
import { Driver, Session } from 'neo4j-driver';
import { moviesApi } from './movies';
import { neo4jConfigFile } from './utils/neo4jConfigFile';

describe('moviesApi', () => {
  jest.setTimeout(180_000);

  let driver: Driver;
  let session: Session;

  const clearDatabase = async () => {
    await session.run('MATCH (n) DETACH DELETE n');
  };

  beforeAll(async () => {
    driver = await neo4jConfigFile().driver();
    session = driver.session();
    await clearDatabase();
  });

  afterAll(async () => {
    await session.close();
    await driver.close();
    //await container.stop();
  });

  it('should create a movie', async () => {
    const result = await session.run(
      'CREATE (m:Movie {title: "The Godfather"}) RETURN m'
    );
    const resultStats = result.summary.counters.updates();
    expect(resultStats.nodesCreated).toEqual(1);
  });

  it('should return upcoming movies data', async () => {
    const result = await moviesApi().getMovies();
    expect(result).toEqual('Upcoming movies data');
  });
});
```

```bash
npm test # Should fail
```

### Read and Write Testcontainers Neo4j Config

```bash
code ./src/graphApi/utils/neo4jConfigFile.ts
```

```ts
import * as fs from 'fs';
import neo4j, { Driver } from 'neo4j-driver';

type Neo4jContainerConfig = {
  boltUri: string;
  username: string;
  password: string;
};

export const neo4jConfigFile = (filename = './.neo4jContainerConfig.json') => {
  const read = async (): Promise<Neo4jContainerConfig> => {
    const neo4jContainerConfigFile = fs.readFileSync(filename);
    return JSON.parse(neo4jContainerConfigFile.toString());
  };

  const write = async (neo4jContainerConfig: Neo4jContainerConfig) => {
    fs.writeFileSync(filename, JSON.stringify(neo4jContainerConfig, null, 2));
  };

  const driver = async (): Promise<Driver> => {
    const { boltUri, username, password } = await read();
    const driver = neo4j.driver(boltUri, neo4j.auth.basic(username, password));
    return driver;
  };

  return {
    read,
    write,
    driver,
  };
};
```

### Jest Global Setup

```bash
code ./src/jestGlobalSetup.ts
```

```ts
import { Neo4jContainer, StartedNeo4jContainer } from 'testcontainers';
import { neo4jConfigFile } from './graphApi/utils/neo4jConfigFile';

const setup = async (): Promise<void> => {
  let container: StartedNeo4jContainer | undefined = undefined;

  try {
    const driver = await neo4jConfigFile().driver();
    const serverInfo = await driver.getServerInfo();
    console.info(`\nNeo4j container found at ${serverInfo.address}`);
  } catch (e) {
    console.info(`\nNeo4j container is being created...`);

    container = await new Neo4jContainer().withReuse().start();

    await neo4jConfigFile().write({
      boltUri: container.getBoltUri(),
      username: container.getUsername(),
      password: container.getPassword(),
    });
  }
};

export default setup;
```

```bash
code ./jest.config.ts
```

```ts
...

const config: Config = {
  ...
  globalSetup: './src/jestGlobalSetup.ts',
};

export default config;
```

### Test Result

```bash
npm test # Should pass
```

```
Determining test suites to run...
Neo4j container is being created...
 PASS  src/graphApi/movies.test.ts
  moviesApi
    ✓ should create a movie (70 ms)
    ✓ should return upcoming movies data

Test Suites: 1 passed, 1 total
Tests:       2 passed, 2 total
Snapshots:   0 total
Time:        1.334 s
Ran all test suites.
```

PS.: Ensure Docker Desktop is running to avoid "No Docker client strategy found" error.

### Commit

```bash
git add .
git commit -m "Setup Testcontainers Neo4j"
```

### Next step

[Upsert and Get Movies](03-Upsert-and-Get-Movies)