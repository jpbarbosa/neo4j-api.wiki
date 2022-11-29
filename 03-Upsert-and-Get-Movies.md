# Upsert and Get Movies

### Test Cypher queries

```bash
code ./src/graphApi/movies.test.ts
```

```ts
...
import { sampleMovies } from '../sampleData/movies';

describe('moviesApi', () => {
  ...

  // Replace all previous tests with the following:

  it('should create 2 movies', async () => {
    const result = await moviesApi(session).upsertMovie({
      movies: sampleMovies,
    });

    const resultStats = result.summary.counters.updates();
    expect(resultStats.nodesCreated).toEqual(2);
  });

  it('should get the 2 movies previously created', async () => {
    const result = await moviesApi(session).getMovies();
    expect(result).toIncludeSameMembers(sampleMovies);
  });
});
```

```bash
npm test -- --watch # Should fail
```

### Sample Data

```bash
code ./src/types/movies.ts
```

```ts
export type Movie = {
  title: string;
  released: number;
  tagline: string;
};

export type UpsertMovieParams = {
  movies: Movie[];
};
```

```bash
code ./src/sampleData/movies.ts
```

```ts
import { Movie } from '../types/movies';

export const sampleMovies: Movie[] = [
  {
    title: 'The Godfather',
    released: 1972,
    tagline: "An offer you can't refuse.",
  },
  {
    title: "Ferris Bueller's Day Off",
    released: 1986,
    tagline: 'Because life is too beautiful a thing to waste.',
  },
];
```

### API Methods

```bash
code ./src/graphApi/movies.ts
```

```ts
import { Session } from 'neo4j-driver';
import { getMovies, upsertMovies } from '../cyphers/movies';
import { Movie, UpsertMovieParams } from '../types/movies';

export const moviesApi = (session: Session) => ({
  upsertMovie: async (params: UpsertMovieParams) => {
    return await session.run(upsertMovies, params);
  },
  getMovies: async (): Promise<Movie[]> => {
    const result = await session.run(getMovies);
    const movies = result.records.map((record) => record.get('movie'));
    return movies;
  },
});
```

### Cyphers

```bash
code ./src/cyphers/movies/index.ts
```

```ts
import { readFileSync } from 'fs';
import { join } from 'path';

const cypherFromFile = (name: string) =>
  readFileSync(join(__dirname, `./${name}.cypher`)).toString();

export const upsertMovies = cypherFromFile('upsertMovies');
export const getMovies = cypherFromFile('getMovies');
```

```bash
code ./src/cyphers/movies/upsertMovies.cypher
```

```cypher
UNWIND $movies AS movieItem
MERGE (movie:Movie {title: movieItem.title})
SET movie += {
  released: movieItem.released,
  tagline: movieItem.tagline
}
RETURN movie
```

```bash
code ./src/cyphers/movies/getMovies.cypher
```

```cypher
MATCH (movie:Movie)
RETURN movie {
  .*
}
```

### Test Result

```bash
npm test -- --watch # Should pass
```

```
Determining test suites to run...
Neo4j container found at localhost:55001
 PASS  src/graphApi/movies.test.ts
  moviesApi
    ✓ should create 2 movies (14 ms)
    ✓ should get the 2 movies previously created (6 ms)

Test Suites: 1 passed, 1 total
Tests:       2 passed, 2 total
Snapshots:   0 total
Time:        0.239 s, estimated 1 s
Ran all test suites.
```

### Commit

```bash
git add .
git commit -m "Upsert and Get Movies"
```

### Next step

[Filter Movies](04-Filter-Movies)