# Query Manager Documentation

## Module Intent
[Read about it here](https://github.com/thequinndev/query-manager/blob/main/module-intent.md)

## Purpose
The query manager allows you to package bespoke database queries as re-usable services. The query manager is not an ORM and doesn't do any query building. The intent is for you to create type-safe query items - purely from string queries - leveraging zod for validation and input and output shape.

```typescript
import { z } from "zod";
import { query, queryGroup, queryParameter } from '@thequinndev/query-manager'

// Define a schema that matches the shape of your database table or entity
const userTableSchema = z.object({
    id: z.coerce.number().min(1).max(400000),
    name: z.string().min(1).max(50),
    description: z.string().max(1000),
    date: z.string().regex(/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z$/)
})

const createUser = query({
    query: 'select * from create_user($1, $2)',
    alias: 'createUser',
    description: 'Create a user',
    // Use the queryParameter helper function to create explicit single-key objects for your query parameters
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