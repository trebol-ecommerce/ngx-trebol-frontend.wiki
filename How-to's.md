**Page under construction**

***


# How to's

## Add new entity to the management dashboard
Suppose you want to create a new model entity and include functionality to edit its data under the management section of the app. You'd have to follow these steps:
- Add an injection token for api client services to the file `src/app/api/api-service-injection-tokens.ts`
- Create an implementation of `ITransactionalEntityDataApiService<T>` along others inside the `http` and `local-memory` api modules (obviously the `http` implementation is the important one, but I encourage doing both)
- Include a provider on each api module, for its corresponding implementation using the new injection token you created at the start, see the modules themselves for examples.
- Create a entity form component for your model, should go into `src/app/shared/components/` where examples exist for every managed entity. Make sure to declare and export it correctly in the module, like the rest of entity form components. Make sure you use the correct api service injection token.
- Add a component/service couple like the existing ones in `src/management/routes/` (all of them are descendants of `DataManagerComponentDirective<T>` and `DataManagerServiceDirective<T>`). Make sure you update the correct api service injection token.
- And finally, include the route data to forward to that component inside the array declared in `src/management/management-routing.module.ts`. The sidenav will show it up.

You can let the entity form component do all the validation and execute business rules if any are required.