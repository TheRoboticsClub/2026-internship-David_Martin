---
title: Internship Progress Week 8
date: 2026-11-24
categories: [Internship 2026, Progress]
tags: [imitation-learning, ros2, nav2, local-planner]
---

These last two weeks have been less about building new things and more about understanding why the network is not working as we expected.

## The network is not converging

After last week I replaced the global plan points with a single local subgoal and recorded more episodes, so the dataset grew to around 11,000 samples. Even so, the results did not improve. The attention module ended up giving almost all the weight to the LiDAR and practically ignoring the goal. In fact, a simple "keep going straight" baseline was doing about as well as the network.

So, in short, the network was not really learning to go where we wanted.

## Why this happens

Looking at it with my mentor, the problem seems to be the inputs. Our expert is the Nav2 local controller (Regulated Pure Pursuit), which decides by looking at the plan just a couple of metres ahead of the robot. Our network only received a point about 15 metres away, which doesn't say anything about the next curve. The only input that showed the street around the robot was the LiDAR, so it makes sense that the network relied on it.

## What we are going to change

The idea now is simple: give the network **the same inputs that Nav2's local planner uses**. That means the part of the global plan close to the robot, the current velocity and the local costmap. The output stays the same, five future poses over the next five seconds.

We are also changing how we collect data. Instead of always using the same map, I will record with the same robot in several Unibotics worlds, and keep one world completely apart for testing. That way we can check if the network really generalises to a place it has never seen. Later on we also want to add dynamic obstacles.

## Next steps

Recording the local costmap in the bags, choosing the worlds, and building the new dataset to train the new version of the network.