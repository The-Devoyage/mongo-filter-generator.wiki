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

## Setup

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

