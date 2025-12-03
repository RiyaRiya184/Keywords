#program 3
#include <stdio.h>
#include <unistd.h>

int main() {
    pid_t pid = fork();   // create child

    if (pid < 0) {
        printf("Fork failed\n");
    } else {
        // both parent and child execute this block
        printf("Process ID: %d\n", getpid());
    }

    return 0;
}


#include <stdio.h>
#include <unistd.h>

int main() {
    pid_t pid = fork();      // create child

    if (pid < 0) {
        printf("Fork failed\n");
    }
    else if (pid == 0) {
        // Child process code
        printf("Child Process (PID: %d)\n", getpid());
        printf("Child is executing its own code.\n");
    }
    else {
        // Parent process code
        printf("Parent Process (PID: %d)\n", getpid());
        printf("Parent is executing different code.\n");
    }

    return 0;
}



#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();

    if (pid < 0) {
        printf("Fork failed\n");
    }
    else if (pid == 0) {
        // Child process
        printf("Child (PID: %d) is running...\n", getpid());
        sleep(2);   // simulate some work
        printf("Child finished its task.\n");
    }
    else {
        // Parent process
        wait(NULL);  // parent waits for child to finish
        printf("Parent (PID: %d) waited. Child is done.\n", getpid());
    }

    return 0;
}
