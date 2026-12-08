---
title: Internship Progress Week 9
date: 2026-12-08
categories: [Internship 2026, Progress]
tags: [imitation-learning, ros2, nav2, local-planner, neural-network]
---

Good news this time: with the new inputs, the network finally works.

## Same inputs as Nav2

As I explained in the last post, the idea was to give the network the same information that Nav2's local planner uses. So I built a new version of the dataset where each sample has:

- The **local costmap**, centred on the robot and rotated so that "forward" is always up.
- The **global plan** cut to the part that falls inside the costmap, drawn as a second image on the same grid.
- The **current velocity** (vx, w).

I didn't record anything new for this. The costmap was already in the bags, so I reused the same 11,382 samples, labels and train/validation/test split as before. That way the comparison with the old model is fair: only the inputs change.

## New network

Since the costmap and the plan are now two images on the same grid, I stacked them as a 2-channel image and replaced the old LiDAR branch with a **2D CNN**. The velocity goes through a small MLP and both are joined before the decoder. There is no attention module anymore, so nothing can "collapse" to a single input.

## Results

On validation, the average position error (ADE) went down to **0.15 m**, while the "keep going straight" baseline is at 0.34 m. Before, the network couldn't even beat that baseline.

To check what the network actually uses, I tried two tests. When I shuffle the plan between samples, the error goes up to 0.71 m, so the network clearly uses the plan, which was the main problem before. When I remove the costmap, the error barely changes. That makes sense: in our current data the plan already avoids every obstacle and the controller only follows it, so the costmap doesn't add anything yet.

## Live in RViz

I also adapted the prediction node so it builds the inputs live from Nav2, exactly the same way as in the dataset. Now the predicted poses follow the plan all the way to the goal. Nav2 is still driving the robot; the network only predicts.

<video controls width="100%">
  <source src="{{ '/assets/vid/ShowPred_NAV2INPUTS.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Next steps



- **Dynamic obstacles.** Our current controller (Regulated Pure Pursuit) only stops in front of obstacles, it doesn't go around them. I'm going to try the MPPI controller, which can leave the plan to avoid obstacles, so the network has to look at the costmap to imitate it.
- **Perturbations.** Pushing the robot away from the plan on purpose while recording, so the network also learns how to get back on track.