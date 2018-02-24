# Kalman Filter Algorithm

## Two-Step Estimation

**State Prediction**
- Use prior information to predict next state until the next measurement arrives

**Measurement Update**
- Use new observations to correct our belief/estimate about the state predictions next state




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

### Example

Data Received      Action                    Distribution Mean(X), Covariance (P)

    k                                             Xk , Pk
    k + 1            PREDICTION               Xk+1|k , Pk+1|k
                     MEASUREMENT UPDATE(L)      Xk+1 , Pk+1
    k + 2            PREDICTION             Xk+2|k+1 , Pk+1
                     MEASUREMENT UPDATE (R)     Xk+2 , Pk+2
    K + 3            L AND R MEASUREMENTS       Xk+3 , Pk+3
      

                                                


