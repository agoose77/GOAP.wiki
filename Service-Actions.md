Some actions provide a service rather than explicit task, which depend upon the goal state (request).
Any Action whose effect value(s) are equal to the Python ```python Ellipsis``` object `...` are populated from the goal state of the planner node, which ultimately descends from the Goal state.

### Example
```python
def play_sound(sound_path):
    raise NotImplementedError

class PlaySoundService(Action):
    effects = {'play_sound': ...}

    def on_enter(self, world_state, goal_state):
        sound_path = goal_state['effects']
        play_sound(sound_path)
```