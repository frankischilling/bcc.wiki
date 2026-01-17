# System Calls

B provides direct access to Unix system calls, enabling low-level system programming and operating system interaction. This page covers process management, file system operations, system information, and other fundamental system services available in B.

---

## System Calls Overview

B's system call interface provides direct access to Unix kernel services. Functions are prefixed with `b_` in the generated C code and provide a thin wrapper around the underlying Unix system calls.

### Categories of System Calls

**Process Management**: Creating, controlling, and monitoring processes
**File System**: Directory operations, permissions, links
**System Information**: Time, user/group information, system status
**I/O Control**: Terminal and device control
**Process Communication**: Signals, pipes, shared memory

---

## Process Management

### Process Creation

```b
// Create a new process
fork() → process_id or -1
```

**Process Creation Semantics:**
- Child process gets PID > 0, parent gets child PID
- Child inherits open file descriptors
- Child gets separate memory space (copy-on-write)
- Returns 0 in child, child PID in parent

**Example: Simple fork**
```b
auto pid;

pid = fork();
if (pid < 0) {
    printf("fork failed*n");
} else if (pid == 0) {
    // Child process
    printf("child process*n");
    exit(0);
} else {
    // Parent process
    printf("parent: child pid = %d*n", pid);
    wait(0);  // Wait for child
}
```

### Process Execution

```b
// Execute new program
execl(path, arg0, arg1, ..., 0) → -1 (only if error)
execv(path, argv) → -1 (only if error)
```

**Execution Behavior:**
- Completely replaces current process image
- File descriptors remain open (except those marked close-on-exec)
- Environment variables are inherited
- No return on success; returns -1 on failure

**Examples:**
```b
// Execute /bin/ls with arguments
execl("/bin/ls", "ls", "-l", 0);

// Execute program with argument vector
auto argv 3;
execv("/usr/bin/program", argv);
```

### TSS-Compatible `system` Call

Execute a host command line (mirrors the TSS "SYSTEM?" facility):
```b
// Run a TSS-style command line and get its status
auto rc;
rc = system("./rj (w) ident;file");
printf("runjob exit code: %d*n", rc);
```

**Behavior:**
- Converts the B string to a host C string and executes it *without* a shell (simple whitespace split); special chars like `()` and `;` are passed through as ordinary argument text
- Returns the child status from `waitpid` (use `0xFF & (rc >> 8)` for the usual exit code, or just print `rc` for visibility)
- A status of `017700` (`0x7F00`) typically means the command could not be executed (missing or not executable)
- Output goes to the current output unit; add `*n` yourself when building the line so RUNJOB sees end-of-line
- Use `printf` to build dynamic command lines (e.g., options/filenames) before calling `system`

### Calling Fortran / GMAP Subroutines: `callf`

Use `callf` to reach Fortran or GMAP routines for features B lacks (e.g., floating point). Signature:
```b
callf(name, a1, a2, ..., a10)  /* name is a B string */
```

**Rules and constraints (from the original B manual):**
- Call-by-value pitfall: scalars must be passed by address (`&x`), since Fortran expects pointers. Vectors/strings are already addresses.
- No constants allowed directly: `&0` is invalid; use a temporary (`t=0; callf("ftime", &t)`).
- Fortran floating-point return values cannot be delivered in-register; pass an output slot by address instead.
- `callf` is not free: there is overhead converting calling sequences; tiny GMAP shims can help performance.

**Symbol resolution and names:**
- The runtime looks up `name` in the current process with `dlsym`, then tries `name_` to match common Fortran symbol mangling.
- Returns the raw function return value as a B word, or `-1` if the symbol cannot be resolved.
- Set `B_CALLF_LIB` to a `:`-separated list of shared libraries to auto-`dlopen` (RTLD_GLOBAL) before lookup, e.g. `B_CALLF_LIB=./libfswap.so`.

**Supplying real Fortran routines (example with gfortran):**
1. Create `shim.f90`:
   ```fortran
         subroutine sin2(x,y)
         real(8) x
         integer(8) y
         y = nint(sin(x) * 10000.0d0)   ! scale to keep within B's 16-bit print range
         return
         end

         subroutine itimez(t)
         integer(8) t
         integer values(8)
         call date_and_time(values=values)
         t = values(5)*100 + values(6)  ! HHMM fits in signed 16-bit B print
         return
         end
   ```
2. Build a shared lib: `gfortran -shared -fPIC shim.f90 -o libtssshim.so`.
3. Run your B program with `B_CALLF_LIB=./libtssshim.so ./a.out` (or export it) so `callf` can find `sin2`/`itimez` via `dlsym`.

**Example: swap via Fortran-style interface (works for C/Fortran routines that swap two integers)**  
Fortran stub (or equivalent C shim with the same argument convention):
```fortran
      subroutine fswap(a,b)
      integer a,b,t
      t = a
      a = b
      b = t
      return
      end
```

B caller:
```b
main() {
    auto a, b;
    a = 3; b = 7;
    flip(&a, &b);
    printf("%d %d*n", a, b);
}

flip(x, y) {
    callf("fswap", x, y);   /* pass addresses */
}
```

### Process Waiting

```b
// Wait for child process
wait(status) → child_pid or -1
```

**Wait Semantics:**
- Blocks until child terminates
- `status` receives exit status (if not 0)
- Returns child PID or -1 on error
- Multiple children: waits for any one

**Exit Status Handling:**
```b
auto status;
auto child_pid;

child_pid = wait(&status);
if (child_pid > 0) {
    if (status == 0) {
        printf("child %d exited normally*n", child_pid);
    } else {
        printf("child %d exited with status %d*n", child_pid, status);
    }
}
```

### Process Termination

```b
// Terminate current process
exit(status) → does not return
```

**Exit Behavior:**
- Immediate termination
- Status code passed to parent via wait()
- Open files are closed
- Child processes may become orphans

---

## File System Operations

### Directory Navigation

```b
// Change current working directory
chdir(path) → 0 or -1
```

**Directory Operations:**
```b
// Change to home directory
if (chdir("/usr/me") < 0) {
    printf("cannot change to home directory*n");
}

// Change to parent directory
chdir("..");

// Change to subdirectory
chdir("documents");
```

### Directory Creation

```b
// Create new directory
makdir(path, mode) → 0 or -1
```

**Directory Creation:**
```b
// Create directory with permissions
if (makdir("my_dir", 0755) < 0) {
    printf("cannot create directory*n");
}
```

### File Permissions

```b
// Change file permissions
chmod(path, mode) → 0 or -1

// Change file ownership
chown(path, uid) → 0 or -1
```

**Permission Modes:**
- Unix permission format
- `017` = `---x--x--x` (execute for user/group/other)
- `077` = `rwxrwxrwx` (read/write/execute for all)

**Examples:**
```b
// Make file executable
chmod("program.b", 0755);

// Make file readable by all
chmod("data.txt", 0644);
```

### File Linking

```b
// Create hard link
link(old_path, new_path) → 0 or -1

// Remove file (unlink)
unlink(path) → 0 or -1
```

**Link Operations:**
```b
// Create backup link
if (link("important.txt", "important.txt.bak") < 0) {
    printf("cannot create backup link*n");
}

// Remove temporary file
unlink("temp.tmp");
```

---

## System Information

### Time Functions

```b
// Get current time
time(buffer) → seconds_since_epoch or -1
```

**Time Representation:**
- Returns seconds since Unix epoch (January 1, 1970)
- `buffer` receives time value (if provided)
- Used for timestamps and time calculations

**Examples:**
```b
auto current_time;

current_time = time(0);
printf("current time: %d seconds since epoch*n", current_time);

// Get time into buffer
auto time_buf 2;
time(time_buf);
printf("time in buffer: %d %d*n", time_buf[0], time_buf[1]);
```

### Formatted Time

```b
// Convert time to string
ctime(time_val) → time_string_pointer
```

**Time Formatting:**
- Converts seconds since epoch to readable string
- Returns pointer to static string buffer
- Format: "Day Mon DD HH:MM:SS YYYY"

**Examples:**
```b
auto now;
auto time_str;

now = time(0);
time_str = ctime(now);
printf("current time: %s", time_str);
```

### User Information

```b
// Get user ID
getuid() → user_id
```

**User ID:**
- Returns numeric user ID of current process
- Used for permission checking and user identification
- Root user typically has UID 0

**Examples:**
```b
auto uid = getuid();
printf("current user ID: %d*n", uid);

if (uid == 0) {
    printf("running as root*n");
} else {
    printf("running as regular user*n");
}
```

---

## I/O Control

### Terminal Control

```b
// Get terminal parameters
gtty(fd, buffer) → 0 or -1

// Set terminal parameters
stty(fd, buffer) → 0 or -1
```

**Terminal Parameters:**
- Control terminal I/O modes
- Set raw/cooked input modes
- Configure echo, line editing, etc.
- `buffer` contains terminal control structure

**Examples:**
```b
auto tty_buf 3;  // Terminal parameter buffer

// Get current terminal settings
if (gtty(0, tty_buf) == 0) {
    // Modify settings (example: disable echo)
    tty_buf[0] = tty_buf[0] & ~ECHO;

    // Set new terminal settings
    stty(0, tty_buf);
}
```

### Signal Handling

```b
// Send signal to process
kill(pid, signal) → 0 or -1

// Set signal handler (limited in B)
intr(vector) → 0 or -1
```

**Signals:**
- `1`: SIGHUP (hangup)
- `2`: SIGINT (interrupt - ^C)
- `3`: SIGQUIT (quit - ^\)
- `9`: SIGKILL (kill - cannot be caught)
- `15`: SIGTERM (terminate)

**Examples:**
```b
// Send interrupt signal
if (kill(child_pid, 2) < 0) {
    printf("cannot send signal*n");
}

// Terminate process gracefully
kill(process_pid, 15);
```

---

## Advanced Process Control

### Process Groups

B provides limited process group control through system calls.

**Process Group Functions:**
```b
// Set process group (if supported)
setpgrp() → 0 or -1
```

### Inter-Process Communication

While B has limited built-in IPC, system calls provide access to Unix IPC mechanisms.

**Available IPC:**
- Pipes (through file descriptors)
- Signals (basic communication)
- Exit status (parent-child communication)

---

## System Status and Information

### System Statistics

```b
// Get file status
stat(path, buffer) → 0 or -1
fstat(fd, buffer) → 0 or -1
```

**Status Information:**
- File size, permissions, modification time
- Device and inode information
- User and group ownership

**Examples:**
```b
auto stat_buf 20;

if (stat("myfile.txt", stat_buf) == 0) {
    printf("file exists*n");
    // stat_buf contains file information
} else {
    printf("file not found*n");
}
```

---

## Complete Examples

### Command Execution

```b
// Execute command and wait for completion
execute_command(command) {
    auto pid;

    pid = fork();
    if (pid < 0) {
        printf("fork failed*n");
        return -1;
    }

    if (pid == 0) {
        // Child process
        execl("/bin/sh", "sh", "-c", command, 0);
        printf("exec failed*n");
        exit(1);
    } else {
        // Parent process
        auto status;
        auto child_pid = wait(&status);
        return status;
    }
}

// Usage
auto result = execute_command("ls -l");
if (result == 0) {
    printf("command succeeded*n");
} else {
    printf("command failed with status %d*n", result);
}
```

### File Backup System

```b
// Create timestamped backup
backup_file(filename) {
    auto timestamp;
    auto backup_name 100;

    // Get current time
    timestamp = time(0);

    // Create backup filename
    sprintf(backup_name, "%s.%d", filename, timestamp);

    // Create hard link backup
    if (link(filename, backup_name) == 0) {
        printf("backup created: %s*n", backup_name);
        return 0;
    } else {
        printf("backup failed*n");
        return -1;
    }
}

// Usage
backup_file("important.dat");
```

### Process Pipeline

```b
// Simple pipeline: ls | wc -l
create_pipeline() {
    auto pipe_fd 2;
    auto pid1, pid2;

    // Create pipe
    if (pipe(pipe_fd) < 0) {
        printf("pipe failed*n");
        return -1;
    }

    // Fork first child (ls)
    pid1 = fork();
    if (pid1 == 0) {
        // First child: ls
        close(1);              // Close stdout
        dup(pipe_fd[1]);       // Dup write end to stdout
        close(pipe_fd[0]);     // Close read end
        close(pipe_fd[1]);

        execl("/bin/ls", "ls", 0);
        exit(1);
    }

    // Fork second child (wc)
    pid2 = fork();
    if (pid2 == 0) {
        // Second child: wc -l
        close(0);              // Close stdin
        dup(pipe_fd[0]);       // Dup read end to stdin
        close(pipe_fd[0]);     // Close read end
        close(pipe_fd[1]);     // Close write end

        execl("/usr/bin/wc", "wc", "-l", 0);
        exit(1);
    }

    // Parent: close pipe and wait
    close(pipe_fd[0]);
    close(pipe_fd[1]);

    wait(0);  // Wait for first child
    wait(0);  // Wait for second child

    return 0;
}
```

### Directory Tree Walker

```b
// Recursively process directory tree
process_directory(path, level) {
    auto fd;
auto entry 100;
auto full_path 200;

    // Indent based on level
    auto i = 0;
    while (i < level) {
        printf("  ");
        i =+ 1;
    }
    printf("%s/*n", path);

    // Change to directory
    if (chdir(path) < 0) {
        printf("cannot enter directory %s*n", path);
        return;
    }

    // Open current directory for reading
    fd = open(".", 0);
    if (fd < 0) {
        printf("cannot open directory*n");
        return;
    }

    // Read directory entries (simplified)
    while (get_dir_entry(fd, entry) == 0) {
        if (entry[0] == `.') continue;  // Skip . and ..

        // Check if it's a directory
        auto stat_buf 20;
        if (stat(entry, stat_buf) == 0) {
            // If directory bit is set
            if (stat_buf[2] & 040000) {
                // Recurse into subdirectory
                process_directory(entry, level + 1);

                // Return to parent
                chdir("..");
            } else {
                // Print file
                auto j = 0;
                while (j < level + 1) {
                    printf("  ");
                    j =+ 1;
                }
                printf("%s*n", entry);
            }
        }
    }

    close(fd);
}

// Helper function (simplified directory reading)
get_dir_entry(fd, buffer) {
    // This is a simplified version
    // Real implementation would read directory entries
    // For now, just return empty to avoid infinite loop
    return -1;
}

// Usage
process_directory("/usr", 0);
```

### Daemon Process

```b
// Create background daemon process
become_daemon() {
    auto pid;

    // Fork to create background process
    pid = fork();
    if (pid < 0) {
        printf("fork failed*n");
        return -1;
    }

    if (pid > 0) {
        // Parent exits
        exit(0);
    }

    // Child continues as daemon

    // Create new session
    setsid();

    // Change to root directory
    chdir("/");

    // Close standard file descriptors
    close(0);
    close(1);
    close(2);

    // Redirect to /dev/null
    open("/dev/null", 0);  // stdin
    open("/dev/null", 1);  // stdout
    open("/dev/null", 1);  // stderr

    // Daemon is now running
    // Continue with daemon work...

    return 0;
}

// Usage
if (become_daemon() == 0) {
    // Daemon main loop
    while (1) {
        // Do daemon work
        sleep(60);
    }
}
```

---

## Function Reference

### Process Management
| Function | Signature | Description |
|----------|-----------|-------------|
| `fork` | `() → pid/-1` | Create new process |
| `execl` | `(path, ...) → -1` | Execute with arg list |
| `execv` | `(path, argv) → -1` | Execute with arg vector |
| `wait` | `(status) → pid/-1` | Wait for child process |
| `exit` | `(status) → noreturn` | Terminate current process |

### File System
| Function | Signature | Description |
|----------|-----------|-------------|
| `chdir` | `(path) → 0/-1` | Change directory |
| `makdir` | `(path, mode) → 0/-1` | Create directory |
| `chmod` | `(path, mode) → 0/-1` | Change permissions |
| `chown` | `(path, uid) → 0/-1` | Change ownership |
| `link` | `(old, new) → 0/-1` | Create hard link |
| `unlink` | `(path) → 0/-1` | Remove file |

### System Information
| Function | Signature | Description |
|----------|-----------|-------------|
| `time` | `(buffer) → time/-1` | Get current time |
| `ctime` | `(time) → string` | Format time string |
| `getuid` | `() → uid` | Get user ID |

### I/O Control
| Function | Signature | Description |
|----------|-----------|-------------|
| `gtty` | `(fd, buf) → 0/-1` | Get terminal params |
| `stty` | `(fd, buf) → 0/-1` | Set terminal params |
| `kill` | `(pid, sig) → 0/-1` | Send signal |
| `intr` | `(vector) → 0/-1` | Set interrupt vector |

### Status Functions
| Function | Signature | Description |
|----------|-----------|-------------|
| `stat` | `(path, buf) → 0/-1` | Get file status |
| `fstat` | `(fd, buf) → 0/-1` | Get file status by fd |

---

## Error Handling

### System Call Errors

All system calls return -1 on error and set an error code that can be retrieved.

**Common Error Conditions:**
- `EPERM`: Operation not permitted
- `ENOENT`: No such file or directory
- `ESRCH`: No such process
- `EINTR`: Interrupted system call
- `EIO`: I/O error
- `ENXIO`: No such device or address
- `E2BIG`: Argument list too long
- `ENOEXEC`: Exec format error
- `EBADF`: Bad file descriptor
- `ECHILD`: No child processes
- `EAGAIN`: Try again
- `ENOMEM`: Out of memory
- `EACCES`: Permission denied
- `EFAULT`: Bad address
- `ENOTBLK`: Block device required
- `EBUSY`: Device or resource busy
- `EEXIST`: File exists
- `EXDEV`: Cross-device link
- `ENODEV`: No such device
- `ENOTDIR`: Not a directory
- `EISDIR`: Is a directory
- `EINVAL`: Invalid argument
- `ENFILE`: File table overflow
- `EMFILE`: Too many open files
- `ENOTTY`: Not a typewriter
- `ETXTBSY`: Text file busy
- `EFBIG`: File too large
- `ENOSPC`: No space left on device
- `ESPIPE`: Illegal seek
- `EROFS`: Read-only file system
- `EMLINK`: Too many links
- `EPIPE`: Broken pipe
- `EDOM`: Math argument out of domain
- `ERANGE`: Math result not representable

### Error Checking Patterns

```b
// Check system call result
auto result = fork();
if (result < 0) {
    printf("system call failed*n");
    // Handle error
}

// Check file operation
if (open("file.txt", 0) < 0) {
    printf("cannot open file*n");
    return 1;
}

// Check process operation
if (kill(pid, 15) < 0) {
    printf("cannot kill process*n");
}
```

---

## Performance Considerations

### System Call Overhead

**Minimizing System Calls:**
- Use buffered I/O when possible
- Batch operations where feasible
- Cache frequently accessed information
- Use appropriate I/O buffer sizes

**Efficient Patterns:**
```b
// Efficient: buffer I/O operations
auto buffer 4096;
read_large_file(buffer, 4096);

// Less efficient: many small operations
auto c;
while ((c = getc(fd)) >= 0) {
    process_char(c);
}
```

### Resource Management

**File Descriptor Limits:**
- System limits on open files per process
- Close unused descriptors promptly
- Use appropriate resource cleanup

**Process Limits:**
- Avoid creating too many processes
- Clean up child processes with wait()
- Handle process hierarchy carefully

---

## Security Considerations

### Privilege Management

**Running with Elevated Privileges:**
```b
if (getuid() == 0) {
    // Running as root - be careful!
    // Validate all inputs
    // Check permissions carefully
    // Minimize privileged operations
}
```

### Safe System Call Usage

**Input Validation:**
```b
// Validate paths before use
safe_chdir(path) {
    // Check path doesn't contain dangerous elements
    if (strstr(path, "..") != 0) {
        printf("dangerous path*n");
        return -1;
    }

    return chdir(path);
}
```

**Resource Limits:**
```b
// Prevent resource exhaustion
limited_fork() {
    static auto child_count = 0;

    if (child_count >= 10) {
        printf("too many children*n");
        return -1;
    }

    auto pid = fork();
    if (pid > 0) {
        child_count =+ 1;
    }

    return pid;
}
```

---

## See Also

- [B Programming Language Reference](B_LANGUAGE.md)
- [Runtime Library](WIKI_RUNTIME_LIBRARY.md)
- [File I/O](WIKI_FILE_IO.md)
- [I/O Functions](WIKI_IO_FUNCTIONS.md)
- [String Operations](WIKI_STRING_OPERATIONS.md)
- [Examples](WIKI_EXAMPLES.md)
