Glides forward instead of diving. To execute this move, press B while airborne.

![glide_dive](https://github.com/user-attachments/assets/25ad913b-7212-447d-9a91-85ee2694b8d3)


## Activation & Duration

Name | Explanation | Default Value 
-- | -- | -- |
glide_dive_on | Enables the Glide Dive move. | false 
glide_dive_max_time | Maximum time the character can Glide Dive (units). | 999 
glide_dive_min_forward_speed | If the character is slower than the minimum forward speed, the glide stops (units). | 0 


## Glide Dive Mechanics
Name | Explanation | Default Value  | Notes
-- | -- | -- | --
glide_dive_forward_vel | Initial forward velocity when starting a Glide Dive (units). | 50 | —
glide_dive_slowdown | Forward velocity lost per frame while Glide Diving (units). | 0.25 | —
glide_dive_y_vel | Fixed vertical velocity applied while Glide Diving (units). | -5 | Determines descent speed.
glide_dive_angle_speed | Control over the angle while Glide Diving (percentage). | 75 | Higher values allow sharper turns.

## Visual & Animation
Name | Explanation | Default Value
-- | -- | -- 
glide_dive_render_with_wing_cap | Displays the character with a wing cap while Glide Diving. | false 
glide_dive_disable_spin | Disables the spin animation when starting a Glide Dive. | false



