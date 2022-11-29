# Filter Movies

### Test Cypher queries

```bash
code ./src/graphApi/movies.test.ts
```

```ts
...

describe('moviesApi', () => {
  ...

  it('should get only The Godfather', async () => {
    const theGodfatherSample = sampleMovies.find(
      (movie) => movie.title === 'The Godfather'
    )!;

    const results = await moviesApi(session).getMovies({
      titles: ['The Godfather'],
    });

    const theGodfatherResult = results[0];

    expect(results).toHaveLength(1);
    expect(theGodfatherResult).toEqual(theGodfatherSample);
  });

  it('should update The Godfather tagline', async () => {
    const theGodfatherSample = sampleMovies.find(
      (movie) => movie.title === 'The Godfather'
    )!;
    theGodfatherSample.tagline = "An offer you can't refuse. Updated.";

    await moviesApi(session).upsertMovie({
      movies: [theGodfatherSample],
    });

    const movies = await moviesApi(session).getMovies({
      titles: ['The Godfather'],
    });
    const theGodfatherUpdated = movies.find(
      (movie) => movie.title === 'The Godfather'
    )!;

    expect(theGodfatherUpdated.tagline).toEqual(theGodfatherSample.tagline);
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
...

export type GetMoviesParams = {
  titles: string[];
};
```

### API Methods

```bash
code ./src/graphApi/movies.ts
```

```ts
...
import { GetMoviesParams, Movie, UpsertMovieParams } from '../types/movies';

export const moviesApi = (session: Session) => ({
  ...
  getMovies: async (
    params: GetMoviesParams = { titles: [] }
  ): Promise<Movie[]> => {
    const result = await session.run(getMovies, params);
    ...
  },
});
```

### Cyphers

```bash
code ./src/cyphers/movies/getMovies.cypher
```

```cypher
WITH
    CASE
        WHEN $titles = [] THEN null
        ELSE $titles
    END AS titlesParam

MATCH (movie:Movie)
WHERE titlesParam IS NULL OR movie.title IN titlesParam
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
    ✓ should create 2 movies (19 ms)
    ✓ should get the 2 movies previously created (9 ms)
    ✓ should get only The Godfather (5 ms)
    ✓ should update The Godfather tagline (14 ms)

Test Suites: 1 passed, 1 total
Tests:       4 passed, 4 total
Snapshots:   0 total
Time:        0.199 s, estimated 1 s
Ran all test suites related to changed files.
```

### Commit

```bash
git add .
git commit -m "Filter Movies"
```

### Next step

[Actors and Reviewers](05-Actors-and-Reviewers)
