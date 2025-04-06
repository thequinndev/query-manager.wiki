# Query Manager Documentation

## Module Intent
[Read about it here](https://github.com/thequinndev/query-manager/blob/main/module-intent.md)

## Purpose
The query manager allows you to package bespoke database queries as re-usable services. The query manager is not an ORM and doesn't do any query building. The intent is for you to create type-safe query items - purely from string queries - leveraging zod for validation and input and output shape.

## Defining the queries
First create a zod schema
```typescript
import { z } from "zod";

// Define a schema that matches the shape of your database table or entity
const userTableSchema = z.object({
    id: z.coerce.number().min(1).max(400000),
    name: z.string().min(1).max(50),
    description: z.string().max(1000),
    date: z.string().regex(/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z$/)
})
```
### Minimum parameters
Next, create a query item. These are the minimum keys for defining a query, but ``parameters`` is optional if not needed. The queries can be any query you can think of. Select, insert, update, upsert, delete, function calls. The only limitation is your imagination (or your db client). Speaking of the client, that will be covered in the next section.

- ``query``: - [required] - string - For example: 'select \* from create_user($1, $2)' - The query you want to run
- ``alias``: - [required] - string - For example: 'createUser' - The alias for this query
- ``description``: - [required] - string - The description for this query - Used for documentation
- ``parameters``: - [optional] - Record<string, ZodAny>[] - The parameters in order of use. The array format helps maintain this order.
  - If a parameter is used twice, then declare it twice and it will be merged down into a single item. Treat the parameters array like a tuple (see ``Note on duplicate parameters`` below).
- ``returns``: - [required] - ZodAny - The expected output data type schema.

### Optional parameters
* There are 3, additional, optional parameters you can set
    * ``intent``: [optional] - "Select" | "Insert" | "Update" | "Upsert" | "Delete" - The intent of your query
    * ``queryType``: [optional] - "BuiltQuery" | "Function" | "Procedure" - The type of query you wanted to run
    * ``onResultRetrieval``: [optional] - handler function that is run after the db result is retrieved, but before it has been parsed
* These optional parameters are only required if your database client of choice is a little picky. This will be covered in more detail in the ``Defining the client`` section below.

```typescript
import { query, queryGroup, queryParameter } from '@thequinndev/query-manager'

const createUser = query({
    query: 'select * from create_user($1, $2)',
    alias: 'createUser',
    description: 'Create a user',
    // Use the queryParameter helper function
    // to create explicit single-key objects for your query parameters
    parameters: [
        queryParameter('name', userTableSchema.shape.name),
        queryParameter('description', description: userTableSchema.shape.description)
    ],
    returns: userTableSchema
})

// When you are ready to package your queries, you can put them in groups by a common entity
const userQueries = queryGroup([
    createUser
])

```
## Defining the client
This library is primarily targeted at the documentation and packaging of queries as services. Due to the wild differences and complexities between clients, no hard implementation will likely ever be offered. However, a simple ClientInferface is provided to help you implement a client yourself. 

- You can see a working example using sqlite, here: https://github.com/thequinndev/query-manager/blob/main/examples/clients/sqlite.ts 
- and an example for demonstration purposes for postgres here: https://github.com/thequinndev/query-manager/blob/main/examples/clients/postgres.ts

The intent is that you will choose your own preferred DB client and implement it in accordance with the ClientInterface.

### The ClientInterface
```typescript
export interface ClientInterface<T> {
  client: T;
  setClient: (client: T) => void;
  statementRun: (options: StatementRunOptions) => Promise<any>;
}
```

### Implementing the interface
Using the sqlite client as an example

```typescript
import {
  ClientInterface,
  StatementRunOptions,
} from "@thequinndev/query-manager";
import Database from "better-sqlite3";

const db = new Database("query-manager.db");

// Provide the type of your chosen DB client as a generic parameter - in this case ClientInterface<Database.Database>
export const sqliteClient = (): ClientInterface<Database.Database> => {
  let client = db;

  // Implement the setClient method
  const setClient = (_client: Database.Database) => {
    client = _client;
  };

  // Implement the statementRun method
  // This method is run for all query items
  // Metadata is provided to you to help you handle more unique cases
  // Or where your chosen client is very bespoke.
  const statementRun = async (options: StatementRunOptions) => {
    const { queryItem, parameters } = options;

    const prepared = client.prepare(queryItem.query);

    // If your query had parameters, then the parameters object will offer 2 methods
    // keyValueResolver or arrayResolver
    // Use whichever one suits your client better
    // arrayResolver works bests for clients that run
    // like stmt.execute('select from abc where x = ? and y = ?', [x, y])

    // keyValueResolver works bests for clients that run
    // like stmt.execute('select from abc where x = :x and y = :y', {x: xVal, y: yVal})

    // You can use either of these functions to resolve the incoming parameters
    const resolvedParams = queryItem.parameters?.arrayResolver(parameters);

    // The query item meta is populated for your
    // depending on some values you defined in the query
    // isSelect is true if intent: 'Select' is set
    if (queryItem.meta.isSelect) {
      // returnsOne is true if your returns zod schema was an object
      if (queryItem.meta.returnsOne) {
        const result = resolvedParams
          ? prepared.get(resolvedParams)
          : prepared.get();
        return result;
      }
      // returnsMany is true if your returns schema was an array
      if (queryItem.meta.returnsMany) {
        const result = resolvedParams
          ? prepared.all(resolvedParams)
          : prepared.all();
        return result;
      }
    }

    const result = resolvedParams
      ? prepared.run(resolvedParams)
      : prepared.run();
    // Return your completed result
    return result;
  };

  // Return each of these to satisfy the interface
  return {
    // The client interface only deals with running queries
    // The raw client is returned so you can handle all other DB operations natively, such as transactions.
    client: db,
    statementRun,
    setClient,
  };
};

```
## Using the client
The final step is to actually use your client. Here we will combine the query group from earlier, with the sqlite client above.

### The QueryManager

```typescript
import { QueryManager } from "@thequinndev/query-manager"

const userQueryManager = QueryManager({
   // This was created in the example above
   client: sqliteClient(),
   // This was created using the queryGroup function above
   queries: userQueries
})

```
#### Invoking the queries
```typescript
// Invoking the request is as simple as specifying the alias and providing the parameters
// Both the inputs and outputs will be type-safe and match your earlier definitions.
const result = await userQueryManager.run('createUser', {name: 'test', description: 'test'})
```

For a more complete end to end example, please refer to: https://github.com/thequinndev/query-manager/blob/main/examples/clients/postgres.ts

#### (Optional) - doOperationAsClient - helper function
You can also bypass the default ``run`` function and create your own bespoke query runner, in instances that are more 'interesting'. While still maintaining type safety.
```typescript
    const result = await userQueryManager.doOperationAsClient(
      "createUser",
      // client - your DB client
      // queryItem - The full queryItem definition
      // parameters - a helper function that will make your parameters type safe
      // result - a helper function that will return your result as the correct type
      ({ client, queryItem, parameters, result }) => {
        return result(
          client.prepare(queryItem.query).get(
            queryItem.parameters?.arrayResolver(
              parameters({
                name: 'test',
                description: 'test'
              }),
            ),
          ),
        )
      },
    )
```

### Note on duplicate parameters
Hyphothetically if you need to use the same parameter twice in a query. For example here (bad example for demonstration only) where $1 and $2 will be the same user_id.

```sql
select * from my_table
where user_id = $1
AND user_id NOT IN (
  select user_id from my_table where user_id <> $2
)
```

In this instance you would declare the property twice and it will be merged down into one key in the function call. You need to declare all the values so every item in the array can be parameterized properly.
```typescript
const userIdParameter = queryParameter("id", userTableSchema.shape.id);

const queryThatWillNeverHappen = query({
  query: `select * from my_table
    where user_id = $1
    AND user_id NOT IN (
      select user_id from my_table where user_id <> $2
    )`,
  alias: "queryThatWillNeverHappen",
  description: "Just an example for merging keys",
  parameters: [userIdParameter, userIdParameter],
  returns: z.unknown(),
});
// userId only needs to be populated once
queryManager.run("queryThatWillNeverHappen", { userId: 1234 });
```