Models:## 
* constant velocity model (CV)
* constant turn rate and velocity magnitude model (CTRV)
* constant turn rate and acceleration (CTRA)
* constant steering angle and velocity (CSAV)
* constant curvature and acceleration (CCA)

CTRV## 
State Vector
x = [ px, py, v, psi, psi_dot ]

Change Rate of State
x_dot = [ px_dot, py_dot, v_dot, psi_dot, psi_dub_dot ]

px_dot = v * cos(psi)
py_dot = v * sin(psi)
v_dot = 0 (no accel.)
psi_dub_dot = 0 (no accel. in yaw)

Integral of Change Rate of State
xk+1 = xk + integral of x_dot

integral of x_dot = [v / psi_dot ( sin(psi + psi_dot * delta_t ) - sin( psi )) , \
                     v / psi_dot ( cos(psi + psi_dot * delta_t ) - cos( psi )) , \
                     0, \
                     psi_dot * delta_t, \
                     0]
