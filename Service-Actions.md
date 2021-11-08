## Service Actions
Some actions provide a service rather than explicit task, which depend upon the goal state (request).
Any action whose effect value(s) are equal to the Python `Ellipsis` object `...` will satisfy any goal (or precondition) that requires the particular symbol .This is particularly useful as it allows the action to satisfy goals that have not been defined at class definition time.
These actions/effects are called 'services'. 

### Example
```python
from goap.action import Action


class PlaySoundService(Action):
    effects = {'play_sound': ...}
```

Sometimes, only a certain set of values might actually be valid for a given service. This can be enforced by adding procedural conditions.

## Precondition forwarding
Preconditions can pass-through effect values using the `reference(name)` function. This creates an object which is resolved by the system from the goal state during planning. 

### Example
```python
from goap.action import Action, reference
from goap.planner import RegressivePlanner


class PlaySoundService(Action):
    effects = {'play_sound': ...}
    # Expose effect value to another service
    preconditions = {'log_text': reference('play_sound')}


class LoggerService(Action):
    effects = {'log_text': ...} # Plugin to log text to file


if __name__ == "__main__":
    world_state = {"log_text": None, "play_sound": None}
    goal_state = {"play_sound": "file://sound.wav"}

    actions = [PlaySoundService(), LoggerService()]
    planner = Planner(world_state, actions)
    plan = planner.find_plan(goal_state)
    print(plan)
```
