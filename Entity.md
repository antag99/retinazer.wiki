Entities are the data containers of entity systems. In retinazer, they are implemented as plain integers; this decision was made as it's most transparent and consistent with the actual behaviour of the framework; it's also the only way to go if maximum performance is desired. Handles are provided as a convenient wrapper around entities, see [[Handle]].

Mappers are used for retrieving and modifying the components of an entity. See [[Mapper]] for details.

Entities are created using the `Engine#createEntity()` method; this returns a reused [[Handle]] that can be used for immediately modifying the composition of the entity. Note that once another
entity is created, the returned handle will point to that entity; do **not** keep it around.

Entity sets are used for storing sets of entities, such as those matched by a [[Family]]. They can also store user-defined groups of entities; see [[EntitySet]] for more information.