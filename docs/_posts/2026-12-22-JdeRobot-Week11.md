---
title: Internship Progress Week 11
date: 2026-12-22
categories: [Internship 2026, Progress]
tags: [imitation-learning, ros2, nav2, turtlebot4, mppi, neural-network]
---

Big week: for the first time, the network drives the robot on its own, from start to goal, without MPPI.

## Same inputs as MPPI

The idea from the start was that the network should see exactly what Nav2's local controller sees, nothing more and nothing less. So each sample now has four inputs:

- The **local costmap** (3×3 m, 60×60 cells), rotated with the robot so that "forward" is always up.
- The **global plan**, cut to the part inside that window and drawn as a second image on the same grid.
- The **current velocity** (vx, w).
- The **goal relative to the robot**: its position (clipped to 3 m) and the final orientation. Without this, the network didn't know exactly where to stop or which way to face at the end.

The output is still 5 future poses, but now at **0.5, 1, 1.5, 2 and 2.5 s**. Before, I was predicting 1 to 5 s ahead, but MPPI itself only looks about 2.8 s into the future. What the robot does 5 s later isn't decided yet, so the network was trying to guess something not even MPPI knows.

## Worlds and data

I recorded the episodes automatically: a script picks random goals around the robot (in front, behind, to the sides, near and far), places random obstacles and lets MPPI drive. This is what the dataset looks like now:

| World | Train | Validation | Test | Total |
|---|---|---|---|---|
| Warehouse | 46 ep · 2664 samples | 10 ep · 895 | 7 ep · 409 | 63 ep · 3968 |
| Depot | 14 ep · 1597 | 2 ep · 223 | 3 ep · 248 | 19 ep · 2068 |
| Small house | 11 ep · 553 | 3 ep · 186 | 5 ep · 188 | 19 ep · 927 |
| **Total** | **71 ep · 4814** | **15 ep · 1304** | **15 ep · 845** | **101 ep · 6963** |

The split is done by episode, so the same run never appears in training and evaluation. The **restaurant** stays out of the dataset completely: it will be the test world the network has never seen.

## Mirror and a smaller network

With more data, the network still had a problem: it learned the training episodes by heart. It did well on them, but on new episodes it didn't really use the costmap. Two changes fixed most of that.

The first one is a **mirror**. During training, half of each batch is flipped left to right: the costmap and the plan are mirrored, and the sign of the turning speed, the lateral position and the goal side are swapped. A mirrored sample is just as valid as the original, so the network sees twice as many situations and can't learn habits that only work on one side. With this, it started using the costmap on episodes it had never seen.

The second one is a **smaller network**: 1.5 million parameters instead of 5.1, with some dropout and weight decay. It was just as accurate, and it stopped memorising so much. It's also about four times cheaper to run.

## Results

On the test episodes, the average error of the 5 predicted poses is **4 cm**. Just continuing at the current speed gives 11 cm, so the network is **2.8 times better**.

To check what it really uses, I removed one input at a time:

- If I **shuffle the plan**, the error goes up four times. It follows the plan.
- If I **remove the costmap**, the error barely changes on a clear path, but when an obstacle has just appeared and the plan still goes through it, it jumps from 7 to 34 cm. It looks at the costmap exactly when it matters.

## The network drives

Then the real test: letting it drive. Nav2 still provides the map, the localisation, the costmap and the global plan, but MPPI is switched off. Ten times per second, a node builds the same four inputs, the network predicts the next poses, and I turn the pose 1 s ahead into a velocity command.

In the warehouse it drives at about **0.44 m/s**, the same as MPPI, it goes around obstacles, and at the end it stops at the goal and turns to the final orientation by itself. Each cycle (building the inputs and running the network) takes **2–3 ms**.

<video width="100%" controls>
  <source src="/2026-internship-David_Martin/assets/vid/NN_Drives_Warehouse.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

It's not perfect yet. The last part, getting to the exact point and turning, is slower and less clean than MPPI's.

## Next steps

- A **benchmark** to compare the network with MPPI and other Nav2 controllers on exactly the same episodes: success rate, collisions, time, accuracy at the goal and CPU usage.
- Better arrivals: in the last metre, the robot will follow a simple behaviour I define myself (slow down, reach the point, turn), so the network has clean examples to learn from.