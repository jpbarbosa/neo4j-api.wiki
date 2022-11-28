# Filter Movies

### Test Cypher queries

```bash
code ./src/graphApi/movies.test.ts
```

```ts
...
import { sampleMovies } from '../sampleData/movies';

describe('moviesApi', () => {
  ...

  it('should get only The Godfather', async () => {
    const results = await moviesApi(session).getMovies({
      titles: ['The Godfather'],
    });

    results.forEach((result) => {
      const sampleMovie = sampleMovies.find(
        (item) => item.title === result.title
      )!;
      const { actors, reviewers, ...rootProps } = sampleMovie;
      const {
        actors: resultActors,
        reviewers: resultReviewers,
        ...resultRootProps
      } = result;
      expect(resultRootProps).toEqual(rootProps);
      expect(resultActors).toIncludeSameMembers(actors);
      expect(resultReviewers).toIncludeSameMembers(reviewers);
    });
  });

  it('should update The Godfather tagline', async () => {
    const theGodfather = sampleMovies.find(
      (movie) => movie.title === 'The Godfather'
    )!;
    theGodfather.tagline = "An offer you can't refuse. Updated.";

    await moviesApi(session).upsertMovie({
      movies: [theGodfather],
    });

    const movies = await moviesApi(session).getMovies({
      titles: ['The Godfather'],
    });
    const theGodfatherUpdated = movies.find(
      (movie) => movie.title === 'The Godfather'
    )!;

    expect(theGodfatherUpdated.tagline).toEqual(theGodfather.tagline);
  });
});
```

```bash
npm test -- --watch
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
import { GetMoviesParams, Movie } from '../types/movies';

export const moviesApi = (session: Session) => ({
  ...
  getMovies: async (
    params: GetMoviesParams = { titles: [] }
  ): Promise<Movie[]> => {
    const result = await session.run(getMovies, params);
    const movies = result.records.map((record) => record.get('movie'));
    return movies;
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
npm test -- --watch
```

```
<Result>
```

### Commit

```bash
git add .
git commit -m "Filter Movies"
```

### Next step

[Actors and Reviewers](05-Actors-and-Reviewers)