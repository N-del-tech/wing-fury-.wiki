# Game introduction 
**Storyline:**

Havok is a furious bird who lives in a joy-filled kingdom high in the clouds. Unlike the others who matured into be masters in graceful gliding and flight coordination. Havok was always too fast, too chaotic, and often crashed into everything. Infuriated with his inability and the constant name-calling from the fellow birds, he chose to live a life of isolation. 

One day however, the peace in the bird kingdom was disrupted by a gang of sky thieves called the Hurricane Hawks. They stole the flock's most precious treasure: The Golden Egg, a magical relic said to hold the secret of eternal flight. But with this stolen and hidden in the skies, mayhem broke loose and the flock's ability to fly skillfully began to falter.

Havok saw this as his opportunity to finally prove himself, his unique flying technique made him the only bird suitable to navigate the unpredictable skies full of traps set by the Hurricane Hawks. So with determination, Havok sets of for a sky adventure to retrieve The kingdom's prized treasure and to show everyone that even the most unpredictable can become a hero.

**Game objective:**

To complete the game, the player must navigate the bird through various pole obstacles with the spacebar while maintaining it's energy, collecting egg shards, and avoiding traps. The bird should collect all egg shards scattered around the sky to finally steal back The Golden Egg from the Hurricane Hawks before the timer runs out.

# Concept ideas
**Angry birds:**
* In angry birds they have eggs stolen by pigs, a group of flightless birds try to retrieve them back from their opposition in a ground battle by using their individual powers for advantage. 
* In Wing Fury, our main character Havok has a flighted journey through the sky to retrieve The Kingdom's Golden Egg from The Hurricane Hawks (another bird species).

**Flappy bird:** 
* In flappy bird, the game is endlessly running to see how far the bird can travel without hitting any green pipes. 
* We wanted to make this the base of our game except with the altered objective that once all the missing pieces of The Golden Egg is collected, the player wins and the game is over.

**Bird inspiration:**
* Havok (main character) is influenced by Red from angry birds but instead of having a short temper and being flightless, Havok can fly and his fury comes from being misunderstood and mistreated.

# Requirements
**Character attributes:**
* Energy: the bird uses energy for flap strength, during gameplay the energy will gradually deplete. However, it will increase if energy food is eaten (the energy bar indicates how much energy is left).

* Hearts (health bar): the bird has six hearts in total, the health indicator will be at the top left of the screen.

**Collectibles:**
* Egg shards: the bird has to collect a total of 10 Eggs shards to steal back the golden egg and win the game, a score will be shown on the screen for the player to see how many shards have been collected (a winning title screen will be shown when this is completed). 

* Energy food: The energy food randomly spawns through poles for the bird to use during the gameplay to sustain it's health.
 
**Opposition:**

* Timer: this is a countdown to how many seconds is left until the game starts over.

* Moving Poles: once bumped into, the bird will lose 2 hearts.

* Rain: heavy rain will increase the gravity scale of the bird to mimic heavy feathers.

# Features 

* Egg shard counter: this will help the player in knowing how many eggs they have yet to collect.

* Health bar: to indicate how many hearts the bird has left.

* Energy bar: to indicate how much energy the bird has left.

* Moving poles: this will be an obstacle for the bird.

# Level design ideas

* Due to the influence of the Hurricane Hawks, we wanted the level design to be dark and moody to represent stormy weather. The background is a thunderstorm sky, the poles are dark green to compliment the dimness the sky brings. We wanted to make the bird purple to connotate the emotion fury.
We also wanted the level design to be simple in respect to the game flappy bird, as it was our base game inspiration.

**Level design development**

* **First design** 

![image](https://github.com/user-attachments/assets/85072a15-74d6-47de-bf8e-70f87fb3d765)

* **Second design**

![image](https://github.com/user-attachments/assets/4fd459e1-32c0-47aa-bfe9-b940540c2fd1)



# Testing 

**Poles Testing (spawn points, movement etc.)**

Pole prefab spawn point positioning:
![Screenshot 2024-12-12 174652](https://github.com/user-attachments/assets/ce8052c9-17fa-4d12-b22c-7651a4370bde)
![Screenshot 2024-12-13 012523](https://github.com/user-attachments/assets/d3823711-19b7-4043-ae2f-237bc874a3e9)

Testing out the spawn rate and speed:
![Screenshot 2024-12-13 020906](https://github.com/user-attachments/assets/96b0fb65-60f4-4786-ba12-72428f858bba)

Positioning the spawn point to the right of the screen so they don't spawn in the middle of the screen when the game starts
![Screenshot 2024-12-13 021934](https://github.com/user-attachments/assets/2020e69e-838b-4e0f-b8be-190f54ae7d2a)

Using the bird as a anchor to find the right positioning values to use for the poles to be destroyed after leaving the screen:
![Screenshot 2024-12-13 024659](https://github.com/user-attachments/assets/576e9e59-6263-487e-a624-63aa89c0d1bb)

Official dead zone spot for the poles:
![Screenshot 2024-12-13 025604](https://github.com/user-attachments/assets/b0e0938f-6456-4c9a-8374-abfdb57c0d44)

Spawn point issues of energy food:
![Screenshot 2024-12-12 183407](https://github.com/user-attachments/assets/e4508027-deca-4649-9225-8417bcbe4fa8)
![Screenshot 2024-12-12 194445](https://github.com/user-attachments/assets/e928856c-3762-4cf8-b2fd-59b2458d036f)

Testing out the positioning of the health indicator:
![Screenshot 2024-12-13 041145](https://github.com/user-attachments/assets/5a017e0f-0b4d-4c25-8d67-c800acf65749)
![Screenshot 2024-12-13 042322](https://github.com/user-attachments/assets/97dc7213-1e9b-4af5-864f-20981913e688)

Testing how to hide the hearts as the bird bumps into poles:
![Screenshot 2024-12-13 043331](https://github.com/user-attachments/assets/a3a40977-8ade-4916-b5f0-0ab8164dbedc)

Implementing the timer:
![Screenshot 2024-12-13 045610](https://github.com/user-attachments/assets/5c7d5c75-ea5f-44d7-9da7-14f7d0a98373)
![Screenshot 2024-12-13 045744](https://github.com/user-attachments/assets/d51537f0-8efd-48ba-992f-7806800b8613)

First implementation of the egg shards:
![Screenshot 2024-12-13 051355](https://github.com/user-attachments/assets/d6447fe5-e143-44f6-b16c-b9ecb05cbd6c)

Slight malfunction after attempting to match the egg shard's spawn point with the poles:
![Screenshot 2024-12-13 055807](https://github.com/user-attachments/assets/1af011a0-5000-4617-bf76-08bbcedc1033)

Setting a more precise spawn point for the shards:
![Screenshot 2024-12-13 062922](https://github.com/user-attachments/assets/ee4095d3-beaf-4e43-971c-a758dfdc8d4d)

After reaching a suitable spawn point position, this is how it looks:
![Screenshot 2024-12-13 063418](https://github.com/user-attachments/assets/fca1e91c-af45-4aa8-8192-e03dfc6bf7dd)

Setting the position for the egg shard counter:
![Screenshot 2024-12-13 101023](https://github.com/user-attachments/assets/85a707b5-b940-4d11-bc4b-8ecc6cc0aae5)
![Screenshot 2024-12-13 104631](https://github.com/user-attachments/assets/36d9a642-81f9-4508-8be8-aab863a2e43e)

Figuring out the right game over text format and positioning:
![Screenshot 2024-12-09 181852](https://github.com/user-attachments/assets/4bc290eb-0fb5-4093-96f1-4cdac06807ab)


# Requirements/features Evaluation

**Requirements and features evaluation:**

*Rain*

Due to the struggles of implementing heavy rain into the game with it's effects, it will no longer part of the submitted outcome. The rain was to be a determiner of the bird's gravity during it's raining intervals. The idea was for the rain to mimic how real birds get effected with thundery storms as they fly (heavier wings, more energy being used). 

*Energy food*

Energy food is also no longer part of the submitted outcome, there were a few coding issues such as the position of spawn and the interaction with the bird collider, we found that no matter how much the bird would collect the food, the energy bar did not come into affect even though as we tweaked the script as much as we could (it would not increase when it came into contact with the bird). 

*Energy bar*

The energy bar however, did work and it would decrease during game play (mimicking the way birds use lots of energy to fly high speeds) but because the energy food would not interact with the bar and it increase the energy levels, we thought best to pivot and use a game timer instead as an opposition attribute.

*Health indicator*

The health indicator has been implemented successfully at the top left corner of the screen, each time the bird collides with the moving poles it loses health. The lost hearts disappear completely each time the bird interacts with the pole, indicating that damage has been taken. If all six hearts are lost, the game will start again and the health will regenerate to its full maximum.

*Egg shards and Egg shard counter*

Implementing the egg shards has not been too entirely successful, though the bird is able to collect the shards and they be removed of the screen. The egg shard counter seems to be having difficulty interacting with the screen and indicating how many shards the player has left to collect. However, the game should stop when the player manages to collect ten shards in the given time limit. 

*Game over screen*

Due to the system crashing in the last bits of development, the visible game over screen will no longer be in the final outcome with the interactable button as it was before. Instead whenever the bird dies or the timer runs out, that's when the game will restart and reset all attributes.

*Game timer*

We have added a time limit to the game for difficulty purposes. This timer is set in the left hand corner of the screen under the health indicator. It counts down from 60 seconds for the player to collect as many egg shards as possible and beat the timer. If the player does not collect the maximum egg shards needed to win the game, the game restarts.


*moving poles*

Implementing the poles was successful, after making the top and bottom poles a prefab it was not too hard to create a spawn point and a separate script for them to move from the right of the screen to the left. There were multiple testing's to find the right spawn rate and speed to suit the bird's gravity scale and flap strength. Adding colliders to the poles to damage the bird's health to quite some time due to coding issues, but it has made it into the submitted outcome.

*Sprite designs*

All sprite designs were quite quick to make, using Pixilart we were able to create our own sprites and bring our vision for the visuals of the game to life in the best way. 


**Progress evaluation:**

*Current game status*

In the submitted product, it's clear to see that not all features we have planned has been implemented due to coding issues and such. However, the most important requirements for the game objective to be true have fortunately been included. 
