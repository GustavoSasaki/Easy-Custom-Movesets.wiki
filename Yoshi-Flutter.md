Allows the character to flutter in the air after jumping, similar to Yoshi's flutter jump in Super Mario World. You will first descent slowly, than gain speed and go up. To execute the move, press A after an jump.

![flutter](https://github.com/user-attachments/assets/0051a871-c2a5-4c99-94e0-1848b9fd6f20)


## Activation &amp; Limits

Name | Explanation | Default Value | Notes
-- | -- | -- | --
**yoshi_flutter_on** | Enables the ability to flutter after jumping. | false | —
yoshi_flutter_max_time | Maximum duration of a single flutter (in units). | — | Once this time is reached, fluttering stops.
yoshi_flutter_max_y_vel | Maximum vertical speed the character can reach while fluttering (units). | 28 | If this value is exceeded, fluttering stops.
yoshi_flutter_cooldown | Minimum time required between consecutive flutters (in units). | 21 | Prevents immediate reactivation of the flutter.
yoshi_flutter_reactivations | Number of times the character can flutter before landing. | 2 | —

## Flutter Movement  

| Name | Explanation | Default Value | Notes |  
| -- | -- | -- | -- |  
| **yoshi_flutter_stength_descending** | Upward force applied when fluttering while falling (units). | `17` | Helps counteract downward motion. |  
| **yoshi_flutter_stength_ascending** | Upward force applied when fluttering while ascending (units). | `6` | Less effective when already moving upward. |
| yoshi_flutter_angle_speed | Speed at which the character can change direction while fluttering (percentage). | `90` | — |  
| yoshi_flutter_speed | Horizontal movement speed while fluttering (percentage). | `100` | — |    

## Flutter Animation

| Name | Explanation | Default Value
| -- | -- | -- 
yoshi_flutter_animation |	Animation played during the flutter.|	CHAR_ANIM_RUNNING
  
