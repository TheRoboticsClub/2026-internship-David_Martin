---
title: Internship Progress Week 10
date: 2026-12-15
categories: [Internship 2026, Progress]
tags: [imitation-learning, ros2, nav2, turtlebot4, slam, gazebo]
---

This week was less about the network and more about building a better place to train it. I changed robot, prepared new worlds and added obstacles.

## Change of plans

In the last post I said I would try MPPI, because unlike the controller I was using, it can leave the plan to go around obstacles. I set it up on the car and spent a few days tuning it, but I couldn't get it to drive well. The car is big, so the obstacle inflation was huge, the plans came out like staircases, and near the goal the different parts of MPPI's cost function fought each other. The result was a robot that oscillated, went very slowly or got stuck.

At some point I realised I was spending all my time fighting the expert instead of working on the network. If the expert drives badly, the network will learn to drive badly too.

## Switching to a TurtleBot 4

So I switched to a TurtleBot 4. Nav2 has a simulation of it with a default MPPI configuration that just works: I sent a goal and it drove there cleanly on the first try. As a bonus, its local costmap is 3×3 m with 5 cm cells, exactly the same 60×60 grid my network already uses.

I archived everything from the car in a separate folder and a git tag, and cleaned up the project so only the useful scripts are left.

## Worlds

For training I'm using the depot and warehouse worlds from Nav2, plus some worlds from RoboticsAcademy. Moving those from the old Gazebo to the new one was not as easy as I expected. Some had materials the new Gazebo doesn't understand, some had models nested inside other models, one had no ground (the robot just fell forever) and others were missing the plugin that makes the lidar work. I wrote small scripts to fix all of this automatically.

I also wrote a launcher, so `pixi run sim warehouse` starts the world, the robot and Nav2 already localised. That needed some care, because the position of the robot in Gazebo is not always the same as its position on the map.

## Maps with SLAM Toolbox

Nav2 needs a map of each world. The depot and warehouse come with one, but for the others I built my own with SLAM Toolbox, driving the robot around with the keyboard. My first map of the house came out distorted because I was turning too fast. Doing it again slowly fixed it.

The restaurant will be my **test world**: the network will never see it during training, so it's a fair check of whether it works in a place it doesn't know.

## Obstacles

The maps only have walls and shelves. To make the robot react, I need obstacles that are not on the map. I put together a catalogue of about 30 models from RoboticsAcademy and Gazebo Fuel: people, chairs, boxes, carts, cones and so on. I measured each one with a script and checked them all in a gallery world. I removed the ones the lidar can't see properly, like a bench whose seats are higher than the laser.

Then I wrote a script that places them randomly for each episode. Some go right on the planned path, some just off to the side as "noise", and sometimes a big one blocks the path completely so the robot has to go around it. It always leaves at least 1 m free so there is a way through.

Here you can see it in action, with MPPI going around the obstacles:

<video width="100%" controls>
  <source src="/2026-internship-David_Martin/assets/vid/ObstaculosMPPI.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

I also tried taking the obstacles out of Nav2's global map, so that only the local planner would deal with them. MPPI got stuck even with a simple 1 m cube, so I left Nav2's default configuration as it is.

## Next steps

- Record a dataset automatically, with random goals and random obstacles.
- Train the network with it and, finally, let it drive the robot.