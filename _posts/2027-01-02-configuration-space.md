---
layout: post
title: "Configuration Space"
date: 2027-01-02
description: How to describe where a robot is, how many numbers that takes, and what shape the space of all answers has.
categories: Mechanics
tags: configuration-space degrees-of-freedom topology
toc:
  beginning: true
_styles: >
  mjx-container[display="true"] { overflow-x: auto; overflow-y: hidden; max-width: 100%; }
---

The most basic question we can ask about a robot is: **where is it?** The answer is the robot's _configuration_, a specification of the positions of all points of the robot. A robot is made of rigid links whose shapes are known, so we do not have to list infinitely many points. A few numbers are enough.

This post is about those numbers. How many of them do we need, what does the space they live in look like, and how do we write them down?

## Definitions

- **Configuration.** A specification of the position of every point of the robot.
- **Configuration space (C-space).** The space of all configurations of the robot. We write $$q \in Q$$, where the configuration $$q$$ is a point in the C-space $$Q$$.
- **Degrees of freedom (dof).** The dimension of the C-space or, equivalently, the minimum number of real-valued coordinates needed to represent the configuration.
- **Rigid body.** A collection of particles such that the distance between any two of them remains fixed, regardless of any motions of the body or forces exerted on it [2]. If $$p_1(t)$$ and $$p_2(t)$$ are the positions of any two points of the body, then

$$
\| p_1(t) - p_2(t) \| = \| p_1(0) - p_2(0) \| = \text{constant}.
$$

## Degrees of Freedom of a Rigid Body

### A rigid body in the plane

Why does a planar rigid body have three degrees of freedom? Consider a coin lying on a table, and choose three points $$A$$, $$B$$, and $$C$$ on it that are not on a common line.

{% include figure.liquid path="assets/img/posts/configuration-space/coin-points.png" class="img-fluid rounded mx-auto d-block" max-width="420px" zoomable=true alt="A coin with three points A, B, and C and the fixed distances between them" caption="Three points fixed to a coin. The distances between them are constant because the coin is rigid." %}

The position of each point in the plane is given by two coordinates. If the points could be placed independently, we would need six coordinates, $$(x_A, y_A, x_B, y_B, x_C, y_C)$$. By the definition of a rigid body, however, the distances $$d_{AB}$$, $$d_{BC}$$, and $$d_{AC}$$ are constant. To see what this implies, we place the points one at a time.

{% include figure.liquid path="assets/img/posts/configuration-space/coin-dof.png" class="img-fluid rounded" zoomable=true alt="Placing points A, B, and C of the coin in three steps" caption="Placing the three points in sequence. Once \(A\) and \(B\) are placed, only \(C\) and its mirror image \(C'\) satisfy both distance constraints." %}

1. **Place $$A$$.** Point $$A$$ can be placed anywhere in the plane, so we need two coordinates, $$(x_A, y_A)$$.
2. **Place $$B$$.** The constraint $$d(A,B) = d_{AB}$$ restricts $$B$$ to the circle of radius $$d_{AB}$$ centered at $$A$$. One parameter specifies a point on this circle: the angle $$\phi_{AB}$$ that the vector $$\overrightarrow{AB}$$ makes with the $$\hat{\mathrm{x}}$$-axis.
3. **Place $$C$$.** Point $$C$$ must lie on the circle of radius $$d_{AC}$$ centered at $$A$$ and also on the circle of radius $$d_{BC}$$ centered at $$B$$. The two circles intersect at two points, which correspond to the coin showing heads or tails. Since the coin stays flat on the table, one side is chosen once and for all. The two constraints $$d(A,C) = d_{AC}$$ and $$d(B,C) = d_{BC}$$ then remove both freedoms of $$C$$.

The coin therefore has $$2 + 1 + 0 = 3$$ degrees of freedom, and its configuration can be represented by

$$
q = (x_A, y_A, \phi_{AB}).
$$

Adding a fourth point changes nothing. It brings two more coordinates, but also two more independent constraints, and they cancel. Any further distance constraints are redundant: they are satisfied automatically and provide no new information.

### A general rule

The argument above is an application of a general rule:

$$
\text{degrees of freedom} = (\text{sum of freedoms of the points}) - (\text{number of independent constraints}). \tag{1}
$$

In terms of variables and equations, this is

$$
\text{degrees of freedom} = (\text{number of variables}) - (\text{number of independent equations}). \tag{2}
$$

For the coin, six variables minus three independent equations leaves three degrees of freedom. The word _independent_ matters, and we will return to it below.

### A rigid body in space

The same reasoning shows that a rigid body in three-dimensional space has six degrees of freedom.

{% include figure.liquid path="assets/img/posts/configuration-space/spatial-rigid-body-dof.png" class="img-fluid rounded" zoomable=true alt="Placing points A, B, and C of a spatial rigid body in three steps" caption="Placing three points of a spatial rigid body. (b) \(B\) lies on a sphere centered at \(A\). (c) \(C\) lies on the circle in which two spheres intersect. The center of this circle is on the line through \(A\) and \(B\)." %}

1. **Place $$A$$.** Point $$A$$ can be placed freely, which gives three freedoms, $$(x_A, y_A, z_A)$$.
2. **Place $$B$$.** Point $$B$$ must lie on the sphere of radius $$d_{AB}$$ centered at $$A$$. A point on a sphere is specified by two angles, such as a longitude $$\alpha$$ and a latitude $$\beta$$, which gives two freedoms.
3. **Place $$C$$.** Point $$C$$ must lie on the sphere of radius $$d_{AC}$$ centered at $$A$$ and on the sphere of radius $$d_{BC}$$ centered at $$B$$. The intersection of these two spheres is a circle, and a single angle $$\gamma$$ specifies a point on it, which gives one freedom.

The total is $$3 + 2 + 1 = 6$$. Equation (1) gives the same result: three points in space have nine coordinates, and three independent distance constraints leave $$9 - 3 = 6$$.

In summary, a rigid body moving in three-dimensional space, which we call a **spatial rigid body**, has six degrees of freedom, and a rigid body moving in a plane, a **planar rigid body**, has three. A planar rigid body can also be viewed as a spatial rigid body subject to three independent constraints that keep it in the plane.

## Degrees of Freedom of a Robot

### From a free body to a jointed body

A robot consists of rigid bodies, called _links_, connected by _joints_. Joints constrain the motion of the links and so reduce the overall degrees of freedom. A door is a familiar example.

{% include figure.liquid path="assets/img/posts/configuration-space/door-hinge.png" class="img-fluid rounded" zoomable=true alt="A free door panel with six degrees of freedom and a hinged door with one" caption="A free door panel has three translational and three rotational freedoms. The hinge removes five of them, and only the angle \(\theta\) remains." %}

Without its hinge, the door is a free spatial rigid body with six degrees of freedom. The hinge imposes five independent constraints on its motion, leaving a single independent coordinate, the angle $$\theta$$:

$$
q = \theta \in [0, 2\pi).
$$

Here we imagine that the door can turn all the way around. The angles $$0$$ and $$2\pi$$ then describe the same configuration, so the C-space is a circle rather than an interval. A real door stops at its frame and at a wall, and its C-space is a closed interval such as $$[0, \pi/2]$$. In both cases the door has one degree of freedom, but the two C-spaces have different shapes. We will make this distinction precise when we discuss topology.

### Robot joints

Every joint connects exactly two links. Joints that connect three or more links at once are not allowed; if three links meet at a point, we model the connection as two joints. A joint can be viewed in two equivalent ways: as providing freedoms that allow one rigid body to move relative to another, or as providing constraints on the possible motions of the two bodies it connects. For each joint,

$$
\underbrace{\text{freedoms of the joint}}_{f} = \underbrace{\text{freedoms of a rigid body}}_{m} - \underbrace{\text{constraints of the joint}}_{c},
$$

where $$m = 3$$ for planar bodies and $$m = 6$$ for spatial bodies. The joints found most often in robots are listed below.

| Joint type      | Relative motion allowed                           | $$f$$ | $$c$$ (planar) | $$c$$ (spatial) |
| :-------------- | :------------------------------------------------ | :---: | :------------: | :-------------: |
| Revolute (R)    | Rotation about the joint axis                     |   1   |       2        |        5        |
| Prismatic (P)   | Translation along the joint axis                  |   1   |       2        |        5        |
| Helical (H)     | Coupled rotation and translation about a screw axis |   1   |      n/a       |        5        |
| Cylindrical (C) | Independent rotation and translation, same axis   |   2   |      n/a       |        4        |
| Universal (U)   | Rotation about two orthogonal axes                |   2   |      n/a       |        4        |
| Spherical (S)   | Rotation about all three axes, as in a ball-and-socket |   3   |      n/a       |        3        |

### Grübler's formula

Counting the freedoms of the links and subtracting the constraints of the joints gives **Grübler's formula** for the degrees of freedom of a mechanism. Consider a mechanism with $$N$$ links, where _ground is also counted as a link_, and $$J$$ joints. Let $$f_i$$ be the number of freedoms provided by joint $$i$$ and $$c_i$$ the number of constraints it provides, so that $$f_i + c_i = m$$. Then

$$
\begin{aligned}
\text{dof} &= \underbrace{m(N-1)}_{\text{rigid body freedoms}} - \underbrace{\sum_{i=1}^{J} c_i}_{\text{joint constraints}} \\
&= m(N-1) - \sum_{i=1}^{J} (m - f_i) \\
&= m(N-1-J) + \sum_{i=1}^{J} f_i.
\end{aligned} \tag{3}
$$

The factor is $$N - 1$$ rather than $$N$$ because ground does not move. **The formula holds only if all joint constraints are independent.** If they are not, it gives a lower bound on the number of degrees of freedom.

### Example: four-bar linkage

{% include figure.liquid path="assets/img/posts/configuration-space/four-bar-linkage.png" class="img-fluid rounded mx-auto d-block" max-width="460px" zoomable=true alt="A planar four-bar linkage" caption="A planar four-bar linkage. Ground counts as the fourth link." %}

The planar four-bar linkage is a closed chain of four links, one of which is ground, connected by four revolute joints. Substituting $$m = 3$$, $$N = 3 + 1 = 4$$, $$J = 4$$, and $$f_i = 1$$ for $$i = 1, \ldots, 4$$ into Grübler's formula gives

$$
\text{dof} = 3(4 - 1 - 4) + (1 + 1 + 1 + 1) = 1.
$$

A single motor is enough to drive the linkage.

### Example: planar serial chain

{% include figure.liquid path="assets/img/posts/configuration-space/planar-3r-arm.png" class="img-fluid rounded mx-auto d-block" max-width="420px" zoomable=true alt="A planar 3R open-chain arm" caption="A planar 3R open-chain arm with joint angles \(\theta_1\), \(\theta_2\), and \(\theta_3\)." %}

The three-link planar manipulator is an open chain, or serial chain, with three revolute joints. It is also called a 3R (or RRR) arm. Here $$m = 3$$, $$N = 3 + 1 = 4$$, $$J = 3$$, and $$f_i = 1$$, so

$$
\text{dof} = 3(4 - 1 - 3) + (1 + 1 + 1) = 3.
$$

In general, a planar serial chain of $$k$$ links connected by $$k$$ revolute joints has $$k$$ degrees of freedom. For any open chain $$N - 1 = J$$, so the first term of the formula vanishes and the degrees of freedom are simply the sum of the joint freedoms.

### Example: a robot for arm rehabilitation

{% include figure.liquid path="assets/img/posts/configuration-space/arm-rehabilitation-robot.png" class="img-fluid rounded mx-auto d-block" max-width="640px" zoomable=true alt="A human arm coupled to a four-joint rehabilitation robot" caption="Schematic of a human arm coupled to a rehabilitation robot. The hand is fixed to the last link of the robot, so the arm, the robot, and ground form a closed chain." %}

Grübler's formula also applies when a person is part of the mechanism. Suppose that a patient holds the last link of a robot with four revolute joints, $$R_1, \ldots, R_4$$. We model the human arm with a spherical shoulder joint $$H_1$$, a revolute elbow joint $$H_2$$, and a spherical wrist joint $$H_3$$. The torso is assumed to be fixed to ground.

The moving links are the four links of the robot, the last of which includes the hand, together with the upper arm and the forearm. Thus $$m = 6$$, $$N = 6 + 1 = 7$$, and $$J = 4 + 3 = 7$$, and

$$
\text{dof} = 6(7 - 1 - 7) + \underbrace{(1 + 1 + 1 + 1)}_{\text{robot}} + \underbrace{(3 + 1 + 3)}_{\text{human arm}} = 5.
$$

### When the constraints are not independent

Consider a parallelogram linkage: a four-bar linkage whose opposite sides have equal lengths. Now add a third parallel link of the same length as the two side links, joined to ground and to the coupler by two more revolute joints. With $$N = 5$$, $$J = 6$$, and $$f_i = 1$$, Grübler's formula gives

$$
\text{dof} = 3(5 - 1 - 6) + 6 = 0,
$$

which suggests a rigid structure. In fact the linkage moves with one degree of freedom. The added link only repeats a constraint that the other links already impose, so the constraints are not independent, and the formula underestimates the true value.

## Configuration Space: Topology and Representation

So far we have been concerned only with the dimension of the C-space, that is, the number of degrees of freedom. The _shape_ of the space is also important.

### Notation

A little set notation is helpful here. For a more complete treatment, see the opening chapter of [3].

- **Element of a set.** $$x \in A$$ means that $$x$$ is an element of the set $$A$$.
- **Cartesian product.** If $$A$$ and $$B$$ are sets, $$A \times B$$ is the set of all ordered pairs $$(x, y)$$ with $$x \in A$$ and $$y \in B$$. The $$n$$-fold Cartesian product of $$A$$ with itself is written

$$
A^n = \underbrace{A \times A \times \cdots \times A}_{n \text{ times}}.
$$

- **Real numbers.** $$\mathbb{R}$$, or $$\mathbb{R}^1$$, is the set of real numbers. For example, $$1.5$$, $$-12.3$$, $$99$$, $$\sqrt{2}$$, and $$\pi$$ are all elements of $$\mathbb{R}$$.
- **Euclidean space.** $$\mathbb{E}^n$$ is $$n$$-dimensional Euclidean space. The line is $$\mathbb{E}^1$$, the plane is $$\mathbb{E}^2$$, and the physical space around us is $$\mathbb{E}^3$$. Once we choose an origin, coordinate axes, and a length scale, every point of $$\mathbb{E}^n$$ corresponds to a vector in $$\mathbb{R}^n$$, so we usually write $$\mathbb{R}^n$$ for both.
- **Circle and sphere.** $$S^1$$ is a circle, and $$S^2$$ is the two-dimensional surface of a sphere in three-dimensional space.
- **Torus.** $$T^n = S^1 \times S^1 \times \cdots \times S^1$$ ($$n$$ times) is the $$n$$-dimensional torus. In particular, $$T^2 = S^1 \times S^1$$ is the surface of a doughnut.
- **Intervals.** The open interval $$(a, b) \subset \mathbb{R}^1$$ does not contain its endpoints. The closed interval $$[a, b] \subset \mathbb{R}^1$$ does.

{% include figure.liquid path="assets/img/posts/configuration-space/open-closed-intervals.png" class="img-fluid rounded mx-auto d-block" max-width="640px" zoomable=true alt="An open interval and a closed interval" caption="An open interval and a closed interval." %}

### Configuration space topology

Consider a point moving on the surface of a sphere and a point moving on a plane. Each has two degrees of freedom, yet the two C-spaces do not have the same shape. The plane extends infinitely, while the sphere wraps around: a point that keeps moving in one direction on the sphere returns to where it started.

{% include figure.liquid path="assets/img/posts/configuration-space/sphere-vs-plane.png" class="img-fluid rounded" zoomable=true alt="A point on a sphere and a point on a plane" caption="Two C-spaces of the same dimension but different topology." %}

Two spaces are **topologically equivalent** if one can be continuously deformed into the other without cutting or gluing. A small sphere, a large sphere, and the surface of an American football are all topologically equivalent, because each can be stretched into the others. A sphere cannot be turned into a plane without cutting it, so a sphere and a plane are not topologically equivalent.

{% include figure.liquid path="assets/img/posts/configuration-space/topologically-equivalent-spheres.png" class="img-fluid rounded" zoomable=true alt="A small sphere, a large sphere, and a football" caption="A small sphere, a large sphere, and a football are topologically equivalent (written \(\cong\))." %}

The same idea applies in one dimension. An open interval $$(a, b)$$ can be bent into an open semicircle and also stretched into the entire real line, so these three spaces are topologically equivalent. A closed interval is not equivalent to them, because it contains its endpoints, and a circle is not equivalent to any of them, because it closes on itself.

{% include figure.liquid path="assets/img/posts/configuration-space/interval-semicircle-line.png" class="img-fluid rounded" zoomable=true alt="An open interval, an open semicircle, and the real line" caption="An open interval, an open semicircle, and the real line are topologically equivalent." %}

Topology is a fundamental property of the space itself. It does not depend on the coordinates we choose to represent points in the space.

### C-spaces as Cartesian products

Many C-spaces can be written as the Cartesian product of simpler spaces. The planar 2R arm is a good example. If its joints have no limits, each joint angle is a point on a circle $$S^1$$, so the C-space is $$S^1 \times S^1 = T^2$$.

{% include figure.liquid path="assets/img/posts/configuration-space/torus-2r-arm.png" class="img-fluid rounded" zoomable=true alt="A 2R arm, its toroidal C-space, and a sphere" caption="Each configuration of the 2R arm is a point on the torus. Changing one joint angle while holding the other fixed traces a circle. The torus \(S^1 \times S^1\) is not the sphere \(S^2\)." %}

It is tempting to write $$S^1 \times S^1$$ as $$S^2$$, in the same way that $$\mathbb{R}^1 \times \mathbb{R}^1 = \mathbb{R}^2$$. This is wrong. The torus has a hole and the sphere does not, so **$$S^1 \times S^1 = T^2$$ is not topologically equivalent to $$S^2$$**.

Some common examples, without joint limits, are listed below.

| System                                | C-space                           | dof |
| :------------------------------------ | :-------------------------------- | :-: |
| Point on a plane                      | $$\mathbb{R}^2$$                  |  2  |
| Tip of a spherical pendulum           | $$S^2$$                           |  2  |
| Planar 2R arm                         | $$T^2 = S^1 \times S^1$$          |  2  |
| Planar PR arm                         | $$\mathbb{R}^1 \times S^1$$       |  2  |
| Planar rigid body, or chassis of a mobile robot | $$\mathbb{R}^2 \times S^1$$ |  3  |
| Mobile robot carrying a 2R arm        | $$\mathbb{R}^2 \times S^1 \times T^2 = \mathbb{R}^2 \times T^3$$ |  5  |
| Spatial rigid body                    | $$\mathbb{R}^3 \times SO(3)$$     |  6  |

In the last row, $$SO(3)$$ is the three-dimensional space of orientations of a rigid body. It is not equivalent to $$T^3$$ or to $$S^2 \times S^1$$, even though all three have dimension three.

### Configuration space representation

To perform computations, we must represent points of the C-space by numbers. Unlike the topology, the representation is a choice, and there are two main types.

An **explicit parametrization** uses the minimum number of coordinates, equal to the dimension of the space. Latitude and longitude on a sphere are an example. The drawback is that a space whose shape differs from that of a Euclidean space cannot be covered well by one such set of coordinates. Near the North Pole, a small step can change the longitude by a large amount, and at the pole itself the longitude is not defined. Such a point is a **singularity of the representation**. It has nothing to do with the sphere itself, which looks the same everywhere.

An **implicit representation** views the $$n$$-dimensional space as embedded in a Euclidean space of more than $$n$$ dimensions. The unit sphere, for example, is described by three coordinates subject to one constraint:

$$
x^2 + y^2 + z^2 = 1.
$$

This representation uses more numbers than the minimum, but it has no singularities. A point moving smoothly on the sphere always has smoothly changing $$(x, y, z)$$. The same idea is used for the orientation of a rigid body, which is commonly represented by the nine entries of a $$3 \times 3$$ rotation matrix subject to six independent constraints.

If we prefer to keep the minimum number of coordinates, the other solution is to use several **coordinate charts**, each free of singularities in its own region, and to switch between them. A set of charts that together cover the space is called an **atlas**, just as a book of maps covers the Earth.

## Configuration and Velocity Constraints

### Holonomic constraints

Implicit representations arise naturally for robots with closed chains. Let the four-bar linkage have link lengths $$L_1, \ldots, L_4$$, and let $$\theta_1, \ldots, \theta_4$$ be its joint angles, each measured relative to the previous link. The chain must close, so

$$
\begin{aligned}
L_1 \cos\theta_1 + L_2 \cos(\theta_1 + \theta_2) + L_3 \cos(\theta_1 + \theta_2 + \theta_3) + L_4 \cos(\theta_1 + \cdots + \theta_4) &= 0, \\
L_1 \sin\theta_1 + L_2 \sin(\theta_1 + \theta_2) + L_3 \sin(\theta_1 + \theta_2 + \theta_3) + L_4 \sin(\theta_1 + \cdots + \theta_4) &= 0, \\
\theta_1 + \theta_2 + \theta_3 + \theta_4 - 2\pi &= 0.
\end{aligned}
$$

These are the **loop-closure equations**. Four variables and three independent equations leave a one-dimensional C-space, in agreement with equation (2) and with Grübler's formula.

More generally, let the configuration be represented by $$\theta \in \mathbb{R}^n$$, subject to $$k \le n$$ independent equations $$g(\theta) = 0$$. Constraints of this form are called **holonomic constraints**. They reduce the dimension of the C-space to $$n - k$$.

### Pfaffian and nonholonomic constraints

If the robot is moving, differentiating $$g(\theta(t)) = 0$$ with respect to time gives

$$
\frac{\partial g}{\partial \theta}(\theta)\, \dot{\theta} = 0.
$$

This has the form $$A(\theta)\dot{\theta} = 0$$ with $$A(\theta) \in \mathbb{R}^{k \times n}$$. Velocity constraints of this form are called **Pfaffian constraints**. Here the constraint came from a holonomic constraint, and we could integrate it to recover $$g(\theta)$$. Not every Pfaffian constraint can be integrated in this way.

{% include figure.liquid path="assets/img/posts/configuration-space/rolling-coin.png" class="img-fluid rounded mx-auto d-block" max-width="600px" zoomable=true alt="An upright coin rolling on a plane" caption="An upright coin of radius \(r\) rolling on a plane without slipping." %}

Consider an upright coin of radius $$r$$ rolling on a plane. Its configuration consists of the contact point $$(x, y)$$, the steering angle $$\phi$$, and the rolling angle $$\theta$$, so $$q = (x, y, \phi, \theta)$$ and the C-space is the four-dimensional space $$\mathbb{R}^2 \times T^2$$. If the coin rolls without slipping, it moves in the direction $$(\cos\phi, \sin\phi)$$ with speed $$r\dot{\theta}$$:

$$
\begin{bmatrix} \dot{x} \\ \dot{y} \end{bmatrix}
= r\dot{\theta} \begin{bmatrix} \cos\phi \\ \sin\phi \end{bmatrix}
\quad \Longleftrightarrow \quad
\begin{bmatrix} 1 & 0 & 0 & -r\cos\phi \\ 0 & 1 & 0 & -r\sin\phi \end{bmatrix} \dot{q} = 0.
$$

These two Pfaffian constraints cannot be integrated to equivalent configuration constraints. Such constraints are called **nonholonomic**. They reduce the dimension of the feasible velocities from four to two, but they do not reduce the dimension of the C-space. By rolling and steering, the coin can still reach any configuration. Parallel parking is an everyday example: a car cannot slide sideways, yet it can reach the parking space beside it.

To summarize, holonomic constraints limit **where the robot can be**, while nonholonomic constraints limit only **how it can move** from where it is.

## Task Space and Workspace

Two other spaces are often confused with the C-space. Both concern the configuration of the end-effector rather than that of the entire robot.

- The **task space** is a space in which the robot's task can be naturally expressed. It is determined by the task, not by the robot. To draw on a sheet of paper, the task space is $$\mathbb{R}^2$$. To manipulate a rigid body, a natural choice is the six-dimensional space of positions and orientations of a frame attached to the end-effector.
- The **workspace** is a specification of the configurations that the end-effector can reach. It is determined primarily by the robot's structure, not by the task.

{% include figure.liquid path="assets/img/posts/configuration-space/workspace-2r-arm.png" class="img-fluid rounded mx-auto d-block" max-width="480px" zoomable=true alt="The annular workspace of a planar 2R arm" caption="Task space and workspace of a planar 2R arm with \(L_1 > L_2\). The C-space of the arm is a torus, but the workspace of its tip is an annulus." %}

For a planar 2R arm with no joint limits and link lengths $$L_1 > L_2$$, the tip can reach every point whose distance from the base is between $$L_1 - L_2$$ and $$L_1 + L_2$$. Every point in the interior of this annulus is reached by two different configurations, commonly called elbow-up and elbow-down. A point in the workspace therefore does not, in general, determine the configuration of the robot.

## Summary

- A configuration answers the question "where is the robot?" The C-space is the space of all configurations, and its dimension is the number of degrees of freedom.
- A planar rigid body has three degrees of freedom, and a spatial rigid body has six. For a mechanism made of links and joints, Grübler's formula gives the number of degrees of freedom, provided that the joint constraints are independent.
- C-spaces of the same dimension can have different topologies. The plane $$\mathbb{R}^2$$, the sphere $$S^2$$, and the torus $$T^2$$ are all two-dimensional, but no two of them are equivalent.
- A C-space can be represented explicitly, with a minimum number of coordinates and possible singularities, or implicitly, with more coordinates subject to constraints.
- Holonomic constraints reduce the dimension of the C-space. Nonholonomic constraints reduce only the dimension of the feasible velocities.
- The task space is determined by the task, and the workspace is determined by the robot's structure.

## References

This post is based on my handwritten study notes on [1]. The figures were redrawn from those notes or newly made for this post, and the arm rehabilitation example is adapted from an exercise in [1].

1. K. M. Lynch and F. C. Park, [_Modern Robotics: Mechanics, Planning, and Control_](https://hades.mech.northwestern.edu/index.php/Modern_Robotics), Cambridge University Press, 2017, Ch. 2.
2. R. M. Murray, Z. Li, and S. S. Sastry, _A Mathematical Introduction to Robotic Manipulation_, CRC Press, 1994.
3. F. Bullo and A. D. Lewis, _Geometric Control of Mechanical Systems_, Springer, 2004.
