# ROS 2 LiDAR + camera collection node

The ROS 2 version of a roadside LiDAR+camera collection pattern, three
nodes: synthetic `/points` + `/camera/image_raw` at 10 Hz,
ApproximateTimeSynchronizer pairing, and rosbag2 recording. Synthetic
scene; not deployed on any lab machine and no lab recordings were used.

Measured: 115/115 synchronized pairs, 460 messages recorded. QoS
lesson: best-effort image QoS recorded only 16/115 frames in the bag;
reliable QoS recorded 115/115.

Video: https://cnpcshangbo.github.io/assets/research/ros2-practice/aimob_collection_demo.mp4

## Run

In a ROS 2 Jazzy environment (e.g. `ros:jazzy-ros-base` Docker), run
`scripts/run_inside_container.sh`, which starts the synthetic sensor
node, sync monitor, and rosbag2 recording.

## Honest label

ROS 2 practice project built in December 2026 (started 2026-12-22) in
Docker with simulated/synthetic input. No physical robot or real sensor
was used, and this is not prior work experience. Built with AI
coding-agent assistance; reviewed by Bo Shang.

Write-up (all five systems): https://cnpcshangbo.github.io/posts/2026/12/ros2-practice-five-systems/
Index of the five repos: https://github.com/cnpcshangbo/ros2-practice
