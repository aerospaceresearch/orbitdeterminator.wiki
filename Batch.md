# Orbit Determination Workflow [gsoc20-a-lp2]

## Batch Filter

Batch Filter estimates the intial position given the history of future measurments.

<center>
<p float="left">
<img src="img/batch.png" alt="Batch Estimation Algorithm" height="1000"/>
</p>
</center>

Satellite and observer state vectors are represented in Earth-Centered Inertial (ECI) coordinate frame:

<!--- 
\begin{align*}
\mathbf{x}_s & = \begin{bmatrix} \mathbf{r} & \mathbf{\dot{r}}\end{bmatrix}^T &=& \begin{bmatrix}
	x_s & y_s & z_s & \dot{x}_s & \dot{y}_s & \dot{z}_s
	\end{bmatrix}^T\\
\mathbf{x}_o & = \begin{bmatrix} \mathbf{o} & \mathbf{\dot{o}}\end{bmatrix}^T &=& \begin{bmatrix}
	x_o & y_o & z_o & \dot{x}_o & \dot{y}_o & \dot{z}_o
	\end{bmatrix}^T
\end{align*}
--->

<center>
<p float="left">
<img src="img/state_vectors_1.png" alt="State Vectors" height="56"/>
</p>
</center>

Given the slant range rate equation:

<!--- 
\begin{align*}
\dot{\rho} & = (\mathbf{\dot{r}} - \mathbf{\dot{o}}) \cdot \frac{\mathbf{r} - \mathbf{o}}{\left\lVert{\mathbf{r} - \mathbf{o}}\right\rVert}
\end{align*}
--->

<center>
<p float="left">
<img src="img/range_rate_1.png" alt="Slant Range Rate" height="40"/>
</p>
</center>

The Jacobian of range rate measurement with respect to the state is as follows:

<!---
\begin{align*}
H & = \frac{\partial \dot{\rho}}{\partial \mathbf{x}_s} = \begin{bmatrix}
\frac{\dot{x}_s - \dot{x}_o}{\rho} - \frac{(x_s - x_o)d}{\rho^3} & \frac{\dot{y}_s - \dot{y}_o}{\rho} - \frac{(y_s - y_o)d}{\rho^3} & \frac{\dot{z}_s - \dot{z}_o}{\rho} - \frac{(z_s - z_o)d}{\rho^3} & \frac{x_s - x_o}{\rho} & \frac{y_s - y_o}{\rho} & \frac{z_s - z_o}{\rho}
\end{bmatrix} \\
\rho & = \left\lVert{\mathbf{r} - \mathbf{o}}\right\rVert = \sqrt{(x_s - x_o)^2 + (y_s - y_o)^2 + (z_s - z_o)^2}\\
d & = (\mathbf{r} - \mathbf{o}) \cdot (\dot{\mathbf{r}} - \dot{\mathbf{o}}) = (x_s - x_o)(\dot{x}_s - \dot{x}_o) + (y_s - y_o)(\dot{y}_s - \dot{y}_o) +  (z_s - z_o)(\dot{z}_s - \dot{z}_o)
\end{align*}
--->

<center>
<p float="left">
<img src="img/range_rate_jacobian.png" alt="Range Rate Jacobian" height="100"/>
</p>
</center>

In case of multiple stations, the measurement are stacked:

<!---
\begin{align*}
\mathbf{z} & = \begin{bmatrix}
z_1 \\ z_2 \\ \vdots \\ z_n
\end{bmatrix}, \quad H = \frac{\partial \mathbf{z}} {\partial \mathbf{x}} = \begin{bmatrix}
\frac{\partial z_1}{\partial \mathbf{x}} \\ \frac{\partial z_2}{\partial\mathbf{x}} \\ \vdots \\ \frac{\partial z_n}{\partial \mathbf{x}} 
\end{bmatrix} \in \mathbb{R}^{n\times 6}
\end{align*}
--->

<center>
<p float="left">
<img src="img/range_rate_jacobian_multiple.png" alt="Range Rate Jacobian Multiple" height="100"/>
</p>
</center>

So the batch filter update matrix dimensionality is correct:

<!---
\begin{align*}
\Lambda & = \Lambda \in \mathbb{R}^{6\times n} + H_i^T  \in \mathbb{R}^{6\times 6} R_i^{-1}  \in \mathbb{R}^{6\times 6} H_i  \in \mathbb{R}^{n\times 6}\\
N & = N \in \mathbb{R}^{6}+  H_i^T \in \mathbb{R}^{6\times n} R_i^{-1} \in \mathbb{R}^{6\times 6} \mathbf{dy}_i \in \mathbb{R}^{n}
\end{align*}
--->

<center>
<p float="left">
<img src="img/batch_update_dims.png" alt="Batch Update Dimensions" height="50"/>
</p>
</center>

Using three or more stations ensures the possibility of convergence onto the true satellite position.