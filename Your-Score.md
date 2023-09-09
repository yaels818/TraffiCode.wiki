# Score file

Once you finish level 10, an HTML score file - tracking your time, your traffic violations and your achievements throughout the entire game - will be generated.

Your score file should look something like this:

![image](https://github.com/yaels818/TraffiCode/assets/99403939/b39417c6-8ef3-40f5-aea5-5de3c584a9ca)

---
## Where can I find it?
You can find all your score files inside the ```TraffiCode\player scores``` folder.

You can open the score file using any web browser. 
The ```style.css``` file makes sure your score pages look amazing whenever you do!

---
## How do I read it?

**For each level you have:** 

---
* the total time it took you to complete from start to finish (in seconds).
* how many pedestrians and other cars you hit (accumulates over levels).
---
how much time you spent (in milliseconds):

* driving over sidewalk borders and driving over solid lanes.
* driving against traffic.
* touching roundabout and parking lot walls.
---

* how much time you managed to use either of the blinkers correctly** (in milliseconds).
* how many parking spots did you manage to park in accurately**.
* how many times did you use the wipers and lights buttons correctly**.

** Correctly = refers to the bonus points requirements. See more [here](https://github.com/yaels818/TraffiCode/wiki/How-to-play#dashboard-buttons)

---
## What is this total score?

The algorithm for the final score calculation goes like this:

```
1.	initialize the final score to be 100 points

2.	deduct 10 points for every pedestrian hit
3.	deduct 5 points for every car hit

4.	deduct (1% * total time the player drove over sidewalk) points
5.	deduct (1% * total time the player drove over solid lanes) points
6.	deduct (1% * total time the player drove against traffic) points

7.	deduct (0.1% * total time the player touched roundabout boundaries) points
8.	deduct (0.1% * total time the player touched parking lot boundaries) points

9.	add (total time the player had the blinkers match the turn direction / 10) * 0.5 points
10.	add 3 points for every accurate parking (within the orange rectangle, if parallel parking then it should match the road direction and tilt no more than 5 degrees, if in a parking lot then it should be in reverse and tilt no more than 5 degrees.)
11.	add 3 points for every time the user managed to turn on the wipers in the rain or the lights in the dark (for every bonus awareness point).

12.	Round up
13.	Return as final score
```

As you may have noticed, your timer scores have no impact whatsoever on your total score. <br>
I decided to value **avoid-hitting-things** over **fast-and-furious-driving** - impressive as it might be. <br>

The timer is there basically just to give you a sense of urgency, and if you take too long to finish the level, you allow the traffic to get to its maximum volume for said level. So on the one hand, you will get a better score, but on the other - the way there would be slightly more challenging :)