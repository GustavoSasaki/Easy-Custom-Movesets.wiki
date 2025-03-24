## Ground Movement Modifiers

Name | Explanation | Default Value | Observation
-- | -- | -- | --
walking_speed | Adjusts how much faster the character can walk (percentage). | 100 | —
hold_walking_speed | Adjusts walking speed while holding something (percentage). | walking_speed (100) | —
crawling_speed | Adjusts crawling speed (percentage). | walking_speed (100) | —
grounded_slowing_speed | Adjusts movement speed when decelerating on the ground (percentage). | 100 | The higher the value, the more slippery the character feels. However, forward velocity always resets to zero when landing from a jump, making this effect less noticeable.

## Air/Water Movement Modifiers

Name | Explanation | Default Value | Observation
-- | -- | -- | --
in_air_speed | Adjusts how much faster the character can move horizontally in the air (percentage). | 100 | —
airborne_deceleration_speed | Adjusts how quickly the character slows down in the air (percentage). | 100 | The velocity change is minimal.
swimming_speed | Adjusts how much faster the character can swim (percentage). | 100 | —

## Gravity &amp; Resistance

Name | Explanation | Default Value | Observation
-- | -- | -- | --
gravity | Controls how much gravity affects the character (percentage). | 100 | Affects all physics calculations related to falling.
fall_gravity | Controls the gravity effect when falling (Y velocity < 0) (percentage). | gravity (100) | Used specifically when the character is descending.
knockback_resistance | Reduces the amount of knockback received (percentage). | 100 | —


