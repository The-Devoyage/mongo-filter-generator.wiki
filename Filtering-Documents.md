Making filtering easy is a major aspect of MFG. There are two steps that need to be done, server-side, to enable some instant filtering options to the client. First you must define what shape the incoming request to the server will have, then you need to convert that request to a Mongo Filter. 

## Define

Field Filters are types provided by MFG to help provide options for filtering and paginating. They allow each property of a document to be filterable by requested criteria. 

In the example below, an `Account` will have an email property which is a string in the database. We can see this in the definition of Account. When requesting accounts, the client might want to filter the results based on the email. To allow them to have filtering options, we apply the `StringFieldFilter` type, provided by MFG, to the email property of the `GetAccountsInput`. 

GraphQL Example

```ts
import { gql } from "apollo-server-core";

export const typeDefs = gql`
  type Account {
    _id: ObjectID!
    createdAt: DateTime!
    email: String!
    role: Int!
    users: [User!]!
    nested_details: NestedDetails!
  }

  type User {
    _id: ObjectID!
  }

  type NestedDetails {
    age: Int!
    married: Boolean!
  }

  input GetAccountsInput {
    _id: StringFieldFilter
    users: StringArrayFieldFilter # Find documents that have a specified property in an array.
    email: StringFieldFilter
    role: [IntFieldFilter] # Arrays Accepted
    nested_details: NestedDetailsInput # Nested Objects are Valid
    config: FilterConfig # Allow client to specify pagination and sorting options for the query
  }

  input NestedDetailsInput {
    age: IntFieldFilter
    married: BooleanFieldFilter
  }

  # Returned from the FindAndPaginate Method
  type GetAccountsResponse {
    stats: Stats 
    data: [Account]
  }

  extend type Query {
    getAccounts(getAccountsInput: GetAccountsInput!): GetAccountsResponse!
  }
`;
```

Express Example

With express you do not need to tell the server about every single detail. You can simply define a type for incoming request.body and use it within your routes. Nested filters and arrays are also accepted, just like in the graphql example above.

```ts
import {
  StringFieldFilter,
  StringArrayFieldFilter,
  IntFieldFilter,
  FilterConfig,
} from "@the-devoyage/mongo-filter-generator";

export interface GetDogsRequestBody {
  _id?: StringFieldFilter;
  name?: StringArrayFieldFilter;
  breed?: StringFieldFilter;
  age?: IntFieldFilter[]; // Just like above, Arrays Accepted! 
  favoriteFoods?: StringArrayFieldFilter;
  createdAt?: StringArrayFieldFilter;
  config?: FilterConfig; // Allow client to specify filtering and pagination options for the query
}
```
## Generate

Now that we have defined the shape of the incoming request, we can use the `GenerateMongo` function to convert it to a Mongo filter.

You may use the generated filter with the standard `document.find()` method or with the provided `mongooseDocument.findAndPaginate()` method (some setup is required for `findAndPaginate`).

Graphql Example:

```ts
// Resolvers.ts
import { GenerateMongo } from "@the-devoyage/mongo-filter-generator";
import { Account } from "models";

export const Query: QueryResolvers = {
  getAccounts: async (_, args) => {
    const { filter } = GenerateMongo<IAccount>({
      fieldFilters: args.getUsersInput,
    });

    const accounts = await Account.find<IAccount>(filter);

    return accounts;
  },
};
```

Express JS Example

```ts
app.get("/", (req, res) => {
  const request: GetDogsRequestBody = req.body;

  const { filter } = GenerateMongo<IDog>({
    fieldFilters: request,
    config: request.config,
  });

  // Use filters to find the requested documents
  const dogs = await Dog.find<IDog>(filter);

  res.json(dogs);
});
```