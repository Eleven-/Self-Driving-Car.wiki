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

P(A) - motion

P(B) - observation

P(B|A) - observation given motion

P(A|B) - motion given observation

p(x(t)|z(t),z(1:t-1),u(1:t),m) = p(z(t)|x(t),z(1:t-1),u(1:t),m) * p(x(t)|z(t-1),u(1:t),m)) / p(z(t)|z(t-1),u(1:t),m)

- Missing prior x(t-1)

## Apply Law of Total Probability

P(B) = Sum [ P(B|A^i)P(A^i) ]

p(x(t)|z(t-1),u(1:t),m)) = (Sum[ p(x(t)|x(t-1)^i,u(t),m) bel(x(t-1)^i) ]





