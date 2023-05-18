### Base config
problem constants:
HARD_CONSTRAINT_PENALTY: 10  - the penalty factor for a hard-constraint violation

Genetic Algorithm constants:

POPULATION_SIZE: 100

P_CROSSOVER: 0.9  - probability for crossover

P_MUTATION: 0.1   - probability for mutating an individual

MAX_GENERATIONS: 100

HALL_OF_FAME_SIZE: 5

MAX_COLORS: 36

set the random seed:
RANDOM_SEED:  42
### Base result

| Config | MAX_GENERATION | Computation Time | N windows | 

|:——————:|:——————————————:|:————————————————:|:—————————:|

|Base     |  100          | 1.326 s          | 83/31     |

### All test results
| Config    | MAX_GENERATION | Computation Time | N windows | Best Fitness |

|:—————————:|:——————————————:|:————————————————:|:—————————:|:————————————:|

|Base       |  100           | 1.347 s          | 83/39     |    20.0      |

|:—————————:|:——————————————:|:————————————————:|:—————————:|:————————————:|

|First test |  200           | 2.575 s          | 83/39     |   20.0       |

|:—————————:|:——————————————:|:————————————————:|:—————————:|:————————————:|

|Second test|  300           | 3.936 s          | 83/39     |   20.0       |

|:—————————:|:——————————————:|:————————————————:|:—————————:|:————————————:|