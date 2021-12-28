Object Type (OT) acts as a plugin into the system, that can be dynamically loaded and provides new functionality or e.g. integration with a new type of robot. In order to achieve smooth integration, please follow these practices:

* Do not use any third-party imports.
  * Only standard Python libraries and stuff from `arcor2` is allowed.
  * If anything special is required, it should be 'offloaded' into a separate service with which the OT will communicate e.g. using a REST API.
* Each OT has to be derived from `Generic`, or something else that is derived from it.
* OT class name must be in PascalCase.
* OTs are treated as abstract if they have any abstract method or are marked as abstract with the `_ABSTRACT` class property (`true` by default).

## Code Sharing

It is always good to avoid code duplication! If there is a set of OTs that needs to share some code, there are basically two ways...

### Abstract common ancestor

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