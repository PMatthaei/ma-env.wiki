# State
# Actions
**No-op Action**:

"No operation" if the agent has no valid action to choose from or decides to wait.

**Movement Action**:
* in discrete 2-dimensional space: vector `[x, y]` where `x,y in {+1, -1,  0}` to build movement actions into North, South, West and East
* in continuous 2-dimensional space: TBA
* in continuous 3-dimensional space: TBA

**Action Value Tensor and Action Indices:**

Contains all actions(No-Op, Movement, Targeting) in a single tensor. Each row represents a action for a given action index. Assuming an agent chose index `0` as his action (no-op) the value will be `[0,0,0]`. Since there will be no movement in x or y-axis and no unit id is provided as target.

Action Index to Environment Action:

Select Action Value from Action Value Tensor via Action Indices Tensor

Position Update:
Agent X,Y Tensor += Movement Tensor X,Y

Position Collision Detection after Update:
Agent X,Y Tensor
