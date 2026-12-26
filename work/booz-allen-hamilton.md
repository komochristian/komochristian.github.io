---
layout: work
type: work
title: "Machine Learning / AI Engineer Intern"
company: "Booz Allen Hamilton"
location: "Honolulu, HI"
startDate: "2026-01-26"
endDate: "2026-04-03"
dateRange: "January 2026 – April 2026"
published: true
labels:
  - Python
  - PyTorch
  - Reinforcement Learning
summary: "Engineered a robotic reinforcement learning model for autonomous object avoidance and searching,"
---

During my time working as an AI engineer intern at Booz Allen Hamilton, I was tasked with engineering a reinforcement learning gymnasium to train a model to complete its search task while avoiding obstacles in a digital twin simulation world inside Isaac Lab. After familiarizing myself with Isaac Lab and OpenAI's Gymnasium library, I began by experimenting with tuning reward functions and hyperparameters to guide a drone to an objective without any obstacles. To model the simulation more accurately, I set up a virtual camera so the model would receive world-state context from a video feed instead of the simulation’s ground truth. I also downpooled and abstracted live camera footage so the model would only view semantic meaning from camera footage and so that the size of the observation space would not overwhelm the model.

While I was tuning reward parameters and reinforcement learning hyperparameters, I discovered that the number of rollouts was bottlenecking training time performance. With this new information, I was able to increase training iterations per second from 25 to 50. I also worked on a feature layer that feeds into the model's observation space about the semantic meaning of its surroundings, using a grid-like map. This geographic map marks different cell positions to encode meaning, such as no-fly zones, target zones, and safe zones.

In the end, I had expanded and engineered additional features for the reinforcement learning gymnasium. I modeled the virtual drone more accurately to how a real one would behave by observing through an abstracted camera feed rather than the simulation's ground truth; I decreased training time, and I added a feature layer to the model's observation space to increase its semantic understanding of its surroundings.

**Skills:** Python, PyTorch, Isaac Lab, Isaac Sim, Reinforcement Learning, Machine Learning, Robotics, Autonomous systems