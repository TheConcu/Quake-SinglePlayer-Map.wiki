# Metrics
How many Quake units for your narrowest path you want to use?

* 64 units

How wide are standard doorways?

* 96 units wide

What is the height and width of standard cover?

* 64 units high and 32 units wide

How tall is a standard jump up?

* 32 units

How tall is your stair step height? The player should be able to run up it and it should look correct.

* Each step is 8 units high

How tall are ceilings in a basic hallway / room?

* 400 units high

How tall are ceilings in a confined hallway / small room?

* 208 units high

How long is a short hallway / small room?

* 960 units long

How long is a long hallway / big room?

* 1824 units long

# Enemy Test Metrics

## Swarmer Enemy
Rottweiler

![](https://static.wikia.nocookie.net/quake/images/4/41/Rottweiler_leap.jpg/revision/latest/scale-to-width-down/345?cb=20131113032706)
* 64 x 64 x 64 volume
* Tends to get stuck in ground if spawn on it.
* Has a lunge
* Health points - 25 
* Attack damage ~ 20
* Needs 64 unit path in order to run through normally

## Melee Enemy
Knight 

![](https://static.wikia.nocookie.net/quake/images/3/32/Knight_swing.jpg/revision/latest/scale-to-width-down/797?cb=20131112223955)
* 32 x 32 x 64 volume
* Health points - 75
* Attack damage ~ 30
* In swing does continuous damage
* Able to move in tight areas 

## Ranged Enemy
Enforcer

![](https://static.wikia.nocookie.net/quake/images/d/dd/Enforcer_fire2.jpg/revision/latest/scale-to-width-down/569?cb=20131113092842)
* 32 x 32 x 64 volume
* Health points - 80
* Attack damage ~ 15
* Needs to move in range of the player to attack, chases after player
* Fires 2 shots per burst
* Can still shoot if can't get close to player

## Heavy Enemy
Death Knight

![](https://static.wikia.nocookie.net/quake/images/a/aa/Death_Knight_fire.jpg/revision/latest/scale-to-width-down/704?cb=20131112230503)
* 32 x 32 64 volume
* Health points - 250
* Attack damage ~ 20
* Has 2 different attacks, ranged and melee
* Does attacks based on range to player
* Chases player to get in close
