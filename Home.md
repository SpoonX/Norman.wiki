## The gist

### EntityManager
The entity manager is responsible for persisting, fetching repositories and core logic.

### Repositories
Repositories will be responsible for default behavior such as find queries. Repositories can be extended to include custom functionality. One example is `.findByRelationWithLanguage()`. Repositories also have access to queryBuilders for SQL based adapters, and native for object storage.

### Entities
Entities have schemas. Entities are responsible for the structure of data alone. Entities may have relations with other entities. Entities hold default methods such as .save(), .destroy(), .dirty() etc.

### adapters
In stead of unifying all databases using a single interface, I want to take a slightly different approach. Repositories can (and should) implement logic that is adapter specific. If one adapter can take advantage of a specific adapter, it should.

By default, engines _do_ have support for basic operations such as default `crud`. Any other logic must be implemented on the engine itself, or in a repository.

### Relations
Relations will have the intelligence as provided by the adapter. For instance, SQL based adapters have amazing support for this, whereas mongo doesn't even know the concept. There's still a way to implement support, but it should be made clear to the user that the adapter wasn't meant to do what they want it to do.

It will also be possible to populate partial entities. It will even be possible to populate entities, even partial entities, from custom queries.

### Schemas
Schema's are defined using [json-schema](http://json-schema.org/). This allows for ultimate flexibility.

* Swagger
* Validation (client side, too)
* Generator tools

It should be possible to specify indexes. Even compound indexes.

### Migration tools
Each adapter supplies its own migration strategy. I want to have the ORM generate migration files for you. It could execute queries automatically, but that doesn't encourage versioned schemas.

On top of that, I want the tool (CLI) to allow you to dump instructions for `create` and `alter`. This is useful when setting up a new environment.

## Goals
I wouldn't be building this if I didn't have a reason. I should keep these in mind during development.

### Typing
An IDE can't make sense of what sails does. It's globals all over the place, and requires don't work for models. On top of that, it just doesn't make sense. I want everything to be verbose. Everything to make sense, and have typing enabled.

Classes extend from other classes. And thus so will an entity (allowing the IDE to tell us there's a .save() method for instance).

### Testing
I want to write the ORM test driven. First I'll design the API, then I'll write the tests. Then I'll implement the code.

Also, I want to make it easy to write tests for the application using Norman. Using classes will help us go a long way, because those can be mocked easier.

### Sober
No magic. There can be magic behavior that does what you want, but that has to be something you have to enable.

### Structure
I want, if anything, for this lib to provide structure. Not everyone likes ORM systems, and that's fine. So I want this to be more than just an ORM. Repositories and entities can be used without using the ORM as an ORM.