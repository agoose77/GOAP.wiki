## Effect Plugins
Some actions provide a service rather than explicit task, which depend upon the goal state (request).
Any action whose effect value(s) are equal to the Python `Ellipsis` object `...` resolve their goal state from the goal state of the parent planner node, which ultimately descends from the Goal state.

These effects are called 'Plugins'.

### Example
```python
from goap.planner import Action


def play_sound(sound_path):
    raise NotImplementedError


class PlaySoundService(Action):
    effects = {'play_sound': ...}

    def on_enter(self, world_state, goal_state):
        sound_path = goal_state['effects']
        play_sound(sound_path)
```

## Precondition forwarding
Preconditions can expose effect 'plugins' using the `expose(name)` function. This creates an object which is resolved by the system from the goal state during planning.

### Example
```python
from goap.action import Action, reference
from goap.planner import Planner


def play_sound(sound_path):
    print(f"Listen! {sound_path}")


class PlaySoundService(Action):
    effects = {'play_sound': ...}
    # Expose effect value to another service
    preconditions = {'log_text': reference('play_sound')}

    def on_enter(self, world_state, goal_state):
        sound_path = goal_state['play_sound']
        play_sound(sound_path)


class LoggerService(Action):
    effects = {'log_text': ...} # Plugin to log text to file

    def on_enter(self, world_state, goal_state):
        text = goal_state['log_text']
        print(f"Log! {text}")


if __name__ == "__main__":

    world_state = {"log_text": None, "play_sound": None}
    goal_state = {"play_sound": "file://sound.wav"}

    actions = [PlaySoundService(), LoggerService()]
    plan = Planner(actions, world_state).find_plan_for_goal(goal_state)

    while plan.update():
        pass


```
