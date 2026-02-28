# SteeringBehaviorsExamples_GiovanniTuzzio
------------------------------------------
MY CHANGES
------------------------------------------
Added Three behaviors to the player ball
1. EvadeBehavior : allows the player ball to avoid the ball that is currently "it"
2. SeparationBehavior : allows the player ball to separate itself from the cluster of red balls, which keeps it from getting stuck in a group which allows it to better avoid the "it" ball.
3. WanderBehavior : minimizes unnecessary movements while the player ball is "it". This is so the player ball doesn't do anything unnecessary while "it", like accidentally avoiding tagging the red balls and not scoring points
Also added a folder labeled "VideoDemonstration" that includes a demonstration video where I show my changes and explain what they do.

-----------------------------------------
WHAT I LEARNED
-----------------------------------------
I learned how steering behaviors can influence AI-behavior and movement. I also spent some time tuning the different parameters in the steering behaviors so I could maximize the time the player ball avoids being "it", which helped me understand how each steering behavior was influencing the player ball. This was also my first time using Unity, so I also just learned some general things while I was working on this assignment.
