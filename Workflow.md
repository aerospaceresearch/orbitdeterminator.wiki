TODO: Elaborate on TDoA, FDoA

TODO: Fix references

# Orbit Determination Workflow [gsoc20-a-lp2]

## Background

### State Vectors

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

The slant (line-of-sight) component of the range rate is then given by the dot product between the velocity difference and line-of-sight unit vector:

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

### Measurements

#### Doppler Shift

The observed Doppler shift can then be expressed as follows:

<!---
\begin{align*}
f_R = f_T\left[ 1 + \frac{\dot{\rho}}{c}\right]
\end{align*}
--->

<center>
<p float="left">
<img src="img/doppler_1.png" alt="Doppler Shift" height="40"/>
</p>
</center>

where <img src="img/f_R.png" alt="f_R" style="margin:-5px 0px" height="15"/> and <img src="img/f_T.png" alt="f_T" style="margin:-5px 0px" height="15"/> denote received and transmitted frequencies and c denotes the speed of light. If the transmitted frequency is unknown, it can be obtained by observing the Doppler shift at the time and recording the frequency at the time of closest approach (TOCA) when the slant range rate is zero:

<!---
\begin{align*}
f_R = f_T\left[ 1 + \frac{{\cancelto{0}{\dot\rho}}}{c}\right] = f_T
\end{align*}
--->

<center>
<p float="left">
<img src="img/doppler_toca_1.png" alt="Doppler Shift at Closest Approach" height="60"/>
</p>
</center>

#### <span style="color: gray"> Doppler Shift Counts </span>

<span style="color: gray"> 
(This might be useful in the future)

Another measurement model that also uses Doppler Shift is so-called Doppler Counts. When a transmitted frequency arrives at the ground station, it is mixed with some ground reference frequency <img src="img/f_G.png" alt="f_G" style="margin:-5px 0px" height="13"/> and the number of of cycles for a certain time period of this mixed frequency  <img src="img/f_G-f_R.png" style="margin:-5px 0px" alt="f_G-f_R" height="15"/> is recorded: 

<!---
\begin{align*}
N_{1,2} & = \int_{t_{R_1}}^{t_{R_2}} (f_G - f_R) dt 
\end{align*}
--->

<center>
<p float="left">
<img src="img/doppler_counts_1.png" alt="Doppler Counts" height="45"/>
</p>
</center>

A separate note should be made on timing notations - as it takes some finite time for signal to reach the observer, both satellite and observer are moving during this time period, <img src="img/ttn.png" alt="ttn" style="margin:-5px 0px" height="15"/> designates the transmission time at timestep <img src="img/n.png" alt="n" height="8"/> and <img src="img/trn.png" alt="trn" style="margin:-5px 0px" height="15"/> - reception, accordingly. The relationship between transmission and reception time are as follows: 


<!---
\begin{align*}
t_{R_n} & = t_{T_n} + \Delta t_n = t_{T_n} + \frac{{\rho}_n}{c},
\end{align*}
--->

<center>
<p float="left">
<img src="img/tttr_1.png" alt="Doppler Counts" height="35"/>
</p>
</center>


where <img src="img/rho_n.png" alt="rho_n" style="margin:-4px 0px" height="13"/> is the distance between the satellite at transmission time and the observer at the reception time and <img src="img/deltat.png" alt="deltat" style="margin:0px 0px" height="13"/> is the time of flight. By noting the previous equation the doppler counts equation can be further expanded:

<!---
\begin{align*}
N_{1,2} & =  \int_{t_{R_1}}^{t_{R_2}} f_G dt - \int_{t_{R_1}}^{t_{R_2}} f_R dt = \int_{t_{T_1} + \Delta t_1}^{t_{T_2} + \Delta t_2} f_G dt + \int_{t_{R_1}}^{t_{R_2}}f_R dt \nonumber  = f_G\Big(t_{T_2} - t_{T_1} + \frac{{\rho}_2 - {\rho}_1}{c}\Big) - \int_{t_{R_1}}^{t_{R_2}} f_R dt 
\end{align*}
--->

<center>
<p float="left">
<img src="img/doppler_counts_2.png" alt="Doppler Counts" height="45"/>
</p>
</center>

Also note that:

<!---
\begin{align*}
\int_{t_{R_1}}^{t_{R_2}} f_R dt & = \int_{t_{T_1}}^{t_{T_2}} f_T dt = f_T(t_{T_2} - t_{T_1}) \nonumber \\
N_{1,2} & = (f_G - f_T)(t_{T_2} - t_{T_1}) + \frac{f_G}{c}({\rho}_2 - {\rho}_1)
\end{align*}
--->

<center>
<p float="left">
<img src="img/doppler_counts_3.png" alt="Doppler Counts" height="80"/>
</p>
</center>

Additionally, for a short period of time, the previous equation can be rearranged as:

<!---
\begin{align*}
N_{1,2} & = (f_G - f_T)\Delta t + \frac{f_G}{c}\Delta \rho  \\
\frac{N_{1,2}}{\Delta t} & = f_G - f_R + \frac{f_G}{c} \frac{\Delta\rho}{\Delta t} 
\end{align*}
--->

<center>
<p float="left">
<img src="img/doppler_counts_4.png" alt="Doppler Counts" height="75"/>
</p>
</center>

By setting the ground reference frequency <img src="img/f_G=f_T.png" style="margin:-5px 0px" alt="f_G=f_T" height="15"/>, the equation is further simplified, giving the measurement model:

<!---
\begin{align*}
N_{1,2} = \frac{f_T}{c} ({\rho}_2 - {\rho}_1) \nonumber = \frac{f_T}{c}(||\mathbf{r}_2 - \mathbf{o_2}|| - ||\mathbf{r}_1 - \mathbf{o}_1||)
\end{align*} 
--->

<center>
<p float="left">
<img src="img/doppler_counts_5.png" alt="Doppler Counts" height="40"/>
</p>
</center>
</span>

## Orbit Determination

The proposed orbit determination routine for this project is expected to be split into three main parts:

- Initial position estimate through multilateration
- Initial orbit determination
- Sequential/Batch estimation using direct (Doppler shift) or generated (multilaterated position) measurement

### Multilateration

Two common techniques for multilateration, or object location estimation using the difference in distance or velocities of sensors with respect to the object include **Time Differential of Arrival (TDoA)** and **Frequency Differential of Arrival (FDoA)**. In TDoA, the location of the object is estimated from the difference in distances between the sensors and the object at known timestamps, while the FDoA exploits the Doppler shift caused by the relative movement
of the sensors and the object. 

#### Time Differential of Arrival (TDoA)

TODO: Elaborate on TDoA

The time difference in signal arrival is directly proportional to the distance difference between the emitter and the sensors.

<!---
\begin{align*}
\delta \tau_{1,2} & = \frac{\Delta \mathbf{r}_{1,2}}{c} = \frac{||\mathbf{r}_1|| - ||\mathbf{r}_2||}{c}
\end{align*}
--->

<center>
<p float="left">
<img src="img/tdoa_1.png" alt="TDoA" height="40"/>
</p>
</center>

In TDoA approach, observer positions are to be known while emitter position is the unknown variable to be found. The ranges between the observer and the emitter are determined using the estimate of the time it takes for signal to travel between the emitter and the observer. In order to obtain the position estimate for the signal source, the following system of equations can be used [[ref]](http://www.ssdl.gatech.edu/sites/default/files/ssdl-files/papers/conferencePapers/AAS-15-738.pdf):

<!---
\begin{align*} 
\rho_1 & = c\Delta t_1 = \lVert \mathbf{o}_1 - \mathbf{r}\rVert \\
\rho_2 & = c\Delta t_2 = \lVert \mathbf{o}_2 - \mathbf{r}\rVert \\
\rho_3 & = c\Delta t_3 = \lVert \mathbf{o}_3 - \mathbf{r}\rVert
\end{align*}
--->

<center>
<p float="left">
<img src="img/tdoa_classic.png" alt="TDoA" height="80"/>
</p>
</center>

However, the actual time it takes for the signal to reach the receiver is unknown, but relative formulation of the above system is possible:

<!---
\begin{align*} 
\text{ \tiny{(Reference)}} \quad c\tau & = \lVert \mathbf{o}_1 - \mathbf{r} \rVert \\
c(t_2 - t_1) + c\tau & = c\Delta t_{1,2} = \lVert \mathbf{o}_2 - \mathbf{r} \rVert \\
c(t_3 - t_1) + c\tau & = c\Delta t_{1,3} = \lVert \mathbf{o}_3 - \mathbf{r} \rVert \\
c(t_4 - t_1) + c\tau & = c\Delta t_{1,4} = \lVert \mathbf{o}_4 - \mathbf{r} \rVert 
\end{align*}
--->

<center>
<p float="left">
<img src="img/tdoa_relative.png" alt="TDoA Relative" height="110"/>
</p>
</center>

In relative formulation, one receiver serves as a reference, and receives a signal with some unknown offset <img src="img/tau.png" alt="tau" style="margin:-0px 0px" height="10"/>. Then, the rest of the receivers obtain the signal with some time differentce <img src="img/t_i-t_1.png" style="margin:-5px 0px" alt="t_i-t_1" height="15"/>. As additional unknown variable is introduced, it is now necessary to use at least four stations in order to solve this system of equations - three variables for source position coordinates and one for <img src="img/tau.png" alt="tau" style="margin:-0px 0px" height="10"/> offset. After solving this system of equations, the position estimate of the signal source is obtained.


##### Two-dimensional Example

A simple 2D TDoA example is shown in the picture below.

<p>
<center>
<p float="left">
<img src="https://user-images.githubusercontent.com/57736228/82142217-af834f00-9808-11ea-9c4a-883cdd79d7d3.png" alt="2D TDoA Example" height="500"/>
</p>
<em>Fig. 1: 2D TDoA Example.</em>
</center>
</p>

In the following scenario, three sensors and emitter are present on a 2D plane. As can be seen, two sensors are enough to find curve intersection with single positional ambiguity. Third sensor curve intersection coincides with the first two curves intersections.

In a three-dimensional scenario, observations from three stations are required to obtain position estimate when signal timing is available. In case of relative formulation, at least four stations are necessary. Second ambigous location can be neglected using sanity check (e.g. position above the Earth surface).

#### Frequency Differential of Arrival (FDoA)

TODO: Look into FDoA in detail, elaborate on FDoA

FDoA, also known as Differential Doppler technique operates in a similar manner to TDoA, however, in this case, Doppler shift is used. The frequency difference between two points is directly proportional to the radial velocities differences:

<!---
\begin{align*}
\Delta f_{R}^{{1,2}} & = \Delta f_{R}^1 - \Delta f_{R}^2 \\
\Delta v^{1,2} &  = \frac{\Delta f_{R}^{{1,2}} c}{f_T}
\end{align*}
--->

<center>
<p float="left">
<img src="img/fdoa_1.png" alt="FDoA" height="60"/> 
</p>
</center>


where <img src="img/dfrn.png" alt="df_R^n" style="margin:-5px 0px" height="15"/> denotes the received frequency difference at n-th sensor.

### Initial Orbit Determination

There are numerous techniques for initial orbit determination. Given the fact, that positional estimate is obtained through multilateration, it is only necessary to calculate the velocity component of the state vector.

Herrick-Gibbs initial orbit determination method calculates a velocity vector give three consequtive positional measurements with their corresponding timestamps. It uses Taylor series expansion to obtain a velocity vector for middle measurement. The summary of the method is presented below:

<center>
<p float="left">
<img src="https://user-images.githubusercontent.com/57736228/82142268-0db03200-9809-11ea-80be-e14fc69896d7.png" alt="Herrick-Gibbs" height="200"/> 
</p>
</center>

Consequtively, from three positional measurements a single full-state orbital estimate can be obtained, that can be further used as a separate measurement or initial estimate input for a sequential tracking method.

### Sequential Estimation

So far, three variables can be used as input for sequential or batch estimation:

- Doppler shift 
	- Orbiting object dynamic system is unobservable through Doppler measurements only
- Multilaterated position
	- Observable, no velocity estimate
- Initial orbit estimate from Herrick-Gibbs Method
	- Observable, velocity estimate, thus can be used in propagation

#### Unscented Kalman Filter

Given full-state initial estimate from Herrick-Gibbs IOD method, Kalman Filter is plug-and-play online solution for sequential estimation.

#### Batch Filter

For offline solution, batch filter can be provided both with sequences of positional and full-state measurements.

## Challenges

### Dilution of Precision

The accuracy of the multilaterated solution greatly depends on spatial separation of the receiving stations as well as timing accuracy of the sensors.

## Relevant References

### Books
- [Fundamentals of Astrodynamics and Applications](https://www.amazon.com/dp/1881883140)
- [Fundametals of Astrodynamics](https://www.amazon.com/dp/0486600610)
- [Statistical Orbit Determination](https://www.amazon.com/dp/0126836302)
- [Satellite Orbits: Models, Methods and Applications](https://www.amazon.com/dp/354067280X)


### Defense Technical Information Center (dtic.mil)
- [The Doppler Determination of Orbits](https://apps.dtic.mil/dtic/tr/fulltext/u2/409103.pdf)
- [Determination of Orbital Elements and Refraction Effects from Single Pass Doppler Observations](https://apps.dtic.mil/dtic/tr/fulltext/u2/264648.pdf)
- [Method of Doppler Data Processing for Orbit Determination](https://apps.dtic.mil/dtic/tr/fulltext/u2/704587.pdf)
- [Rapid Determination of Satellite Orbits from Doppler Data](https://apps.dtic.mil/dtic/tr/fulltext/u2/631650.pdf)

### NASA
- [Space Programs Summary No. 37-39, Volume III. The Deep Space Network](https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19660021926.pdf)
- [Range and Doppler Tracking Observables](https://descanso.jpl.nasa.gov/monograph/series1/Descanso1_C03.pdf)
- [Goddard Trajectory Determination System (GTDS) Mathematical Theory Revision 1](https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19760017203.pdf)

### IEEE
- [Orbit Determination from Single Pass Doppler Observations](https://ieeexplore.ieee.org/document/5008246)

### AAS
- [Uncued Satellite Initial Orbit Determination using Signals of Opportunity](http://www.ssdl.gatech.edu/sites/default/files/ssdl-files/papers/conferencePapers/AAS-15-738.pdf)



### Other

- [Multi-target tracking with PHD filter using Doppler-only measurements](https://ieeexplore.ieee.org/document/6290470)
- [Long-Range Passive Doppler-Only Target Tracking by Single-Hydrophone Underwater Sensors  with Mobility](https://www.sciencedirect.com/science/article/pii/B9780128046036000048)
