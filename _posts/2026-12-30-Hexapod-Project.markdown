---
layout: post
title:  "My Hexapod Project"
date:   2026-12-30 17:30:37 -0800
categories: project post
---

# Math into Motion: Robotic Hexapod for Hazardous Environments
So, how can we design our very own robotic hexapods (6 legged robots)?

That's what I spent 2025-2026 figuring out!

Here's the story of how an idea spark led me on a year and a half long engineering journey ending at ISEF Phoenix!

<!-- ISEF pic -->

_Before we can start, we have to lay down a formal rationale: **WHY** are we doing this?_

### Rationale - The WHY

#### Why Legged Robots?
When I was younger, I loved space travel. I watched videos on anything space related: rockets, space stations, and - notably - landers like the mars rovers. I had a particular fascination with the rovers, watching Perseverance, Curiosity, and Spirit find their way on Mars. One aspect piqued my interest: why use a rigidly wheeled robot in an environment as rugged as Mars?


Formally, I wrote this down as:
> In fields such as exploration or inspection in hazardous environments, the ability to navigate terrain safely without human risk is crucial. This is often done through robotics; however, traditional systems (rovers, drones, four-legged robots) have caveats that can limit stability or traversebility.

Specifically, these caveats generally as follows:
 - Rovers -> Despite being able to carry relatively heavy loads and move fast, requires a plane of (4-6) wheels to have continuous contact with tractionable ground at all times. This would work fine in flat terrain like a Walmart parking lot, but, on a surface like Mars, that isn't guaranteed.
 - Drones -> Even though able to fly over terrain, requires a relatively dense atmosphere, is power hungry, sensitive to external influences, and struggles to carry large loads.

**Solution:** Legged robots provide the ability of discrete leg placement. We don't have to care about getting stuck on terrain changes if we can decide on specific non-linear positional placements and/or maneuver around obstacles.

From my Abstract:
> Hexapods (six-legged robots) offer superior static and active stability to other legged robots, are more able to navigate terrain inaccessible to rovers, and can sustain significantly larger payloads than drones. Hexapods can be applied in fields, such as hazardous inspections, where, while eliminating human risk, stability in a rugged environment is key.

#### Why 6 Legs?
You've probably seen robotic quadrupeds - robot dogs, or robotic bipeds - robot humans on the internet. Conversely, when thinking about the idea of legged robotics its easy to decide on a centipede, or even a spider (8 leg) design.


So what's the difference between any of these legged robots and Hexapods? Support & efficiency.

Quadrupeds (robot dogs) at stationary are decently stable. After all, 4 points of contact forms a rectangular support polygon under the robot. As long as the center of mass (which is also usually pretty elevated) is within that region, the robot should be stable. However, when that quadruped starts to move, two legs lifting off, that support polygon diminishes to a line - a tightrope balance. Thus, quadrupeds effectively lose stability during every walk cycle, and have to dedicate additional compute and movement to constant balancing. Bipeds (robot humans) are even worse on this: starting statically on the line support polygon.


Hexapods, on the other hand, are statically on a hexagon, and every movement results with a stable 3 leg support triangle staying put on the ground encompassing most of the hexapod. With the low center of gravity as a cherry on top, hexapods provide incredible stability at nearly any given moment.

<!-- Add Hexapod support triangles image -->

If legs give so much stability, why not maximize them? As leg number increases, the mobility of each is incrementally reduced. The tradeoff here is movement agility and efficiency.


Get why we need Hexapods now? That was a lot of words, lets get into the build!
### Engineering
#### Step 1: Understanding Leg Structure
Perhaps the most important part of understanding a hexapod. The leg structure dictates everything from movement style, weight distribution, to inverse kinematics and all the fun stuff too come!

<!-- Add Hexapod leg image -->

**We will think of each leg almost like it's a robotic arm acting in both its local space and the global space of the entire Hexapod.** As seen from this image, each leg has 3 main components providing 3 degrees of freedom per leg. When I refer to each leg segment it's to either its rigid section or the joint which most primarily controls it.

Moving outwards from the center:
 - The coxa is mounted to the centerpiece and controls horizontal movement. This part generally doesn't handle much torque, and is typically pretty short compared to the other segments (coxa length is largely cosmetic with some mobility influence, but its largely important that you have one at all rather than how long it is). Think of this like your hip socket.
 - The Femur is next up, and it bears the most weight out any of the joints by lifting nearly the entire leg up and down. The motor / joint here is actually ideally on the coxa rather than the femur itself (otherwise is also possible). Physically, this is an attempt to reduce the amount of weight on the actuator here, to just have to lift the entire rest of the leg without its own additional weight. This motor is the most likely to burn out. This would be your thigh (where your femur is).
 - The Tibia is the last and conventionally the longest segment. When stationary, this is the segment that is keeping the Hexapod in the air. During gaits, this segment reaches forward for the next step. This is the one component that interacts with the ground, and has an energy consumption between that of the coxa and femur. Tibia and femur segments are typically vaguely similar in length.

This is the general framework upon which we'll base our movement and hardware design considerations.

#### Step 2: Movement & Positioning
Now that we know what our legs look like, how can we control them? How do we know where and how to movement?

Hexapod movement framework secret sauce:
 - Inverse Kinematics -> position control
 - Linear Interpolation -> position support & smoothing
 - Euclidean Transformations -> Local to Global translation

*Woah woah woah- thats a lot of big words!* Lets take a step back and figure this out.

We said we'd consider each leg as its own robotic arm working within its own local coordinate system. The first thing any arm needs to be able to do is to move to a desired spot!


With a robot arm of **n** angled joints and known section lengths, if we knew the angle of each of those joints, with forward kinematics we can simply solve for the end position of the arm. Now, what if we started with a known end position the arm, the same section lengths, but unknown joint angles for this configuration? Could we try undoing the forward kinematics from an endpoint to figure out what the arm looks like? Thats what inverse kinematics is!


**Inverse Kinematics**
Inverse kinematics is a system or set of equations that allows you to solve for the necessary joint angles to achieve a desired target position. Notably, inverse kinematics functions within a leg's local coordinate system.


Here's how to solve inverse kinematics for a hexapod leg:
<!-- IK side and overhead pic side by side -->
 - As with any Geometry problem, we start by defining what we know. Begin by drawing lines, starting from the base of the coxa, along each segment ending at the tip of the tibia. The coxa, femur, and tibia lengths can be denoted as l, a, and b respectively.
 - Since we "know" the end position of the leg, that x, y, z "coordinate" would make sense to be at the tip of the tibia. We can draw out vertical and horizontal lines from the base to the tip and labeling them accordingly. Note from the image how the y "axis" isn't the same thing as l + d.
 - Additional lines include the horizontal distance from the femur joint to the tip (d), the direct distance from the femur to the tip (c), and the hypotenuse between x and y.
 - It is easier to start thinking of IK in 2D rather than 3D. If you're stuck, collapse the x axis, and then you can use y = r or l + h.
 - The joint angles we need to solve for are thus denoted as (phi) ϕ1, ϕ2, ϕ3 (coxa, femur, tibia). Note their individual spans / what axes they're touching, this is due to how the joints are positioned and how the servos process their angles.
 - We will be using trigonometry to solve these angles, thats why we need to split ϕ2 into (alpha) α and (beta) β and add supplementary angle (omega) ω to ϕ3.
 - Now its trig time! Use inverse tangent to solve ϕ1. For ϕ2, use inverse tangent again to solve for α, use and solve the law of cosines for β. Finally, solving the law of cosines gets you ω. Since it's supplementary to ϕ3, 180 - ω does the job.

<!-- IK formulae pic -->

**Linear Interpolation**

Linear interpolation is a technique that arises when we try to use our shiny new inverse kinematics. 


How would you have inverse kinematics move along a straight line? Define endpoints A and B along the line and move from one to another. However, in practice, each motor displaces a different amount and takes a different amount of time to reach a new target. This results in an often nonlinear, curving motion. This is undesirable, especially when you need to be able to support weight throughout long pushing walk-cycles. By only moving to critical points in the walk cycle, only those points are precisely met, nothing else.


The solution? If the targets are the only precise points, simply make every point a target point.


Linear interpolation is used to split the job of moving between two points into many intermediary points in a straight line. In code, we use the `lerp(a, b, t)` function and slowly increase t from 0 - 1 to find points in between a and b.


**Euclidean Transformations**
The final step in the process: once we have a way of precisely moving each leg in its local space, we need to find a way turn global commands into ones that each leg can understand in its own space. 

<!-- Each leg's local space pic -->

Each leg on a hexapod is offset by 60 degrees (approximately, depending on design), so trying to map coordinates between different angled planes is very difficult, especially if you try to brute force or hardcode a transition. This step took me perhaps the longest to figure out because it is a problem specific to hexapod, not arms, so there wasn't much publicly available to base off of.

Therefore, it helps to consider target coordinates instead as 3D vectors in standard position (stemming from the base of each leg). Starting with a 3D motion vector global coordinates, firstly subtracting by the a vector of distance from the center to the base of each leg (105mm in my example), before rotating that vector by the negative degree that the base of the leg is positioned at. Note that each positioning angle is measured starting counterclockwise from the y axis.

`return Vector3(x, y, z).operator-(Vector3(0, 105, 0).rotate(globalLegPlacementDegrees[leg], Vector2(0, 0))).rotate(-globalLegPlacementDegrees[leg], Vector2(0, 0));`

#### Step 3: Electronics
#### Step 4: Controller
#### Step 5: Miscellaneous Must-Knows!




