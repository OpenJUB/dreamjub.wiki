This page lists a tree of the URLs we will have, and a detailed description for each endpoint further below.

## URL structure
* /v1/ -- API version 1
   * /v1/users/ -- Namespace for getting information about users. 
       * /v1/users/get -- Namespace for getting information about a specific user
           * GET /v1/users/get/me -- Gets information about the currently authenticated user (if applicable)
               * Returns a user object or a 404. 
           * GET /v1/users/get/name/$username -- Gets information about a single user by username
               * Returns a user object or a 404. 
       * /v1/users/search -- Namespace for searching for users
           * POST /v1/users/search/json -- Searches for users using a json search object
               * Takes as parameter a JSON search object (see below)
               * Returns a (paginated) list of users.
           * POST /v1/users/search/string -- Searches for users using a search string
               * Takes a full-text search string. 
               * Returns a (paginated) list of users. 

## Search format
The search format is based on the following abstract grammar. Everything starting with // is a comment. 

```
EXPRESSION       = BOOLEAN 
                 | UNARY_OP
                 | BINARY_OP
                 | BINARY_FILTER
UNARY_OP         = "not" EXPRESSION
BINARY_OP        = EXPRESSION "and" EXPRESSION
                 | EXPRESSION "or" EXPRESSION
                 | EXPRESSION "nand" EXPRESSION
                 | EXPRESSION "xor" EXPRESSION
BINARY_FILTER    = STRING "equals" STRING
                 | STRING "less" NUMBER
                 | STRING "less or equal" NUMBER
                 | STRING "greater" NUMBER
                 | STRING "greater or equal" NUMBER
                 | STRING "contains" STRING
                 | STRING "matches" STRING
```

### JSON search syntax
(TODO)
### TEXT search syntax
(TODO)