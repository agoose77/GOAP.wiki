# demo.py
The basic demo `demo.py` provides a 3-action, 1-goal example for the GOAP planner.

The three actions `GetAxe`, `CutTrees`, and `GoTo` are chained together to produce the following plan
![Graph of GOAP plan](images/graph.png)

It can be seen in the image above that there are two `GoTo` actions, one first to move the agent to the location of an Axe, the second to move the agent-with-axe to the location of a suitable tree.

Using the [Service API](Service-Actions), the `GoTo` action is intelligently added twice to satisfy two separate GoTo goals. The planner will try both `CutTrees`->`GoTo`->`GetAxe`->`GoTo` (the valid plan) and `CutTrees`->`GetAxe`, yet in the latter case, the planner will realise that although it can solve some preconditions of `CutTrees` (namely `has_axe`) with the `GetAxe` action, it will overwrite an unsatisfied precondition `at_location` of `CutTrees` and the planner does not continue with the branch.