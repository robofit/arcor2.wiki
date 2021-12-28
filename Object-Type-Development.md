Object Type (OT) acts as a plugin into the system, that can be dynamically loaded and provides new functionality or e.g. integration with a new type of robot. In order to achieve smooth integration, please follow these practices:

* Do not use any third-party imports.
  * Only standard Python libraries and stuff from `arcor2` is allowed.
  * If anything special is required, it should be 'offloaded' into a separate service with which the OT will communicate e.g. using a REST API.
* Each OT has to be derived from `Generic`, or something else that is derived from it.
* OT class name must be in PascalCase.
* OTs are treated as abstract if they have any abstract method or are marked as abstract with the `_ABSTRACT` class property (`true` by default).
* Use `upload_def` function to upload class definition to the Project service. It does some basic checks.

## Built-in base classes

There is a set of built-in abstract base classes defined in `arcor2.object_types.abstract` - one of those has to be used as an ancestor (directly or indirectly) for any OT.

### Generic

The most generic base class (surprise!), which defines basic API (properties as `id` and `name` and methods as e.g. `cleanup`) that is common for all derived classes. Typically, it is used as a base for objects that have no counterpart in the workplace, like databases, cloud APIs, etc. An example could be [LogicActions](/robofit/arcor2/blob/master/src/python/arcor2/object_types/logic_actions.py) - OT providing logical actions (e.g. for comparing two values).

TBD: DYNAMIC_PARAMS, CANCEL_MAPPING, settings, cleanup (when it is called)

### GenericWithPose

### CollisionObject

### VirtualCollisionObject

### Robot

### MultiArmRobot

### Camera

## Code Sharing

It is always good to avoid code duplication! If there is a set of OTs that needs to share some code, there are basically two ways...

### Common (abstract) ancestor

Put the shared code into the common ancestor so it will be available in all classes derived from it. If the ancestor is abstract, it won't appear in the user interfaces. An example:

```python
class MySharedCode(Generic):  # my_shared_code.py, won't appear in AREditor

    def shared_method() -> None:
        pass

    def shared_action(*, an: Optional[str]=None) -> None:

    shared_action.__action__ = ActionMetadata()  # type: ignore  # needed because of mypy

class ActualObjectType(MySharedCode):  # actual_object_type.py, will appear in AREditor

    _ABSTRACT = False

    def fancy_action(*, an: Optional[str]=None) -> None:
        self.shared_method()  # method from ancestor

    fancy_action.__action__ = ActionMetadata()  # type: ignore
```

...like this, the ARServer will recognize two actions for `ActualObjectType`: `shared_action` (inherited from `MySharedCode`) and `fancy_action`.

### Mixin

Using mixins is a common Python pattern - those are simple, single-responsibility classes and are 'included' through multiple inheritance. If there is a need to share a code between OTs derived from different bases, using mixins is the proper way to go! The example which would not be possible using the previous approach:

```python

class DbConnectionMixin:  # db_connection_mixin.py, based on object

    def report(what: str) -> None:
        pass

class MyRobot(DbConnectionMixin, Robot):  # my_robot.py, mixins first, something based on Generic last
   
    def move() -> None:
        self.report("moving")
        ...

class MyCamera(DbConnectionMixin, Camera):  # my_camera.py

    def capture() -> None:
        self.report("capturing")
        ...
```