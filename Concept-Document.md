# Defend Your King!
Defend Your King is a game that will cross the time based puzzles of SuperHot with the gameplay of a tower defense game. Each level will have enemies charging a castle in the center of the map. If any of them reach the castle the player loses. The player will have defenses strewn about the map that they must move in perfect order to stop the enemies each level. The player will be represented by a cursor that can drag objects around the map. The cursor cannot effect enemies directly. Time is frozen while the cursor is still, however as the player moves time progresses.

![GameArt1](https://user-images.githubusercontent.com/92344302/220549251-375e7327-1180-43a5-b2ce-7eb09f63c652.png)

### Enemies
One of the mechanics is that enemies will always act the same. Different enemies may have different behaviors, but they will never stray from that behavior. If an enemy's behavior is to charge straight at the tower, then it will always charge at the tower.
Some potential enemy types are as follows:
* A basic enemy that charges in a straight line towards the castle
* An enemy that targets defenses to smash them. May potentially be tricked into smashing allies
* An enemy that is really slow but requires a bigger defense to take down.
* An enemy that will walk around defenses that are too close to it
* An enemy that runs away when hurt, returning after a short period of time on another side of the map (going clockwise)
* A boss that moves in frozen time but can't move while time progresses, forcing the player to defend in both frozen time and real time.

The castle will be a cube, and enemies will attack from one of four cardinal directions. Enemies can't attack from diagonal, they'll always attack one of the castle's sides straight on.

### Defenses
With the variety of enemies, the player will need defenses to protect their king. There are three types of defenses I had in mind.
* Siege Weapons that can be moved around. They fire at enemies after a certain amount of time has passed. The amount of time depends on the weapon. 

![GameArt2](https://user-images.githubusercontent.com/92344302/220549250-5ef925d1-f030-4e18-bbab-7b48ebb5167e.png)

The weapons would be the simplest type of defense. They would all have the same general mechanic of firing a shot that does X amount of damage after X amount of time has passed. The shots will always be single target. The main two weapons I had in mind was a ballista and cannon. The ballista would deal less damage but would fire faster. The cannon would be slower but deal more damage. The simplicity of the weapons will keep the game accessible, and emphasis placement and timing.

* Traps that can be used to stall enemies but cannot defeat them.

![GameArt3](https://user-images.githubusercontent.com/92344302/220549243-844d3bd7-dc6e-4a3b-89e5-537ad0b9f5f4.png)

The traps would all be one-use per level. Some ideas include:
* A spring trap that moves enemies to a different side of the map
* A net that stops an enemy in place for a short amount of time
* Honey, which makes the enemies move slower
* Fake weapons, which can distract enemies that target them

* Royal Guards that stay stationary to the castle. They defeat one enemy and disappear.

![GameArt5](https://user-images.githubusercontent.com/92344302/220699174-bc4dc81e-f61a-4051-a982-6cb1004cca1e.png)

Royal Guards will always spawn on one of four sides of the castle. There can be up to 4 guards, but some levels may have none. They will be a unique defense as they require the player to account for where enemies are attacking. For example, as demonstrated in the above illustration, if there are too many enemies for a defense to handle on one side, a trap could be used to move an enemy towards the royal guard so the defenses can handle the charge. 

### Levels
Levels will be designed to gradually teach players mechanics as they progress through the levels. Starting by teaching a mechanic by having the player use it in a controlled environment so they can get used to it. For example, if a new enemy was introduced it would be in a level that demonstrates its capabilities while being fairly easy to deal with. This allows the player to learn how it works without being directly told, and without the frustration of having to juggle an entirely new mechanic suddenly. After the tutorial it'll be implemented in later levels. 
I'm going to shoot for 15 levels, not including tutorial levels. However I would rather end up with 5 fun levels then 15 ok levels. So while I'll be shooting for a higher number, I have no problems cutting it down for time.
