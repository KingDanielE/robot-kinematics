# Robot kinematics builder

Build a robot arm in your browser by dragging parts together, then move it with forward or inverse kinematics.

**[Open the live version](https://robot-kinematics-seven.vercel.app)**

## What it does

- **Build:** drag joints, links, arms, hands and grippers into the 3D view or the robot tree. Robots can branch, so two arms or a five-finger hand work too.
- **Start from a preset:** a 6-axis arm (with a gripper, a 3-finger gripper or a dexterous hand), a dual-arm robot, SCARA, gantry or planar arm.
- **Forward kinematics:** move each joint with a slider and see the position and orientation of every joint and the tool.
- **Inverse kinematics:** drag a target or type its coordinates, and the arm moves to reach it. It can match orientation too.
- **Inspect:** view the coordinate frames and the 4×4 transform matrices for the selected part.
- **Save and share:** your robot is saved in your browser. You can also export it as JSON and import it again.

## How to open it

Use the [live version](https://robot-kinematics-seven.vercel.app), or download this repository and open `index.html` in a browser. There is nothing to install or build.

You need an internet connection, because Three.js and the fonts load from the web.

## Controls

| Action | How |
|---|---|
| Orbit, pan, zoom | Drag, right-drag, scroll |
| Edit a part | Click it |
| Focus on a part | Double-click it |
| Insert a part | Drop it between two rows of the robot tree |
| Start a new branch | Drop it onto a row |
| Undo | Ctrl+Z (Cmd+Z on Mac) |

## How it works

- The robot is a tree of parts. Forward kinematics multiplies each part's 4×4 homogeneous transform from the base outwards.
- Inverse kinematics uses damped least squares on the geometric Jacobian, and respects joint limits.
- The Jacobian also gives the manipulability, which shows how close the arm is to a singularity.

It is all plain JavaScript in one file, `index.html`, with [Three.js](https://threejs.org) for the 3D view.

## Limits

This is a kinematics tool only: it doesn't simulate forces, gravity or collisions.
