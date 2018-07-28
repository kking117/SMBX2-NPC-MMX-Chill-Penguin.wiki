Chill Penguin's code has many parameters that can be edited easily.

To start modifying its parameters on a level basis, open your level's folder and open your lunadll.lua file in your preferred text editor. (if you don't have one make one).

Now type in:
chillpenguin.GRAVITY = 0.5;

Now when you open up that level all Chill Penguins will fall much slower and will cover a large distance when jumping.

# Identifiers/ Attack Pattern Parameters
Parameter | Comment/Function
------------ | -------------
chillpenguin.PENGID | All npcs with this ID will use Chill Penguin's ai code.
chillpenguin.ICEBALLID | All npcs with this ID will use the Ice Ball ai code, Chill Penguin will also spit this npc out when using its ice ball attack.
chillpenguin.STATUEID | All npcs with this ID will use the Ice Statue ai code, Chill Penguin will also spawn this npc when using its ice breath attack.
chillpenguin.PULLYID | The background object id that Chill Penguin recognizes as a pully.
chillpenguin.WIDTH | Chill Penguin's physics width.
chillpenguin.HEIGHT | Chill Penguin's physics height.
chillpenguin.GRAVITY | Chill Penguin's gravity.
chillpenguin.GRAVITYW | Same as above but in water.
chillpenguin.FRICTION | Chill Penguin's friction on ground.
chillpenguin.FRICTIONWATER | Chill Penguin's friction on the ground in water.
chillpenguin.FRICTIONAIR | Chill Penguin's friction when airborne.
chillpenguin.FRICTIONWATERAIR | Chill Penguin's friction when airborne in water.
chillpenguin.FRICTIONSLIDE | Chill Penguin's friction when using its sliding attack on the ground.
chillpenguin.FRICTIONSLIDEWATER | Chill Penguin's friction when using its sliding attack on the ground in water.
chillpenguin.HURTRNDDIR | When set to 1 it makes Chill Penguin get knocked in a random direction when flinching instead of the opposite direction its facing.
chillpenguin.ATTACKRATIO | Controls the ratio of attacks Chill Penguin uses
chillpenguin.JUMPHEIGHT | Chill Penguin's jump height when using its leap attack.
chillpenguin.JUMPHEIGHTW | Same as above but in water.
chillpenguin.JUMPDISTMULT | Controls how far Chill Penguin goes relative to where it's trying to land when jumping.
chillpenguin.JUMPDISTMULTW | Same as above but in water.
chillpenguin.JUMPSEARCHDIST | How far forward Chill Penguin will search for a player to land on when jumping.
chillpenguin.SLIDESPEED | Speed that Chill Penguin starts at when using its slide attack.
chillpenguin.SLIDESPEEDW | Same as above but in water.
chillpenguin.SLIDESTOP | When Chill Penguin's speed reaches this low it'll stop using its slide attack.
chillpenguin.SLIDESTOPW | Same as above but in water.
chillpenguin.SLIDEBREAKER | List of blocks Chill Penguin can break when using its slide attack.
chillpenguin.ICEBALL | The range of ice balls Chill Penguin shoots before ending its attack.
chillpenguin.ICEBALLSPDX | The speed of the ice balls Chill Penguin shoots.
chillpenguin.ICEBALLSPDFLOORX | The speed of the ice balls Chill Penguin shoots that go across the ground.
chillpenguin.ICEBALLWATERXMULT | Speed multiplier for ice balls when in water.
chillpenguin.BLIZPOW | The blizzard's push strength.
chillpenguin.BLIZDUR | How long the blizzard lasts for.
chillpenguin.PULLSEARCHDISTY | How high up Chill Penguin will search for a pully to grab.
chillpenguin.PULLSEARCHDISTYW | Same as above but in water.
chillpenguin.PULLYDUR | How long Chill Penguin holds the pully before dropping down.
chillpenguin.ICEBREATHDUR | How long Chill Penguin uses its ice breath attack.
chillpenguin.STATUEMAXHP | How many hits it takes for the ice statue to break.
chillpenguin.STATUEWATERXMULT | Speed multiplier for the ice statue in water.
chillpenguin.FROZENDUR | If Chill Penguin is frozen this is how long until it breaks out.
chillpenguin.USEHEALTHBAR | Determines if the health bar graphic should be displayed or not.
chillpenguin.DESPAWN | Determines if Chill Penguins can despawn when off screen.

# Damage and Health
Parameter | Comment/Function
------------ | -------------
chillpenguin.MAXHP | Chill Penguin's maximum health.
chillpenguin.IFRAMES | How long Chill Penguin is invincible to damage after being hurt.
chillpenguin.AIRIFRAMES | When enabled Chill Penguin will be invincible until landing on the ground after flinching.
chillpenguin.DMG_STOMP | Damage taken when stomped on.
chillpenguin.DMG_BUMP | Damage taken when hit underneath by a block.
chillpenguin.DMG_PROJ | Damage taken when hit by a projectile.
chillpenguin.DMG_SELF | Damage taken when this npc is thrown into another.
chillpenguin.DMG_LAVA | Damage taken when this npc touches lava.
chillpenguin.DMG_TAIL | Damage taken when hit by a tanooki tail.
chillpenguin.DMG_SPIN | Damage taken when hit by a spin jump.
chillpenguin.DMG_SWORD | Damage taken by Link's sword and sword beams.
chillpenguin.FLINCHDMG | If Chill Penguin takes this amount or more damage in a single hit it'll flinch and take knockback.

# Animation and Frames
Parameter | Comment/Function
------------ | -------------
chillpenguin.IDLESPD | Delay between each frame in Chill Penguin's idle animation
chillpenguin.FALLFRAME | The frame used when falling, the frame after it is used when facing right.
chillpenguin.RISEFRAME | The frame used when ascending, the frame after is used when facing right.
chillpenguin.HURTFRAME | The frame used when hurt or being held by the player, the frame after is used when facing right.
chillpenguin.JUMPFRAME | The two frames used when jumping, use four frames in total when including facing right frames.
chillpenguin.PREFRAME | The two frames used when telegraphing many other attacks, uses four in total when including facing right frames.
chillpenguin.SLIDEFRAME | Frames used when slding, the first frame is for when airborne the second when on the ground uses four in total when including facing right frames.
chillpenguin.SPITFRAME | Frames used during ice ball spit and ice breath attacks, uses two frames, four if when including facing right frames.
chillpenguin.PULLYFRAME | The frame used when holding the pully, the frame after is used when facing right.
chillpenguin.PULLYOFFSET | Offsets the pully holding frame.