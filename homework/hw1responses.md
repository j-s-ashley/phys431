# Problem 2

```math
\vec{v} = (xy, 2yz, 3zx)
```

```math
\int_{S} (\nabla \times \vec{v}) \bullet d\vec{a}
```

```math
(\nabla \times \vec{v})

= \begin{vmatrix}
\hat{x} & \hat{y} & \hat{z} \\
\frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\
v_{x} & v_{y} & v_{z}
\end{vmatrix}

= \begin{vmatrix}
\hat{x} & \hat{y} & \hat{z} \\
y & 2z & 3x \\
xy & 2yz & 3zx
\end{vmatrix}
```

```math
= \hat{x}
\begin{vmatrix}
2z & 3x\\
2yz & 3 zx
\end{vmatrix}

-\hat{y}
\begin{vmatrix}
y & 3x \\
xy & 3zx
\end{vmatrix}

+\hat{z}
\begin{vmatrix}
y & 2z \\
xy & 2 yz
\end{vmatrix}
```

```math
= \hat{x}(6xz^{2}-6xyz)-\hat{y}(3xyz-3x^{2}y)+\hat{z}(2y^{2}z-2xyz)
```
