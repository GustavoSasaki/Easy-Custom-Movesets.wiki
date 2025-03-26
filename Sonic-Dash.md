# Sonic Dash
Run with high speed, knocking enemies if in contact and even walking above lava and water. You can enter in dash state using charge dash or the drop dash.

| Name | Explanation | Default Value |
| :------------------------------- | :---------------------------------------------------------- | :------------: |
| **sonic_dash_slowdown** | How much speed the character looses when dashing (units). | 0.5 | 
| sonic_dash_slowdown_water      |  How much speed the character looses when dashing while above water (units).  |  0.5 |
| sonic_dash_slowdown_lava      |  How much speed the character looses when dashing while above lava (units).   |  1.75 |
| sonic_dash_angle_speed      |  How much control of the angle the character has when dashing (percentage).  |  75 |

# Charge Dash
While not moving, press B + Z to start charging, release the button to start the dash.

![char_dash](https://github.com/user-attachments/assets/5e14c11c-405f-4a29-80f2-b64d03730adf)


| Name | Explanation | Default Value |
| :------------------------------- | :---------------------------------------------------------- | :------------: |
| **sonic_charge_dash_on** | Enables the character to perform the charge dash. | false | 
| sonic_charge_dash_max_vel      |  How much speed the character can store while charging.  |  130 |


# Drop Dash
While in the air, press B. You will quickly go to the ground and start charging for an sonic dash.

![drop_dash2](https://github.com/user-attachments/assets/67791b84-a07b-47ee-8d69-92ae821698e6)




    cs.drop_dash_on = getNotNil(cs.drop_dash_on, "boolean", false)
    cs.drop_dash_charge_vel = getNumberNotNil(cs.drop_dash_charge_vel, 90)
    cs.drop_dash_gravity = getNumberNotNil(cs.drop_dash_gravity, 90)

| Name | Explanation | Default Value |
| :------------------------------- | :---------------------------------------------------------- | :------------: |
| **drop_dash_on** | Enables the character to perform the drop dash. | false | 
| drop_dash_charge_vel      |  The initial velocity stored when charging a drop dash (units).  |  90 |
| drop_dash_gravity      |  	The downward velocity applied when descending to the ground from a drop dash (units).  |  90 |
