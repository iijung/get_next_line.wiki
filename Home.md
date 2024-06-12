# fd(file descriptor)
일반 파일, 디렉토리, 소켓, 파이프, FIFO 등 Unix에 존재하는 모든 객체를 파일로 관리하며, 이러한 파일을 참조하는데 사용한다.

파일디스크립터 | 목적 | 스트림 | 할당 시점 | 관련 파일
-- | -- | -- | -- | -- |
0 (STDIN_FILENO) | 표준 입력 | stdin | 자동 할당 (키보드, 파일, 터미널 등) | `/dev/stdin` -> `/proc/self/fd/0` -> `/dev/pts/0`
1 (STDOUT_FILENO) | 표준 출력 | stdout | 자동 할당 (스크린, 데이터베이스 등) | `/dev/stdout` -> `/proc/self/fd/1` -> `/dev/pts/0`
2 (STDERR_FILENO) | 표준 에러 | stderr | 자동 할당 (파일, 터미널 등) | `/dev/stderr` -> `/proc/self/fd/2` -> `/dev/pts/0`
... | 임의의 파일 |   | 파일을 생성하거나 열었을 때 순차적으로 할당 | `/dev/fd/#` -> `/proc/self/fd/#`

## 프로세스 관련 파일
### 열린 파일 목록 확인
```bash
$ ls -l /proc/10125/fd
total 0
lrwx------ 1 iijung iijung 64 Jun 13 01:35 0 -> /dev/pts/0
lrwx------ 1 iijung iijung 64 Jun 13 01:35 1 -> /dev/pts/0
lrwx------ 1 iijung iijung 64 Jun 13 01:35 2 -> /dev/pts/0
lr-x------ 1 iijung iijung 64 Jun 13 01:35 3 -> /home/iijung/tmp.txt

$ cat /proc/10125/fdinfo/3
pos:    4                   # read 시 읽어올 시작 위치
flags:  0100000             # # O_RDONLY + O_LARGEFILE 
mnt_id: 38

$ ls -of -p 10125
COMMAND   PID   USER   FD   TYPE DEVICE SIZE/OFF   NODE NAME
main    10125 iijung  cwd    DIR   8,16     4096 124120 /home/iijung/
main    10125 iijung  rtd    DIR   8,16     4096      2 /
main    10125 iijung  txt    REG   8,16    16184 282367 /home/iijung/main
main    10125 iijung  mem    REG   8,16  2220400  59148 /usr/lib/x86_64-linux-gnu/libc.so.6
main    10125 iijung  mem    REG   8,16   240936  59145 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
main    10125 iijung    0u   CHR  136,0      0t0      3 /dev/pts/0
main    10125 iijung    1u   CHR  136,0      0t0      3 /dev/pts/0
main    10125 iijung    2u   CHR  136,0      0t0      3 /dev/pts/0
main    10125 iijung    3r   REG   8,16       12 289515 /home/iijung/tmp.txt
```

### 최대 열린 파일 제한 확인
- `ulimit`의 open files(-n)에 따라 fd의 최대 값이 제한된다.
- 예를 들면, `ulimit -n 2048` 시 최대 `2048`으로 제한된다.
```bash
# ulimit에 의해 설정된 프로세스 제한
$ cat /proc/10125/limits
Limit                     Soft Limit           Hard Limit           Units
Max cpu time              unlimited            unlimited            seconds
Max file size             unlimited            unlimited            bytes
Max data size             unlimited            unlimited            bytes
Max stack size            8388608              unlimited            bytes
Max core file size        0                    unlimited            bytes
Max resident set          unlimited            unlimited            bytes
Max processes             62674                62674                processes
Max open files            1024                 1048576              files        # fd는 1024로 제한된다.
Max locked memory         65536                65536                bytes
Max address space         unlimited            unlimited            bytes
Max file locks            unlimited            unlimited            locks
Max pending signals       62674                62674                signals
Max msgqueue size         819200               819200               bytes
Max nice priority         0                    0
Max realtime priority     0                    0
Max realtime timeout      unlimited            unlimited            us
```
```bash
# 사용자 프로세스에 적용될 제한
$ ulimit -a
real-time non-blocking time  (microseconds, -R) unlimited
core file size              (blocks, -c) 0
data seg size               (kbytes, -d) unlimited
scheduling priority                 (-e) 0
file size                   (blocks, -f) unlimited
pending signals                     (-i) 62674
max locked memory           (kbytes, -l) 64
max memory size             (kbytes, -m) unlimited
open files                          (-n) 1024
pipe size                (512 bytes, -p) 8
POSIX message queues         (bytes, -q) 819200
real-time priority                  (-r) 0
stack size                  (kbytes, -s) 8192
cpu time                   (seconds, -t) unlimited
max user processes                  (-u) 62674
virtual memory              (kbytes, -v) unlimited
file locks                          (-x) unlimited

# 하드웨어에서 허용한 최대 제한
$ ulimit -aH
real-time non-blocking time  (microseconds, -R) unlimited
core file size              (blocks, -c) unlimited
data seg size               (kbytes, -d) unlimited
scheduling priority                 (-e) 0
file size                   (blocks, -f) unlimited
pending signals                     (-i) 62674
max locked memory           (kbytes, -l) 64
max memory size             (kbytes, -m) unlimited
open files                          (-n) 1048576
pipe size                (512 bytes, -p) 8
POSIX message queues         (bytes, -q) 819200
real-time priority                  (-r) 0
stack size                  (kbytes, -s) unlimited
cpu time                   (seconds, -t) unlimited
max user processes                  (-u) 62674
virtual memory              (kbytes, -v) unlimited
file locks                          (-x) unlimited
```
