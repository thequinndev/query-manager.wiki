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
* There are 2, additional, optional parameters you can set
    * ``intent``: [optional] - "Select" | "Insert" | "Update" | "Upsert" | "Delete" - The intent of your query
    * ``queryType``: [optional] - "BuiltQuery" | "Function" | "Procedure" - The type of query you wanted to run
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
This library is primarily targeted at the documentation and packaging of queries as services. No implementation will likely ever be offered. However, a simple ClientInferface is provided. You can see a working example using sqlite, here: https://github.com/thequinndev/query-manager/blob/main/examples/clients/sqlite.ts and an example for demonstration purposes for postgres here: https://github.com/thequinndev/query-manager/blob/main/examples/clients/postgres.ts

The intent is that you will choose your own preferred DB client and implement it in accordance with the ClientInterface.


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