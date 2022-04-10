# Getting Started

## Install

1. Login to the github registry with your github account.

```bash
npm login --registry=https://npm.pkg.github.com
```

2. In the root of the target project, add the following to the .npmrc file:

```bash
@the-devoyage:registry=https://npm.pkg.github.com
```

3. Install

```bash
npm i @the-devoyage/mongo-filter-generator
```

## Import the Provided Typings

GraphQL:

Add the MFG `typeDefs` and `resolvers` to the schema. Doing so allows you to use Field Filters, Filter Configurations, and other provided types within a custom schema/SDL. See the reference section for a full list of the provided typings.

```ts
import { GraphQL } from "@the-devoyage/mongo-filter-generator";

const schema = buildFederatedSchema([
  { typeDefs: GraphQL.typeDefs, resolvers: GraphQL.resolvers },
  // ...other typeDefs and Resolvers
]);
```

Express:
With a restful api using typescript you can simply import the filters you need within the types file that you are working on.

## Type The Incoming Request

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
## Generate Mongo Filters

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