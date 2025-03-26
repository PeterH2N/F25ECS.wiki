Entities are objects contained in the game engine. Entities are comprised only of components, and an ID.

Components are stored in a hash map, with the classtype of the component as the key. This ensures that an entity can never contain more than one instance of a component.

An entity is added to the game engine with the `Engine.add(Entity)` function. Entities are removed through their ID, with `Engine.remove(Long)`