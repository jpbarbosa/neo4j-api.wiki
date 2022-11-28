# Express Endpoints

### Add routes

```bash
code ./src/index.ts
```

```ts
import express from 'express';
import dotenv from 'dotenv';
import { moviesApi } from './graphApi/movies';
import { createSession } from './graphApi/utils/createNeo4jSession';
import { sampleMovies } from './sampleData/movies';

dotenv.config();

const main = async () => {
  const port = process.env.PORT || 8000;
  const app = express();

  const session = createSession();

  app.get('/', async (req, res) => {
    const qsTitles = req.query.titles as string;
    const titles = qsTitles
      ? qsTitles.split(',').map((title) => title.replaceAll('_', ' '))
      : [];
    const result = await moviesApi(session).getMovies({ titles });
    res.send(result);
  });

  app.post('/', async (req, res) => {
    const result = await moviesApi(session).upsertMovie({
      movies: sampleMovies,
    });
    res.send(result);
  });

  app.delete('/', async (req, res) => {
    const qsTitles = req.query.titles as string;
    const titles = qsTitles
      ? qsTitles.split(',').map((title) => title.replaceAll('_', ' '))
      : [];
    if (titles.length === 0) {
      res.status(400).send('Please provide at least one title');
      return;
    }
    const result = await moviesApi(session).deleteMovies({ titles });
    res.send(result);
  });

  app.listen(port, () => {
    console.log(`App listening on port ${port}.`);
  });
};

main();
```

### Neo4j Session

```bash
code ./src/graphApi/utils/createNeo4jSession.ts
```

```ts
import neo4j from 'neo4j-driver';
import dotenv from 'dotenv';

dotenv.config();

export const createSession = () => {
  const { NEO4J_HOST, NEO4J_USER, NEO4J_PASS } = process.env;

  const driver = neo4j.driver(
    `neo4j+s://${NEO4J_HOST}`,
    neo4j.auth.basic(NEO4J_USER, NEO4J_PASS),
    {
      disableLosslessIntegers: true,
    }
  );

  const session = driver.session({
    database: 'neo4j',
  });

  return session;
};
```

### Environment Variables

```bash
code ./src/global.d.ts
```

```ts
...

declare global {
  namespace NodeJS {
    interface ProcessEnv {
      NEO4J_HOST: string;
      NEO4J_USER: string;
      NEO4J_PASS: string;
    }
  }
}
```

```bash
code ./.env.example
```

```
PORT=8000
NEO4J_HOST=
NEO4J_USER=neo4j
NEO4J_PASS=
```

```bash
code ./.env
```

```
PORT=8000
NEO4J_HOST=<YOUR_HOST>
NEO4J_USER=<YOUR_USER>
NEO4J_PASS=<YOUR_PASS>
```

### Test Result

```bash
npm run dev
```

```
open http://localhost:8000
```

```
<Result>
```

### Commit

```bash
git add .
git commit -m "Express Endpoints"
```

### Next step

[Additional Type Checking](08-Additional-Type-Checking)