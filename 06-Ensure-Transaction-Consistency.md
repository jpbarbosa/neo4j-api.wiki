# Ensure Transaction Consistency

### Test Cypher queries

```bash
code ./src/graphApi/movies.test.ts
```

```ts
...
import { Movie } from '../types/movies';

...

describe('moviesApi', () => {
  ...

  it('should not create any data when an error occurs in the transaction', async () => {
    const movieWithInvalidActor: Movie = {
      title: 'Any title',
      tagline: 'Any tagline',
      released: 2000,
      actors: [
        {
          name: '', // Invalid actor name to force an error
          born: 2000,
          roles: ['Any role'],
        },
      ],
      reviewers: [],
    };

    try {
      await moviesApi(session).upsertMovie({
        movies: [movieWithInvalidActor],
      });
    } catch (error) {}

    const movies = await moviesApi(session).getMovies();

    expect(movies).toHaveLength(2);
  });
});
```

```bash
npm test -- --watch # Should fail
```

### Cyphers

```bash
code ./src/cyphers/movies/upsertMovies.cypher
```

```cypher
UNWIND $movies AS movieItem
CALL apoc.util.validate(movieItem.title = "", "movieItem.title cannot be a empty string", [movieItem.title])
...
```

```bash
code ./src/cyphers/movies/upsertMoviesActors.cypher
```

```cypher
WITH movieItem, movie
UNWIND movieItem.actors AS actorItem

CALL apoc.util.validate(actorItem.name = "", "actorItem.name cannot be a empty string", [actorItem.name])
...
```

```bash
code ./src/cyphers/movies/upsertMoviesReviewers.cypher
```

```cypher
WITH movieItem, movie
UNWIND movieItem.reviewers AS reviewerItem

CALL apoc.util.validate(reviewerItem.name = "", "reviewerItem.name cannot be a empty string", [reviewerItem.name])
...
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
    ✓ should create 2 movies (46 ms)
    ✓ should get the 2 movies previously created (9 ms)
    ✓ should get only The Godfather (6 ms)
    ✓ should add one actor and one reviewer to The Godfather (22 ms)
    ✓ should remove one actor and one reviewer from The Godfather (20 ms)
    ✓ should update The Godfather tagline (19 ms)
    ✓ should not create any data when an error occurs in the transaction (13 ms)
    ✓ should delete The Godfather (24 ms)

Test Suites: 1 passed, 1 total
Tests:       8 passed, 8 total
Snapshots:   0 total
Time:        0.404 s
Ran all test suites related to changed files.
```

### Commit

```bash
git add .
git commit -m "Ensure Transaction Consistency"
```

### Next step

[Express Endpoints](07-Express-Endpoints)
