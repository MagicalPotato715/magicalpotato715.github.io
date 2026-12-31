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


If legs give so much stability, why not maximize them? As leg number increases, the mobility of each is incrementally reduced. The tradeoff here is movement agility and efficiency.



Do you know why we need Hexapods now? That was a lot of words, lets get into the build!
### Engineering


