#Movement

The movement of this game will use the WASD and a mouse control scheme like many other FPS nowadays. The WASD is the direction of movement either FORWARD, BACKWARD, STRAFE LEFT, STRAFE RIGHT. The mouse movement control the camera PITCH and the body YAW. And that wraps out the basic movement.

#Shoot

You click LEFT MOUSE BUTTON and you'll shoot stuff out of your gun. That's it, nothing complicated.

#Interact

You will press the RIGHT MOUSE BUTTON to interact with environment. Like a switches and picking up weapons.

#Weapons

Now for the more complicated stuff. The Weapon and Guns in this game can be use both by player and enemy if they equip it. The Script for the actual Shooting itself are held by each guns and are only activate when player or enemy equip said gun. Player are limited to 2 weapon each much like HALO CE. Enemy will drop gun upon death and player can pickup the gun or switch with currently equipped ones and if it is of the same type, player will only pick up ammo.

The script for the gun will only expose TWO main function. The first one is a BOOL is_equip to check if the gun is currently being use by the player, input() function if the user is a player and shoot() function. The shoot() function when called will release PROJECTILES while considering the COOLDOWN for each shot which can be tune independently for each gun and saved as prefab. 

#Projectiles

The projectile in this game are physic based. When player use a weapon, the weapon will spawn an instance of projectile and when the projectile hits an enemy or player, it will apply damage and disappear into the thin air. If it hits a wall or something else it will leave decals bullet mark. The damage dealt by each projectile are carried around in the projectile's script. Since it work like that, the user who use the gun will sustain damage if it was hit by the projectile it release thus adding a little bit of realism to the game. The projectile's script also define the projectile behavior.

#MISC

Other less important features that will be added during development.