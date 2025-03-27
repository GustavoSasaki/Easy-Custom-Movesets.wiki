## In-Air Jumps
Allows the character to perform additional jumps while airborne.

![in_air_jump](https://github.com/user-attachments/assets/1c53723c-df77-41aa-ad05-5e6b4073b6d5)

Name | Explanation | Default Value | Notes
-- | -- | -- | --
in_air_jump | Defines how many extra jumps the character can perform in the air. | 0 | —
in_air_jump_strength | Jump strength for in-air jumps (in units). | 42 | You can also pass an array to set different values for each jump. Example: {30,20,10} makes the first jump 30, the second 20, and the third 10.
in_air_jump_forward_vel | Sets the forward speed when performing an in-air jump (in units). | 0 | —
in_air_jump_animations | Animation played during in-air jumps (CharacterAnimID). | CHAR_ANIM_DOUBLE_JUMP_RISE | Documentation. You can also pass an array.
in_air_jump_sound | Sound effect played during in-air jumps (CharacterSound). | CHAR_SOUND_HOOHOO | Documentation. You can also pass an array.
in_air_jump_forward_vel_multiplier | Percentage of forward velocity retained during in-air jumps. | 25 | You can also pass an array.
in_air_jump_forward_vel_slowdown | Percentage of forward velocity lost after each in-air jump. | 20 | You can also pass an array.

