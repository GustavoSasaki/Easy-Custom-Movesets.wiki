## Ground Pound
Name | Explanation | Default Value | Observation
-- | -- | -- | --
| ground_pound_antecipation_speed_up       | 		Adjusts the speed of the spinning animation before a ground pound.  | no | `small`  Increases speed by 20% , `medium`  Increases speed by 25%, `fast` Increases speed by 80% and `immediately` skips animation|
| ground_pound_gravity       |  Gravity effect applied during a ground pound (percentage).  | gravity (100) | —
| ground_pound_max_y_vel       |  Increases the maximum Y velocity during a ground pound (percentage).  |  100 | —
| ground_pound_shake       |  Adjusts the intensity of the camera shake when ground pounding (percentage).   |  100 | —

## Ground Pound Jump
A special jump that launches the character forward.
Press A after performing a ground pound to execute this move.

![ground_pound_jump](https://github.com/user-attachments/assets/bb9db83b-2f43-4495-a9d7-fc750f621418)


Name | Explanation | Default Value
-- | -- | --
| **ground_pound_jump_on**       | 	Enables the ability to perform a ground pound jump.  | false 
| ground_pound_jump_strength       | 	Height of the ground pound jump (in units). |  70 | 
| ground_pound_jump_forward_vel       |  Horizontal velocity of the ground pound jump (in units).  |  5 | 
| ground_pound_jump_dive_on       |  Allows the character to dive after a ground pound jump.   |  false |  


## Ground Pound Dive
Dive while performing an ground pound

![ground_pound_dive](https://github.com/user-attachments/assets/de556394-323e-4556-8c3d-7d9dfdbb4fe5)


Name | Explanation | Default Value
-- | -- | --
| **ground_pound_dive_on**      | 	Enables the ability to dive from a ground pound. | false |  
| ground_pound_dive_y_vel       | 	Additional vertical velocity when diving after a ground pound (in units).  | 0 
| ground_pound_dive_forward_vel       | 	Forward velocity added when diving after a ground pound (in units).  | dive_max_velocity (48) | 
