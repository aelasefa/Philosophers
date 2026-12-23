# Philosophers

A C concurrency simulation of the dining philosophers problem for the 1337 / 42 Network curriculum. Each philosopher is a POSIX thread, sharing forks represented by mutexes. The simulation illustrates resource contention, synchronization, timing and starvation.

## Build and run

```sh
git clone https://github.com/aelasefa/Philosophers.git
cd Philosophers
make
./philo/philo 5 800 200 200 3
```

The root Makefile delegates to the `philo/` directory; the binary is located at `philo/philo`.

```text
./philo/philo number_of_philosophers time_to_die time_to_eat time_to_sleep [meals]
```

Times are in milliseconds. With the optional meal target, the simulation ends when the configured target is reached by every philosopher or a philosopher dies. Without a target, stop it manually if it continues indefinitely. Try a one-philosopher scenario with `./philo/philo 1 200 100 100`.

## Design

- `philo/philo.c`: initialization, philosopher and monitor threads, joins.
- `philo/init.c`: shared state and mutex initialization.
- `philo/philo_routine.c`, `actions.c`, `lock_forks.c`: lifecycle and resource acquisition/release.
- `philo/monitor.c`: death and completion checks.
- `philo/parse.c`, `philo_utils*.c`: arguments, timing, cleanup.
- `philo/philo.h`: shared and per-philosopher structures.

Shared state includes meal counts, last-meal timestamps, fork mutexes and logging/termination locks. This implementation is intended to demonstrate concurrency concepts, not to claim prevention of starvation for arbitrary time constraints.

Use `make fclean` to clean up.
