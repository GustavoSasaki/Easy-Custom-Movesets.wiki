## Long jump Triple Jump
Execute an triple jump by pressing A without pressing Z after an long jump.

![long_jump_triple_jump](https://github.com/user-attachments/assets/1ba492c9-8204-4c56-9c6e-9ffac578f43f)


Name | Explanation | Default Value | Observation
-- | -- | -- | --
| long_jump_triple_jump_on       | 	Enables long jump triple jump  | false |  |
| long_jump_triple_jump_strength       |  Increases the height of the triple jump after long jump (percentage).  |  triple_jump_strength (100) |  |
| long_jump_triple_jump_forward_vel       |  Set horizontal velocity of long jump triple jump (units).   |  nil | if nil, does not change current velocity |
| long_jump_triple_jump_add_forward_vel       |  Added horizontal velocity of long jump triple jump (units).   |  0 | |

## Super Side Flip
Execute an side flip with increase height and speed by executing an side flip after an long jump.

![ssd](https://github.com/user-attachments/assets/33e6b96f-70c7-411a-a76b-793ac9e03639)


Name | Explanation | Default Value | Observation
-- | -- | -- | --
| super_side_flip_on       | 	Enables Super Side Flip. | false | |
| super_side_flip_strength       |  Height of super side flip (units).   |  75 | |
| super_side_flip_convert_foward_vel       | Conversion from forward velocity of the long jump into the side flip (percentage).  |  100 | |
| super_side_flip_add_foward_vel       |  Horizontal velocity added when super side flip (units) |  20 | |
| super_side_flip_kick_strength       |  Height of the kick when doing super side flip (percentage of an normal kick).   |  150 | |
| super_side_flip_kick_forward_vel       |  Forward velocity of the kick when doing super side flip (units).   |  nil | if nil, ignore this stat. |
| super_side_flip_gravity       | Gravity effect when doing super side flip (percentage). |  75 |  |
| super_side_flip_max_gravity       | Max downward velocity when applying gravity of super side flip (percentage). |  93 |  |
| super_side_flip_min_velocity       |  Minimal forward velocity of the long jump to execute super side flip (units). |  36 |  |