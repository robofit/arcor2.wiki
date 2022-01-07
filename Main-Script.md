When a project contains user-defined logic, the Build Service generates the Main Script while publishing the package. The script's structure looks like this (with explanatory comments added):

```python
# import of Object Types
from object_types.time_actions import TimeActions

# generated helper class for easier access 
from action_points import ActionPoints

# contains scene/project data, manages object instances, etc.
from arcor2_runtime.resources import Resources

# helper function to print exceptions in JSON format
from arcor2_runtime.exceptions import print_exception

def main(res: Resources) -> None:
    
    # provides properties as e.g. aps.my_action_point.poses.default
    aps = ActionPoints(res)
    
    # object instances
    time_actions: TimeActions = res.objects['obj_085380112a824d8eb0ebd6ed83fa27e8']
    
    # project parameters (these two are automatically) created for each project
    scene_id = 'scn_e71fffb9ae474946989834e7736a1a20'
    project_id = 'pro_5eec532b4f6c4bdb89faac5dd81d47cb'
    
    # the main loop
    while True:
        # actions defined within the project
        # 'an' corresponds to the action name defined in the project and therefore can be mapped to its ID
        time_actions.sleep(1.0, an='my_sleep')


if (__name__ == '__main__'):
    try:
        # the Resources' context manager handles Arcor2Exception-based exceptions
        with Resources() as res:
            main(res)
    except Exception as e:
        # ...just in case that there is some unhandled exception
        print_exception(e)
```
Under normal circumstances, the script is executed by the Execution Service as its subprocess. However, it is also possible to run it manually for e.g. debugging purposes - it is just an ordinary Python script. The only specific thing is, that it prints out execution-related data in JSON format and it reads and checks `stdin` for a few specific commands.

## Resources Class

## Manually Written Script

## Communication with Execution Service