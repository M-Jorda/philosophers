# philosophers

The dining philosophers problem in C, from School 42. Philosophers alternate between eating, sleeping and thinking;
each needs two forks to eat, and the simulation stops when one starves. The challenge is to share the forks without
deadlocks or data races.

| Program | Each philosopher is | Forks are protected by |
|---|---|---|
| `philo` | a thread | mutexes |
| `philo_bonus` | a process | semaphores |

## Build and run

```bash
make          # output/philo
make bonus    # output/philo_bonus
./output/philo number_of_philosophers time_to_die time_to_eat time_to_sleep [meals_per_philosopher]
```

Times are in milliseconds. Example: `./output/philo 4 410 200 200 3`
