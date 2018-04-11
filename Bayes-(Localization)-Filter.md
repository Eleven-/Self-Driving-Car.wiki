Goal: General Framework to determine the local position

# Environment

z(1:t) - Observations

u(1:t) - Control

m - map

x(t) - position (x, y, v)


## Estimate Position

bel(x(t)) = p(x(t)|z(1:t), u(1:t), m)

- Belief of x is based on all prior observations and controls held in memory

- Computationally and memory intensive calculation


Goal: Estimate Position w/ only past belief of position [x(t-1)], current observation & control, and map

## Apply Bayes Rule

P(A|B) = P(B|A) * P(A) / P(B)

P(A) - motion model

P(B) - observation [normalizer]

P(B|A) - observation given motion [Observation model]

P(A|B) - motion given observation [belief]

p(x(t)|z(t),z(1:t-1),u(1:t),m) = p(z(t)|x(t),z(1:t-1),u(1:t),m) * p(x(t)|z(t-1),u(1:t),m)) / p(z(t)|z(t-1),u(1:t),m)

- Missing prior belief bel(x(t-1))

## Apply Law of Total Probability (Motion Model)

P(B) = integral[ P(B|A^i)P(A^i) ]

p(x(t)|z(t-1),u(1:t),m)) = integral[ p(x(t)|x(t-1)^i,z(1:t-1), u(1:t),m) bel(x(t-1)^i) ]

bel(x(t-1)^i) = p(x(t-1)|z(1:t-1),u(1:t),m))

- Adds prior belief bel(x(t-1))

## Apply Markov Assumption (Motion & Observation Model)

### Motion Model

- Assumes prior values in this case for observations and control are embedded in prior belief

- Remove u(t) when finding the probability of x(t-1)

p(x(t)|z(t-1),u(1:t),m)) = integral[ p(x(t)|x(t-1)^i,z(1:t-1), u(1:t),m) bel(x(t-1)^i) ]

p(x(t)|z(t-1),u(1:t),m)) = integral[ p(x(t)|x(t-1)^i, u(t),m) bel(x(t-1)^i) ]

bel(x(t-1)^i) = p(x(t-1)|z(1:t-1),u(1:t),m))

bel(x(t-1)^i) = p(x(t-1)|z(1:t-1),u(1:t-1),m))

### Observation Model

- Assumes prior values in this case for observations and control are embedded in prior belief

p(z(t)|x(t),z(1:t-1),u(1:t),m) = p(z(t)|x(t),m)

## Assumption : All Observations are Independent (Observation Model)

- Accounts for multiple observations

p(Z(t)^1, ... , Z(t)^k | x(t), m) = sum(p(z(t)^k | x(t), m)

- For a single observation

p(Z(t)^1, ... , Z(t)^k | x(t), m) ~ norm(z(t)^k ; z(t)*k , sigma)

Z(t)* - psuedo ranges from x(t) and m

z(t)*k - mean

sigma - range noise
 




