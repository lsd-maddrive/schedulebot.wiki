# Base config for 1 week
problem constants:
HARD_CONSTRAINT_PENALTY: 10  - the penalty factor for a hard-constraint violation

Genetic Algorithm constants:

POPULATION_SIZE: 100

P_CROSSOVER: 0.9  - probability for crossover

P_MUTATION: 0.1   - probability for mutating an individual

MAX_GENERATIONS: 100

HALL_OF_FAME_SIZE: 5

MAX_COLORS: 23

set the random seed:
RANDOM_SEED:  42
 
C1 = test without 8:00 - 9:30 results MAX_COLORS: 23

C2 = test without 8:00 - 9:30 and 17:20 - 18:50 results

## Results

| Config | MAX_GENERATION | Max Population | Computation Time | N windows |  Best Fitness |
|:------:|:--------------:|:--------------:|:----------------:|:---------:|:-------------:|
|Base    |  100           | 100            | 1.347 s          | 83/39     |    20.0       |
|Base    |  200           | 100            | 2.575 s          | 83/39     |    20.0       |
|Base    |  300           | 100            | 3.936 s          | 83/39     |    20.0       |
|Base    |  100           | 200            | 2.65 s           | 83/13     |    21.0       |
|Base    |  100           | 300            | 3.947 s          | 83/40     |    19.0       |
|C1      |  100           | 100            | 1.288 s          | 59/12     |    19.0       |
|C1      |  200           | 100            | 2.568 s          | 59/12     |    18.0       |
|C1      |  300           | 100            | 3.905 s          | 59/11     |    18.0       |
|C1      |  100           | 200            | 2.635 s          | 59/6      |    18.0       |
|C1      |  100           | 300            | 4.069 s          | 59/19     |    19.0       |
|C2      |  100           | 100            | 1.301 s          | 35/15     |    19.0       |
|C2      |  200           | 100            | 2.59 s           | 35/17     |    18.0       |
|C2      |  300           | 100            | 3.819 s          | 35/17     |    18.0       |
|C2      |  100           | 200            | 2.644 s          | 35/6      |    19.0       |
|C2      |  100           | 300            | 3.948 s          | 35/11     |    19.0       |

### Conclusion
Параметр MAX_GENERATION влияет только на время выполнения программы, т.к. лучший вариант находится за первые 100 циклов, а последующие увеличивают лишь среднюю приспособленность, а не максимальную.
Параметр Max Population при значении равном 200 уменьшает количество окон в расписании, но увеличивает время работы программы. При показателе равном 300 показатели ухудшаются относительно Max Population: 200 и базового варианта, это может быть связано с тем, что при более высоком показателе алгоритм находит решение раньше и скатывается в локальный максимум, вместо поиска глобального максимума.
Лучшим оказался результат при C1, MAX_GENERATION: 100 и Max Population: 200 
его показатели: 2.635 s, 59/6 ошибок, 18.0 цветов. Он обошёл все другие эксперименты по количеству цветов и ошибок.


# Base config for 2 week

problem constants:
HARD_CONSTRAINT_PENALTY: 10  - the penalty factor for a hard-constraint violation

Genetic Algorithm constants:

POPULATION_SIZE: 100

P_CROSSOVER: 0.9  - probability for crossover

P_MUTATION: 0.1   - probability for mutating an individual

MAX_GENERATIONS: 100

HALL_OF_FAME_SIZE: 5

MAX_COLORS: 23

set the random seed:
RANDOM_SEED:  42

C1 = test without 8:00 - 9:30 results 

C2 = test without 8:00 - 9:30 and 17:20 - 18:50 results

## Results

| Config | MAX_GENERATION | Max Population | Computation Time | N windows |  Best Fitness |
|:------:|:--------------:|:--------------:|:----------------:|:---------:|:-------------:|
|Base    |  100           | 100            | 1.508 s          | 77/12     |   22.0        |
|Base    |  200           | 100            | 3.059 s          | 77/11     |   21.0        |
|Base    |  300           | 100            | 4.578 s          | 77/11     |   21.0        |
|Base    |  100           | 200            | 3.155 s          | 77/13     |   21.0        |
|Base    |  100           | 300            | 4.642 s          | 77/15     |   21.0        |
|C1      |  100           | 100            | 1.488 s          | 53/12     |    22.0       |
|C1      |  200           | 100            | 2.969 s          | 53/5      |   21.0        |
|C1      |  300           | 100            | 4.437 s          | 53/5      |   21.0        |
|C1      |  100           | 200            | 3.128 s          | 53/11     |    21.0       |
|C1      |  100           | 300            | 4.745 s          | 53/13     |   21.0        |
|C2      |  100           | 100            | 1.554 s          | 29/4      |   22.0        |
|C2      |  200           | 100            | 2.971 s          | 29/2      |   21.0        |
|C2      |  300           | 100            | 4.429 s          | 29/3      |   21.0        |
|C2      |  100           | 200            | 3.298 s          | 29/8      |    21.0       | 
|C2      |  100           | 300            | 4.752 s          | 29/12     |    21.0       |

### Conclusion
Параметр MAX_GENERATION влияет на время выполнения программы в худшую сторону и незначительно улучшает результат.
Параметр Max Population при значении равном 200 увеличивает количество окон в расписании и увеличивает время работы программы. При показателе равном 300 показатели ухудшаются относительно Max Population: 200 и базового варианта. Такие результаты могут быть связаны с тем, что в диапазоне 100:300 локальный или глобальный максимум лежит ближе к 100. Увеличивая этот параметр он всё больше отдаляется от оптимального значения.
Лучшим оказался результат при C2, MAX_GENERATION: 200 и Max Population: 100 
его показатели: 2.971 s, 29/2 ошибок, 21.0 цветов. Он обошёл все другие эксперименты по количеству цветов и ошибок.
