# Kalman Filter Algorithm

## Two-Step Estimation

**State Prediction**
- Use prior information to predict next state until the next measurement arrives

**Measurement Update**
- Use new observations to correct our belief/estimate about the state predictions next state

## Kalman Filter Equations

### Kalman Filter Prediction
**State Transition Function**
- Predicts object state

      x' = f(x) + v = Fx + Bu + v     

Where,

x' State Estimate

F State Transition Matrix

x state (e.g. position & velocity)

B Control Matrix

u Control Vector

v State noise                                   

***

**Covariance Prediction**
- Predicts covariance 

       P' = FPF^T+Q

Where,

P' Estimated Covariance

F State Transition Matrix

Q Covariance Process Noise

***

### Kalman Filter Update

**Measurement Function**
- Update State estimation w/ Measurement

      z = h(x') + w = Hx'+w

Where,

z Measurement

H Measurement State Matrix

w Measurement Noise

***

**Innovation of Measurement**
- Corrects estimate with measurement

        y = z - Hx'

Where,

y Corrected State

z Measurement

H Observation Model

***

**Innovation of Covariance**
- Updates Covariance estimate

      S = HP'H^T + R

Where,

S Updated Covariance

H Observation Model

R Covariance of Observation Noise


***

**Optimal Kalman Gain
- Calculate Gain Function

      K = P'(H^T)(S^-1)

Where,

K Optimal Kalman Gain

H Observation Model

S Corrected Covariance

***
**Measurement Correction**

       x = x' + Ky

Where,

x Corrected State

x' Estimated State

K Kalman Optimal Gain

y Innovation of Measurement

***
**Covariance Correction**

     P = (I - KH)P'

P Corrected Covariance

I Identity Matrix

K Kalman Optimal Gain

H Observation Model

P' Estimated Covariance

***
## Examples

### Example Lidar & Radar Kalman Filter Flow Diagram

    Lidar & Radar Data  -> First Measurement? -(yes)-> Initalize state & covariance matrice

                                        |------(no)--> Predict

                                                          |

                                                   (laser or radar?)

                                Setup Laser Matrices <----|----> Setup Radar Matrices

                                       |                                |

                                       |---------> State Update <-------|

                                                   w/ new measurement

Laser uses Kalman Filter

Radar uses extended Kalman Filter

### Example of how the prediction and measurement update work in time
Data Received      Action                    Distribution Mean(X), Covariance (P)

    k                                             Xk , Pk
    k + 1            PREDICTION               Xk+1|k , Pk+1|k
                     MEASUREMENT UPDATE(L)      Xk+1 , Pk+1
    k + 2            PREDICTION             Xk+2|k+1 , Pk+2|k+1
                     MEASUREMENT UPDATE (R)     Xk+2 , Pk+2
    K + 3            L AND R MEASUREMENTS       Xk+3 , Pk+3
      
### Example of how 
                                                



