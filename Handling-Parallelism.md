Faço questão de reforçar que as classes `HourGlass` e `Alarm` 

1. Avoid Global State
Issue: Global variables may not be shared between processes, leading to inconsistent states.
Solution: Use shared memory objects from the multiprocessing module like Value or Array for sharing data between processes.

2. Use if __name__ == "__main__": Guard
Issue: Failing to use this guard can lead to the script being executed multiple times, causing issues like spawning excessive processes.
Solution: Always protect the entry point of your program with if __name__ == "__main__":.
