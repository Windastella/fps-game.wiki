#Movement

The movement of this game will use the WASD and a mouse control scheme like many other FPS nowadays. The WASD is the direction of movement either FORWARD, BACKWARD, STRAFE LEFT, STRAFE RIGHT. The mouse movement control the camera PITCH and the body YAW. And that wraps out the basic movement.

#Shoot

You click LEFT MOUSE BUTTON and you'll shoot stuff out of your gun. That's it, nothing complicated.

#Interact

You will press the RIGHT MOUSE BUTTON to interact with environment. Like a switches and picking up weapons.

#Weapons

Now for the more complicated stuff. The Weapon and Guns in this game can be use both by player and enemy if they equip it. The Script for the actual Shooting itself are held by each guns and are only activate when player or enemy equip said gun. Player are limited to 2 weapon each much like HALO CE. Enemy will drop gun upon death and player can pickup the gun or switch with currently equipped ones and if it is of the same type, player will only pick up ammo.

The script for the gun will only expose TWO main function. The first one is a BOOL is_equip to check if the gun is currently being use by the player, input() function if the user is a player and shoot() function. The shoot() function when called will release PROJECTILES while considering the COOLDOWN for each shot which can be tune independently for each gun and saved as prefab. 

Here is confirmed list of available weapon:  

1.Pistol  
The balance base weapon.  

2.Rifle  
A long range weapon with high damage but a long cooldown and reload time.    

3.Minigun  
A mid range weapon with low damage but short cooldown and no reload time.  

4.Grenade Launcher  
Fire a slow projectile that will bounce and explode in-time or when hit. Effect the user as well.  

5.Rocket Launcher  
Fire a slightly faster projectile in an arc and will explode on contact.  

6.Crossbow  
A mid range, insta-kill weapon with low ammo capacity, long cooldown/reload time. The projectile also cause the target to be ragdolled(will try that) back or stuck to wall if near one.  

7.Chainsaw  
A melee weapon with DPS(Damage per Second) damage.  

8.Katana  
A strong melee weapon with range slightly farther than the Chainsaw.  

#Projectiles

There will be two type of projectile for this game based on two kind of principle. The hitscan and the projectile model/physic base.

The hitscan basically a type of damage calculation done by raycasting the place a should be real-bullet will hit and skip the bullet part and go on with the damage. This kind of weapon does not require the need to spawn any bullet mesh and require the least calculation. So this will simply mean, aim the weapon, pull the trigger, check if hit target with raycasting, do some projectile particle effect, and damage will be calculated. The easy way to do this in Godot is by attaching a Raycast node to the tip and extend it to the max range of the Weapon.The damage script for this kind of weapon are handled by the Gun. This method will be use in the Pistol, Minigun, and Rifle.

The projectile mesh method are affected by physic. When player use a weapon, the weapon will spawn an instance of projectile and when the projectile hits an enemy or player, it will apply the damage and disappear into the thin air. If it hits a wall or something else it will leave decals bullet mark. The damage dealt by each projectile are carried around in the projectile's script. Since it work like that, the user who use the gun will sustain damage if it was hit by the projectile it release thus adding a little bit of realism to the game. The projectile's script also define the projectile behavior. This method will be use in the Grenade Launcher, Rocket Launcher, Plasma Cannon and CrossBow.

The melee weapon are basically the same as explanation based on projectile mesh except the hit detection are handled by the Weapon. The melee present in this game is the Chainsaw and Katana.

#MISC

Other less important features that will be added during development.