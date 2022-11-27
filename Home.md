Action Value Tensor: Contains all actions -> No-Op, Movement, Targeting

Action Index to Environment Action:
Select Action Value from Action Value Tensor via Action Indices Tensor

Position Update:
Agent X,Y Tensor += Movement Tensor X,Y

Position Collision Detection after Update:
Agent X,Y Tensor
