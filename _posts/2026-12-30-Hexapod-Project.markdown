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

*this post is organized into the following sections:*

***Rationale - The WHY***
 - *Why Legged Robots?*
 - *Why 6 Legs?*

***Engineering***
 - *Step 1: Understanding Leg Structure*
 - *Step 2: Movement & Positioning*
 - *Step 3: Electronics*
 - *Step 4: Miscellaneous Must-Knows!*

***About My Project***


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
 - Since we "know" the end position of the leg, that x, y, z "coordinate" would make sense to be at the tip of the tibia. We can draw out vertical and horizontal lines from the base to the tip and labeling them accordingly. *Note* from the image how the y "axis" isn't the same thing as l + d.
 - Additional lines include the horizontal distance from the femur joint to the tip (d), the direct distance from the femur to the tip (c), and the hypotenuse between x and y.
 - It is easier to start thinking of IK in 2D rather than 3D. If you're stuck, collapse the x axis, and then you can use y = r or l + h.
 - The joint angles we need to solve for are thus denoted as (phi) ϕ1, ϕ2, ϕ3 (coxa, femur, tibia). *Note* their individual spans / what axes they're touching, this is due to how the joints are positioned and how the servos process their angles.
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

Therefore, it helps to consider target coordinates instead as 3D vectors in standard position (stemming from the base of each leg). Starting with a 3D motion vector global coordinates, firstly subtracting by the a vector of distance from the center to the base of each leg (105mm in my example), before rotating that vector by the negative degree that the base of the leg is positioned at. *Note* that each positioning angle is measured starting counterclockwise from the y axis.

How this is defined in my code:
`return Vector3(x, y, z).operator-(Vector3(0, 105, 0).rotate(globalLegPlacementDegrees[leg], Vector2(0, 0))).rotate(-globalLegPlacementDegrees[leg], Vector2(0, 0));`


**Gait**
Putting together our movement techniques, we can finally form gait - or how the hexapod walks. 
In my code, for a leg **n** and a cycle point (float) t, I set up control of legs like this:
```
moveToPos(n, getSingleLegGaitPoint(n, t));
```

Now, what type of movement do we actually need for gaits?
 - Lift Phase -> When a leg lifts off the ground, no longer supporting the robot, and moving to reach for a new position. On the front facing legs, this occurs when the leg is closed and closest to the body. For the back and middle legs, this is when the legs are outstretched backwards.
 - Reach Phase -> Once in the air, a leg needs to move towards its new position in time for the next support frame. In the front, this is when the legs are reaching forward for more ground. In the back, this is when the legs are coming back to the center to begin pushing again. In code, reach and lift are the same phase, interpolating a sine function from 0-π for positions (some people use bezier curves) positions.
 - Push/pull Phase -> The "straight line" section. This phase is in touch with the ground and its duration is largely determined by a desired **push fraction* (the percentage of time the leg spends on the ground) rather than the physical length of the movement. As the name suggests, the back legs are the ones pushing out/backwards, and the front legs are pulling in.

<!-- Push reach pic -->

An advantage of the system outlined in the sections above (IK, Lerp, Euclid transform) is that it provides us the ability to enable these phases simultaneously across several legs and actually have locomotion! With linear interpolation, you gain the crucial ability to constantly update the leg positions for complex motions rather than being locked in to general motions. With the traditional servo library commands, you can only either set targets for all servos simultaneously or sequentially, but you have to allow for the movements to complete and lack the ability to operate motors "during" another's movement. Critically, instead of moving any leg at once, or all legs to a general motion, you set each one on its own cycle, and update the complete set incrementally, giving you total control.

With Hexapods there's 3 main styles of gaits:
- Tripod gait -> most widely used and with good reason. Two alternating sets of 3 legs, one moving over another. This provides the traditional "spider-like" look, and has the fastest overall movement speed of the 3 gaits. Quite simple to code two, have each leg in a set move at the same time, and the two sets to alternate in pushing and reaching. *Note* that in use, this gait has an interesting "lock step march" feeling to it due to the routine rhythm of the two sets of legs.

   Code for a Tripod gait looks like this:
   ```
   moveToPos(0, getSingleLegGaitPoint(0, 0.0));
   moveToPos(1, getSingleLegGaitPoint(1, 0.5));
   moveToPos(2, getSingleLegGaitPoint(2, 0.0));
   moveToPos(3, getSingleLegGaitPoint(3, 0.5));
   moveToPos(4, getSingleLegGaitPoint(4, 0.0));
   moveToPos(5, getSingleLegGaitPoint(5, 0.5));
   ```

- Ripple gait -> Next up, while Tripod gait has 3 legs identically in the air at a time, ripple gait - like the name suggests - has two legs in the air, one constantly trading off for a new leg. Slightly slower than Tripod gait, the lifting legs begin when one leg connects back to the ground and while the other is in the air. The key with making a ripple gait is with the specific timings, leg tradeoffs, and push fractions. With ripple gait, the order of movement is especially important (a modest push fraction similar to that of tripod gait should be used here, like 0.5-0.63).

   Code for a Ripple gait looks like this:
   ```
   moveToPos(0, getSingleLegGaitPoint(0, 0.0));
   moveToPos(1, getSingleLegGaitPoint(1, 0.67));
   moveToPos(2, getSingleLegGaitPoint(2, 0.33));
   moveToPos(3, getSingleLegGaitPoint(3, 0.83));
   moveToPos(4, getSingleLegGaitPoint(4, 0.17));
   moveToPos(5, getSingleLegGaitPoint(5, 0.5));
   ```
   
- Wave gait -> Finally, the slowest gait, and most common within simpler "lower level" legged and hexapod robotics designs. Wave gait consists of simply completely moving each individual leg at a time while the others simple support. While this is the slowest gait, it is also the most stable - in fact, wave gait is used by centipedes! (to really achieve a wave effect with this system, use large push fraction like 0.833)

   Code for a Ripple gait looks like this:
   ```
   moveToPos(0, getSingleLegGaitPoint(0, 0.0));
   moveToPos(1, getSingleLegGaitPoint(1, 0.17));
   moveToPos(2, getSingleLegGaitPoint(2, 0.33));
   moveToPos(3, getSingleLegGaitPoint(3, 0.50));
   moveToPos(4, getSingleLegGaitPoint(4, 0.67));
   moveToPos(5, getSingleLegGaitPoint(5, 0.83));
   ```

*whew-* that was a lot of theory, are you ready to stop *thinking* and start *doing?* (wait no you still should think for this section)
#### Step 3: Electronics
Time to get to work! For this project, I used KiCAD to design the PCBs of each model and ordered from JLCPCB, but any other PCB software and manufacturer should work aswell.


**Design Constraints**

With our current 3 DoF leg design, that leads us to need 18 actuators across 6 legs. Due the force requirements of each leg, and needing the ability to set specific, accurate angles, servo motors are strongly recommended for any hexapod project. 


However, that leads us to our first, and most important, constraint:

*Power* - Despite being able to find them for nearly any force requirement, the primary issue with servo motors is their current draw, voltage specificity, and subsequent heat dissipation. Take the common servos, the MG996R or the DS32s. Both require a specific ~6-7v range and up to ~2A per servo at stall. This places an especially stark current demand of an estimated 40A max current requirement with a closer to ~20A realistic design current (motors like the coxa will likely never reach stall). The issue now is to find a power source which can stably provide that amount of current within the voltage threshold (LiPo & LiFe batteries are commonly used). *Note* that with this scale of current, appropriate electrical protection & smoothing design measures should be amply met.


The power restraint yields design demands such as:
 - I strongly recommend using a common power bus passing through each of the motor power pins directly from the power source, as opposed to trying
use an MCU's onboard power provision or passing through one or multiple buck converters (I've tried both, neither work well and can lead to permanent electrical damage). *Note* that this means that you should use a power source (or battery) that is able to directly provide within the voltage range, a step down for compute is okay.
 - On power distribution, I strongly recommend being more than generous in copper designation for power. By this, I mean to use 2 oz Cu on the layer with the bus if possible. Additionally, use an exceptionally wide trace for the bus (or even a pour) - anywhere upwards of 100-150 mils as space permits. I also recommend using a well rated rocker switch setup to enable and disable power; this provides an incredibly useful method of controlling power rather than manually pulling the power source in and out.


After sorting out power, we need to consider the next constraint:

*Cost & Material Efficiency* - This one is pretty simple. Any electrical project has necessary costs, but we could do well with changes to reduce them.
 - Firstly, with size, JLCPCB has significantly reduced prices for boards smaller than 100mm x 100m boards.
 - Servo motors can also be quite expensive, especially at sizable torques. A common way to reduce overall price is to use "cheaper" servos such as MG996R on joints with less of a force burden (the coxa). While using MG996Rs for all of the joints *is possible* (I did it for MkIV), and you will technically have a functional hexapod, it will "sag" significantly and function moderately poorly.
 - Ordering PCB assembly can be extremely expensive, especially with tariffs. That's why it's worth considering hand-soldering boards. In the event you plan to hand solder this (or any) board, be sure to design around hand soldering. This can take many forms: using ample sized through-holes, moderately sized SMD (I prefer 0805), specific hand solder footprints where available, etc.


**Components**

The great thing about robotics is that it can be infinitely customized with components. One of my talking points at fairs was the specializablility & adaptability of hexapods. Through different electrical setups, hexapods can be a hop skip and a jump away from being applicable in anything from space travel, deep sea navigation, site inspection, radiation management, etc.


Below are common hexapod components:
 - RF Transceiver -> Radio is perhaps one of the most commonly seen used for command of hexapods. Once two are configured configured, radio transceivers provide good stability, range, and overall usability.
 - IMU / Absolute Orientation Sensor -> Useful foundation for onboard navigation, course correction, etc.
 - Pressure sensors -> Used by some to gauge when legs touch the ground. Useful for non-planar terrain navigation.
 - ToF sensors -> Useful as an alternative to pressure sensors, with more freedom in placement on the hexapod.
 - Buck Converter -> Useful for voltage specific compute, avoid using for servo power.
 - Small ESP Camera Attachment -> Useful for implementing computer vision or any other visual needs.
 - Passives -> Capacitors (100+ uF), signs of life LEDs, zener electrical overflow diode, etc.


#### Step 4: Miscellaneous Must-Knows!
 - Most, if not all, commercial servo motors are naturally randomly linearly offset. This means that you'll have to calibrate each and every one to find an appropriate linear equation which maps the offset. To do this, find a way to map known absolute angles (like a 3D printout attachment which shows 45 deg and 135 deg), then find which command angles are needed to move the servo to meet those two absolute angles.
 - After implementing linear interpolation, it's possible - and very likely that - the hexapod legs will be shaking severely. This can be remedied by increasing friction that the joints experience. For example, you could tighten the servo horn, add joint friction caps, or basically any other method which increases friction.
 - For certain MCUs, do not connect your computer to the MCU and/or flash code while battery power is connected; after flashing, physically disconnect and *then* turn on power to test. This is to protect your electronics and/or computer from potential damage due to there being two power sources.
 - For the previous reason, and for general testing QoL, I recommend having a manual activation command for the servos rather than an immediate start up.


### About My Project

My project was on developing a robotic hexapod by myself, and to design it as a platform for specialization in a wide variety of purposes. Over the 14 month time frame, I started from scratch - with no previous engineering experience, iterated through 5 models, and failed many times.

// explain mark name
// Explain timeline / science fair cycles

<!-- Mk 1 pic -->
**Mark I**
My very first model, featuring 2 weeks of concentrated work.


<!-- Mk 2 pic -->
**Mark II (2025 SEF model)**

Improvements:
 - Improved strength and stability
 - Able to walk slightly
 - Carrying capacity increased to 150g
 - Utilized a Printed Circuit Board

Issues: 
 - Weak
 - Tethered
 - Hard-coded actions
 - Uncalibrated motors


<!-- Mk 3 pic -->
**Mark III (unsuccessful)**

Improvements: 
 - Redesigned chassis + 3x larger
 - Improved motors + calibrated
 - Radio remote control
 - Inverse kinematics actuation
 - Utilized a carried battery

Issues:
 - 3D printed chassis issues
 - PCB Failure
 - MCU Failure
 - Missing power safety measures or system status communication.


<!-- Mk 4 pic -->
**Mark IV (first successful model)**

Improvements:
 - Successful PCB
 - Rocker switch power control
 - Improved 3D printed chassis
 - Carrying capacity increased to 2 lb
 - Improved MCU compute
 - Simultaneous inverse kinematics for all legs

Issues:
 - Motor jitter
 - Motors are weak and constantly operating at stall.
 - Electronic components unsecured
 - SW gait change syncing issues


<!-- Mk 5 pic -->
**Mark V (2026 SEF model)**

Improvements:
 - Significantly improved motors.
 - Motor jitter resolved mechanically
 - Carrying capacity 10 lb
 - Improved SW gait syncing
 - IMU course correction

Future Improvements:
 - ML gait extreme terrain navigation
 - Terrain-based gait adaptation
 - Neural Network autonomous gait
 - Vision model utilization
 - Specialized leg capabilities









