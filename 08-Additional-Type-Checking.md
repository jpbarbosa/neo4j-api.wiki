# Additional Type Checking

### People

```bash
code ./src/types/people.ts
```

```ts
import { Integer, Node, Relationship } from 'neo4j-driver';

...

export type PersonNode = Node<Integer, Person>;

export type ActedInRelationship = Relationship<Integer, ActedIn>;

export type ReviewedRelationship = Relationship<Integer, Reviewed>;
```

### Movies

```bash
code ./src/types/movies.ts
```

```ts
import { Integer, Node } from 'neo4j-driver';
import {
  ActedInRelationship,
  Actor,
  PersonNode,
  ReviewedRelationship,
  Reviewer,
} from './people';

...

export type MovieNode = Node<Integer, Movie>;

export type GetMoviesResult = {
  movie: Movie;
};

export type UpsertMoviesResult = {
  movie: MovieNode;
};

export type UpsertMoviesActorsResult = {
  actor: PersonNode;
  actedIn: ActedInRelationship;
  movie: MovieNode;
};

export type UpsertMoviesReviewersResult = {
  actor: PersonNode;
  actedIn: ReviewedRelationship;
  movie: MovieNode;
};

export type DeleteMoviesResult = {
  titles: string[];
};
```

### API

```bash
code ./src/graphApi/movies.ts
```

```ts
...
import {
  ...
  DeleteMoviesResult,
  GetMoviesResult,
  UpsertMoviesActorsResult,
  UpsertMoviesResult,
  UpsertMoviesReviewersResult,
} from '../types/movies';

export const moviesApi = (...) => ({
  upsertMovie: async (...) => {
    ...
    const moviesResult = await tx.run<UpsertMoviesResult>(...);
    const actorsResult = await tx.run<UpsertMoviesActorsResult>(...);
    const reviewersResult = await tx.run<UpsertMoviesReviewersResult>(...);
    ...
  },
  getMovies: async (...) => {
    const result = await session.run<GetMoviesResult>(...);
    ...
  },
  deleteMovies: async (...) => {
    const result = await session.run<DeleteMoviesResult>(...);
    ...
  },
});
```

### Test Result

<img width="1280" alt="Screen Shot 2022-11-28 at 9 54 45 PM" src="https://user-images.githubusercontent.com/2099381/204412088-740b0fc6-9ebc-4bfa-a69a-c28d3b44f353.png">

### Commit

```bash
git add .
git commit -m "Additional Type Checking"
```