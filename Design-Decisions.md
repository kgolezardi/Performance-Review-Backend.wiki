## Interactors
* GraphQL schemas should not know anything about the logic. So we create an interactor module, including all the logics necessary for GraphQL to work. In this manner, other API libraries (e.g. REST, gRPC) will use the same logic, with no duplicate code, if we decide to use new libraries one day!

* It's the schema's job to refine the input and get it ready for the interactors.

* Interactors should not know about the request context.

* No module should use the methods inside the schema module, except the schema itself. That is, if we decide to remove the API, we should be able to remove the schema packages, remove its path from `urlpatterns`, and remove its settings in `settings.py`. No further change should be necessary.

## Others
* We try to return early, instead of returning late, if we encounter an error. For more information about this pattern, visit [this link](http://www.itamarweiss.com/personal/2018/02/28/return-early-pattern.html).