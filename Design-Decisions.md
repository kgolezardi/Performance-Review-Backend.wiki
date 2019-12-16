## Interactors
* GraphQL schemas should not know anything about the logic. So we create an interactor module, including all the logics necessary for GraphQL to work. In this manner, other API libraries will use the same logic, with no duplicate code, if we decide to use new libraries one day!

* It's the schema's job to refine the input and get it ready for the interactors.

* Interactors should not know about the request context.

## Others
* We try to return early, instead of returning late, if we encounter an error.