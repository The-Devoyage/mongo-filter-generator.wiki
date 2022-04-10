# Mongo Filter Generator

## Introduction

The Mongo Filter Generator library is designed to add standardized filtering and pagination methods throughout GraphQL or Restful APIs with minimal effort.

## Automatic Filtering and Pagination - 

### The Quick Overview

1. Client sends typed requests to API. MFG Provides the Types. These types provide available filtering options for documents in the database.
2. API Receives typed requests and converts it directly to Mongo Filters. It searches the request for the right type shapes and converts them to an object usable with a Mongo DB.
3. Use the Generated Mongo Filter with Mongoose as you normally would, or you can use provided mongoose plugin to fetch paginated data.

The idea is to minimize the need to write custom filtering and paginating code. Resolvers or Routes can find, filter, and paginate  with as little as 3 lines of code. 

```ts
const {filter} = GenerateMongo(args.getUsersInput);
const users = await User.findAndPaginate(filter);
return users;
```

## This Wiki

Thanks for checking out MFG! It's been a fun library to create. This wiki is being created to help document how to install MFG and use it with various examples. Thanks for your support!
