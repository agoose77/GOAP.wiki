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
from goap.planner import Action, expose
from logging import getLogger

logger = getLogger(__name__)


def play_sound(sound_path):
    raise NotImplementedError


class PlaySoundService(Action):
    effects = {'play_sound': ...}
    preconditions = {'log_text': expose('play_sound')} # Expose effect value to another service

    def on_enter(self, world_state, goal_state):
        sound_path = goal_state['play_sound']
        play_sound(sound_path)


class LoggerService(Action):
    effects = {'log_text': ...} # Plugin to log text to file

    def on_enter(self, world_state, goal_state):
        text = goal_state['log_text']
        logger.info(text)
```
