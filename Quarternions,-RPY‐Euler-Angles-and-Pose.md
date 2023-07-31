# Quarternions
Quaternion is a mathematical representation used to describe the orientation of an object in 3D space. It is especially useful in robotics because it avoids the gimbal lock problem associated with Euler angles, and it is computationally more efficient for some operations such as rotation interpolation and composition.

A quaternion is a 4D vector that can be represented as q = [w, x, y, z], where w is the scalar part and [x, y, z] is the vector part. The quaternion represents a rotation around the vector [x, y, z] by an angle 2*acos(w).

In terms of pose manipulation in MoveIt!, or any other robotics system, we often use quaternions to represent and manipulate the orientation part of the pose.

## Non-Commutative Nature and Ordering.

Quaternion multiplication, which corresponds to composing rotations, is non-commutative; that is, the order in which rotations are applied matters. The operation of multiplying quaternions is associated with the operation of applying rotations. If we have two quaternions, say q1 and q2, representing two rotations, then the quaternion product q1*q2 represents the rotation q1 followed by the rotation q2.

This order of operation is critical in robotics. For example, if you're operating a robotic arm and you want to first rotate it around the world frame's Z axis and then around the arm's Y axis, the final orientation will be different if you do the rotations in the reverse order.

The difference between world frame (static) vs. relative frame (relative) is as follows:

* World frame (static): When we describe the pose of an object in the world frame, we are giving its position and orientation relative to a fixed reference frame (often called the "world" or "base" frame). The world frame is static, i.e., it does not change over time.

* Relative frame (relative): When we describe the pose of an object in a relative frame, we are giving its position and orientation relative to another object, which may itself be moving. The relative frame is therefore not static; it can change over time as the object it's attached to moves.

So if you are applying rotations to a pose, you must decide whether the rotations are expressed in the world frame or in the object's current frame. This will determine the order in which you apply the quaternion multiplications.

For example, if you are applying a series of rotations to a robotic arm, you might express each rotation in the arm's current frame. In that case, you would apply the rotations in the order they are given. If instead you are given the rotations in the world frame, you would need to apply them in reverse order.

As a final note, keep in mind that quaternions have a property that for any quaternion q, there exists an inverse q_inv such that q*q_inv = q_inv*q = 1 (where 1 is the identity quaternion). This property is useful when you need to undo a rotation, or transform a rotation from one frame to another.

# RPY and Euler angles
RPY (Roll, Pitch, Yaw) and Euler angles are two methods to represent the orientation of an object in a 3D space. Roll, Pitch, and Yaw represent rotations about the X, Y, and Z axes respectively, whereas Euler angles represent a sequence of three rotations around the axes of a coordinate system. The interpretation of these rotations can vary depending on whether you are considering them in a static or relative frame. In a static frame, the rotations are applied with respect to a fixed world coordinate system, meaning that each subsequent rotation is applied concerning the original, unchanging frame of reference. In contrast, in a relative frame, each rotation is applied with respect to the current orientation, meaning that the coordinate system in which the next rotation is applied changes with each step. This distinction is crucial, as it affects the final orientation of the object. In a static frame, the order of rotations does not matter (commutative), while in a relative frame, changing the order of rotations leads to a different final orientation (non-commutative). Therefore, understanding whether the rotations are being applied in a static or relative frame, and in what order, is essential to correctly interpreting or applying RPY or Euler angles.

# Pose 
(complete once cpp class for setting static vs relatives poses has been completed)

