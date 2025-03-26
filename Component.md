## Component

A component is a simple class, which should extend the base `Component` class. Each component may only contain mutable data. No methods to obscure the data. All handling of this data should be done in the `System` classes

All components are contained within the `dk.sdu.petni23.common.components` package, in the `Common` module

***

An example is the simple `PositionComponent`:

```
public class PositionComponent extends Component
{
    public final Vector2D position = new Vector2D(0,0);

}
```
This component contains no implementation, only data. This is enforced to ensure a strong seperation between data and implementation
