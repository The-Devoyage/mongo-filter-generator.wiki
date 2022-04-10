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

## Import Types and Resolvers

GraphQL:

First, add the MFG `typeDefs` and `resolvers` to the schema. Doing so allows you to use `FieldFilter`, `FilterConfig`, and `Stats` (along with other provided types, see reference for more) within a custom schema. It also provides the `ObjectID` and `DateTime` scalars to all of your current typeDefs.

```ts
import { GraphQL } from "@the-devoyage/mongo-filter-generator";

const schema = buildFederatedSchema([
  { typeDefs: GraphQL.typeDefs, resolvers: GraphQL.resolvers },
  // ...other typeDefs and Resolvers
]);
```

ExpressJS:

If you are using express, the types do not need to be imported or installed separately. No action is needed for this step.

## Add Field or Array Filters To Your Custom Schema

`FieldFilters` allow each property of a document to be filterable by requested criteria. The Field Filter Types grant options to the client by shaping the expected request which will enter the server. Check the reference below for all provided filters, inputs, types, and scalars that can be used to shape requests.

Since you added the `GraphQL` types and resolvers to your schema, you do not need to re-declare them in the SDL. Simply use the types to define the properties of an input. The examples below demonstrate some methods to type inputs/request body. 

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
    users: StringArrayFieldFilter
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

With express you do not need to tell the server about every single detail. You can simply define a type for incoming request.body and use it within your routes.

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



