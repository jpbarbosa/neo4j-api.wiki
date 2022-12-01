# Actors and Reviewers

### Test Cypher queries

```bash
code ./src/graphApi/movies.test.ts
```

```ts
...

describe('moviesApi', () => {
  ...

  // Replace existing code
  it('should create 2 movies', async () => {
    const { moviesResult, actorsResult, reviewersResult } = await moviesApi(
      session
    ).upsertMovie({
      movies: sampleMovies,
    });

    const resultStats = moviesResult.summary.counters.updates();
    expect(resultStats.nodesCreated).toEqual(2);

    const actorsResultStats = actorsResult.summary.counters.updates();
    expect(actorsResultStats.nodesCreated).toBe(2 + 3);

    const reviewersResultStats = reviewersResult.summary.counters.updates();
    expect(reviewersResultStats.nodesCreated).toBe(2);
  });

  // Replace existing code
  it('should get the 2 movies previously created', async () => {
    const movies = await moviesApi(session).getMovies();

    movies.forEach((movie) => {
      const sampleMovie = sampleMovies.find(
        (item) => item.title === movie.title
      )!;
      const { actors, reviewers, ...rootProps } = sampleMovie;
      const {
        actors: resultActors,
        reviewers: resultReviewers,
        ...resultRootProps
      } = movie;
      expect(resultRootProps).toEqual(rootProps);
      expect(resultActors).toIncludeSameMembers(actors);
      expect(resultReviewers).toIncludeSameMembers(reviewers);
    });
  });

  // Replace existing code
  it('should get only The Godfather', async () => {
    const theGodfatherSample = sampleMovies.find(
      (movie) => movie.title === 'The Godfather'
    )!;

    const results = await moviesApi(session).getMovies({
      titles: ['The Godfather'],
    });

    const theGodfatherResult = results[0];

    const { actors, reviewers, ...rootProps } = theGodfatherSample;
    const {
      actors: resultActors,
      reviewers: resultReviewers,
      ...resultRootProps
    } = theGodfatherResult;
    expect(results).toHaveLength(1);
    expect(resultRootProps).toEqual(rootProps);
    expect(resultActors).toIncludeSameMembers(actors);
    expect(resultReviewers).toIncludeSameMembers(reviewers);
  });

  // Add new code
  it('should add one actor and one reviewer to The Godfather', async () => {
    const theGodfatherSample = sampleMovies.find(
      (movie) => movie.title === 'The Godfather'
    )!;
    theGodfatherSample.actors.push({
      name: 'James Caan',
      born: 1940,
      roles: ['Sonny Corleone'],
    });
    theGodfatherSample.reviewers.push({
      name: 'Vincent Canby',
      rating: 100,
    });

    await moviesApi(session).upsertMovie({
      movies: [theGodfatherSample],
    });

    const movies = await moviesApi(session).getMovies({
      titles: ['The Godfather'],
    });
    const theGodfatherUpdated = movies.find(
      (movie) => movie.title === 'The Godfather'
    )!;

    expect(theGodfatherUpdated.actors).toIncludeSameMembers(
      theGodfatherSample.actors
    );
    expect(theGodfatherUpdated.reviewers).toIncludeSameMembers(
      theGodfatherSample.reviewers
    );
  });

  // Add new code
  it('should remove one actor and one reviewer from The Godfather', async () => {
    const theGodfatherSample = sampleMovies.find(
      (movie) => movie.title === 'The Godfather'
    )!;
    theGodfatherSample.actors.pop();
    theGodfatherSample.reviewers.pop();

    await moviesApi(session).upsertMovie({
      movies: [theGodfatherSample],
    });

    const movies = await moviesApi(session).getMovies({
      titles: ['The Godfather'],
    });
    const theGodfatherUpdated = movies.find(
      (movie) => movie.title === 'The Godfather'
    )!;

    expect(theGodfatherUpdated.actors).toIncludeSameMembers(
      theGodfatherSample.actors
    );
    expect(theGodfatherUpdated.reviewers).toIncludeSameMembers(
      theGodfatherSample.reviewers
    );
  });

  ...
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
import { Actor, Reviewer } from './people';

export type Movie = {
  ...
  actors: Actor[];
  reviewers: Reviewer[];
};
```

```bash
code ./src/types/people.ts
```

```ts
export type Person = {
  name: string;
  born?: number;
};

export type ActedIn = {
  roles: string[];
};

export type Actor = Person & ActedIn;

export type Reviewed = {
  rating: number;
};

export type Reviewer = Person & Reviewed;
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
    actors: [
      { name: 'Marlon Brando', born: 1924, roles: ['Godfather'] },
      { name: 'Al Pacino', born: 1940, roles: ['Michel'] },
    ],
    reviewers: [
      { name: 'Marjorie Baumgarten', rating: 100 },
      { name: 'Roger Ebert', rating: 100 },
    ],
  },
  {
    title: "Ferris Bueller's Day Off",
    released: 1986,
    tagline: 'Because life is too beautiful a thing to waste.',
    actors: [
      { name: 'Matthew Broderick', born: 1962, roles: ['Ferris Bueller'] },
      { name: 'Alan Ruck', born: 1956, roles: ['Cameron Frye'] },
      { name: 'Mia Sara', born: 1967, roles: ['Sloane Peterson'] },
    ],
    reviewers: [
      { name: 'Marjorie Baumgarten', rating: 89 },
      { name: 'Roger Ebert', rating: 75 },
    ],
  },
];
```

### API Methods

```bash
code ./src/graphApi/movies.ts
```

```ts
import { Session } from 'neo4j-driver';
import {
  getMovies,
  upsertMovies,
  upsertMoviesActors,
  upsertMoviesReviewers,
} from '../cyphers/movies';
import { GetMoviesParams, Movie, UpsertMovieParams } from '../types/movies';

export const moviesApi = (session: Session) => ({
  upsertMovie: async (params: UpsertMovieParams) => {
    const tx = await session.beginTransaction();
    const moviesResult = await tx.run(upsertMovies, params);
    const [actorsResult, reviewersResult] = await Promise.all([
      tx.run<UpsertMoviesActorsResult>(upsertMoviesActors, params),
      tx.run<UpsertMoviesReviewersResult>(upsertMoviesReviewers, params),
    ]);
    await tx.commit();

    return {
      moviesResult,
      actorsResult,
      reviewersResult,
    };
  },
  ...
});
```

### Cyphers

```bash
code ./src/cyphers/movies/index.ts
```

```ts
...
export const upsertMoviesActors = cypherFromFile('upsertMoviesActors');
export const upsertMoviesReviewers = cypherFromFile('upsertMoviesReviewers');
```

```bash
code ./src/cyphers/movies/upsertMoviesActors.cypher
```

```cypher
UNWIND $movies AS movieItem
MATCH (movie:Movie {title: movieItem.title})

WITH movieItem, movie
UNWIND movieItem.actors AS actorItem

MERGE (actor:Person {name: actorItem.name})
ON CREATE SET actor += {
  born: actorItem.born
}

WITH movieItem, movie, actor, actorItem

MERGE (actor)-[actedIn:ACTED_IN {
  roles: actorItem.roles
}]->(movie)

// Remove old actors that are not present in the new payload
WITH movieItem, movie, actor, actedIn
CALL {
  WITH movieItem, movie
  UNWIND movieItem.actors AS actorItem
  WITH movie, collect(actorItem.name) AS actorName
  MATCH (p:Person)-[r:ACTED_IN]->(movie)
  WHERE NOT p.name IN actorName
  DELETE r
  RETURN count(*) AS deleteCount
}

RETURN actor, actedIn, movie
```

```bash
code ./src/cyphers/movies/upsertMoviesReviewers.cypher
```

```cypher
UNWIND $movies AS movieItem
MATCH (movie:Movie {title: movieItem.title})

WITH movieItem, movie
UNWIND movieItem.reviewers AS reviewerItem

MERGE (reviewer:Person {name: reviewerItem.name})
ON CREATE SET reviewer += {
  born: reviewerItem.born
}

WITH movieItem, movie, reviewer, reviewerItem

MERGE (reviewer)-[reviewed:REVIEWED {
  rating: reviewerItem.rating
}]->(movie)

// Remove old reviewers that are not present in the new payload
WITH movieItem, movie, reviewer, reviewed
CALL {
  WITH movieItem, movie
  UNWIND movieItem.reviewers AS reviewerItem
  WITH movie, collect(reviewerItem.name) AS reviewerName
  MATCH (p:Person)-[r:REVIEWED]->(movie)
  WHERE NOT p.name IN reviewerName
  DELETE r
  RETURN count(*) AS deleteCount
}

RETURN reviewer, reviewed, movie
```

```bash
code ./src/cyphers/movies/getMovies.cypher
```

```cypher
...
RETURN movie {
  .*,
  actors: [ (actor:Person)-[r:ACTED_IN]->(movie) | actor { .*, roles: r.roles } ],
  reviewers: [ (reviewer:Person)-[r:REVIEWED]->(movie) | reviewer { .*, rating: r.rating } ]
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
    ✓ should create 2 movies (28 ms)
    ✓ should get the 2 movies previously created (9 ms)
    ✓ should get only The Godfather (5 ms)
    ✓ should add one actor and one reviewer to The Godfather (25 ms)
    ✓ should remove one actor and one reviewer from The Godfather (26 ms)
    ✓ should update The Godfather tagline (19 ms)

Test Suites: 1 passed, 1 total
Tests:       6 passed, 6 total
Snapshots:   0 total
Time:        1.707 s, estimated 2 s
Ran all test suites related to changed files.
```

### Commit

```bash
git add .
git commit -m "Actors and Reviewers"
```

### Next step

[Ensure Transaction Consistency](06-Ensure-Transaction-Consistency)
