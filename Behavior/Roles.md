# NomadZ Roles

We have implemented 4 main roles: Keeper, Defender, Supporter and Striker. The 5 robots are assigned with one role at the beginning of the match, and it stays the same until the end. The different roles differ in the parameters values and the high-level logic, but then they use the same common skills. 

## Keeper

The keeper is tuned to be extremely defensive. It always stays/repositions inside the goal box, and positions itself between the goal center and the ball position. When the ball is detected and inside the clear area (defined parametric), the keeper will:
 * approach and kick the ball away, towards the opponents goal, if the ball is steady or slowly moving
 * performs a dive or a sit down to save the shot if the ball is quickly approaching. 
When walking, the keeper can use the skill `TravelTo` to avoid obstacles in between. 

## Defender

The defender would generally defend a predefined position, staying in an alert state. If the keeper is inactive, the defender would move closer to the goal and start defending it. Otherwise, when ball is nearby it would play it:
 * it engages the ball
 * if there are no active strikers or many opponents nearby, it dribbles towards the goal
 * if a pass is allowed, the defender would pass the ball to the best positioned supporter/striker
 * if while dribbling it exceeded the half field without any pass option, it just kicks the ball ahead and comes back

There are 2 defenders, with same functionalities but different patrol positions. Numbers assigned are 2 and 3, 2 is the most likely to defend the goal, while 3 is prioritized when needing to kick the ball away.

## Supporter

In the standard implementation it just behaves like a Striker, with different deploy and patrol positions. It is generally penalized when needing to perform an offensive task over a striker. 
We have implemented also a cooperative option to better leverage over robot detection and pass motion:
 * when the ball is in the own half-field, the supporter stays on the center line and moves aiming to provide a free pass for the defenders
 * if a defender is inactive, behaves as a defender
 * with the ball in the opponent half-field, behaves as a striker
This option has never been deployed in official matches and likely will be dismantled once the new behavior formulation will be implemented. 

## Striker

The main logic of the striker is the `OffensivePlay()`. The robot would generally wait for the ball when not assigned with it, smartly positioning itself or following the other teammate with ball control (most likely the supporter would follow the striker). When the ball is available, it would either dribble or kick according to:
 * too far from goal --> dribble
 * opponents nearby --> dribble
 * close to opponent's goal and no robots nearby --> shot

The shot is different for different conditions:
 * if far, just kick towards he center of the goal
 * if middle range, aim for free ranges accounting for all obstacles in between
 * if too close, rush inside the goal

