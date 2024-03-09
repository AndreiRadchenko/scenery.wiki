## Filtering data from **Firestore**

[Firestore query doc](https://firebase.google.com/docs/firestore/query-data/queries#web-modular-api_4) | [How to query nested objects in firestore](https://stackoverflow.com/questions/52905836/how-to-query-nested-objects-in-firestore)

When you will try to perform query with `where('author.id', '==', user.id)` prop, you'll be asked about adding new index in you [firestore DB](https://console.firebase.google.com/project/scenery-53dd5/firestore/indexes?create_composite=Cktwcm9qZWN0cy9zY2VuZXJ5LTUzZGQ1L2RhdGFiYXNlcy8oZGVmYXVsdCkvY29sbGVjdGlvbkdyb3Vwcy9wb3N0cy9pbmRleGVzL18QARoNCglhdXRob3IuaWQQARoNCgl0aW1lc3RhbXAQAhoMCghfX25hbWVfXxAC).

![firestore DB index](./images/firebase/firestore-index.png)

Example of the query with filtering by `author.id`:

```js
import {
  collection,
  query,
  orderBy,
  startAfter,
  limit,
  getDocs,
  Timestamp,
  where,
} from 'firebase/firestore';

export const getPaginatedUserPosts = async (lastVisible, limits, user) => {
  let documentSnapshots = null;

  const q = lastVisible
    ? query(
        postsCollection,
        where('author.id', '==', user.id),
        orderBy('timestamp', 'desc'),
        startAfter(Timestamp.fromMillis(lastVisible)),
        limit(limits)
      )
    : query(
        postsCollection,
        where('author.id', '==', user.id),
        orderBy('timestamp', 'desc'),
        limit(limits)
      );

  try {
    documentSnapshots = await getDocs(q);
    return documentSnapshots;
  } catch (e) {
    console.log(e.message);
  }
};
```
