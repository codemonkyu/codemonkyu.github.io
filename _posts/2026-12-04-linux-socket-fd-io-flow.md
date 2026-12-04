---
title: "리눅스 소켓과 FD, read()와 send() 한 번이 커널을 지나가는 길"
date: 2026-12-04 17:36:15 +0900
categories: ["Cloud & Infrastructure", "Linux"]
tags: ["linux", "socket", "file-descriptor", "syscall", "page-cache", "tcp"]
---

`read(fd, buf, len)`은 너무 익숙해서 오히려 안을 들여다볼 일이 없다. 파일을 읽을 때도, 소켓에서 데이터를 받을 때도 똑같이 생겼다. 그런데 같은 함수인데 하나는 디스크를 기다리고, 하나는 상대방이 보내주기를 기다린다. 그 차이가 어디서 갈리는지 한 번은 정리해 두고 싶었다.

이 글은 리눅스 서버를 운영하거나 네트워크 서버 코드를 만지는 사람을 위한 글이다. `Too many open files`를 본 적은 있는데 fd가 정확히 뭔지 설명하기는 애매하거나, `write()`가 성공했는데 왜 데이터가 디스크에 없는지 궁금했다면 도움이 될 거다. 나는 케이스를 보다가 `ulimit -n`과 소켓 개수가 같이 움직이는 걸 보고 "소켓이 왜 fd를 먹지?"에서 출발했다.

## 한 문장 정의 + 두 줄 요약

fd(file descriptor)는 프로세스가 커널 안의 객체를 부를 때 쓰는 번호표이고, 소켓은 그 번호표 뒤에 붙은 객체 중 하나다.

- 앱은 객체를 직접 만지지 못한다. fd 번호를 syscall에 넘기면 커널이 대신 찾아서 처리한다.
- 파일이든 소켓이든 앱이 실제로 주고받는 상대는 커널 버퍼다. 디스크나 NIC와의 전송은 커널이 따로 한다.

## 왜 fd라는 번호가 필요한가

앱이 커널 메모리를 직접 건드릴 수 있다면 어떻게 될까. 다른 프로세스의 소켓 버퍼를 읽을 수도 있고, TCP 상태를 망가뜨릴 수도 있다. 그래서 커널은 객체를 자기 쪽에 두고, 앱에게는 정수 하나만 준다. 앱이 "3번 읽어줘"라고 하면 커널이 그 프로세스의 fd 테이블에서 3번이 뭔지 찾아본다. 테이블에 없는 번호면 `EBADF`로 끝난다.

번호로만 다루니까 덤으로 얻는 게 있다. 파일, 소켓, 파이프, 터미널, epoll 인스턴스가 전부 fd다. 그래서 `read`, `write`, `close`라는 같은 함수 세트로 다 다룰 수 있다. "everything is a file"이라는 말이 실제로 구현되는 지점이 여기다.

fd는 프로세스마다 따로 매겨진다. A 프로세스의 fd 4와 B 프로세스의 fd 4는 완전히 다른 객체일 수 있다. 0, 1, 2는 stdin, stdout, stderr로 예약되어 있고, 새 fd는 비어 있는 번호 중 가장 작은 걸 받는다.

## fd 뒤에는 세 단계가 있다

```text
프로세스 fd 테이블          open file description             실제 객체
(프로세스마다 따로)          (struct file)
┌────┬──────────┐        ┌─────────────────────┐
│ 0  │ ─────────────────→│ tty                 │──→ 터미널
│ 1  │ ─────────────────→│ tty                 │
│ 2  │ ─────────────────→│ tty                 │
│ 3  │ ─────────────────→│ offset=1024, RDONLY │──→ inode (/var/log/app.log)
│ 4  │ ─────────────────→│ O_NONBLOCK          │──→ struct socket → TCP sock
└────┴──────────┘        └─────────────────────┘
```

가운데 `struct file`에는 지금 어디까지 읽었는지(offset), 어떤 옵션으로 열었는지, 몇 군데서 참조하는지가 들어 있다. 그리고 중요한 게 하나 더 있다. 이 객체를 실제로 처리할 함수 목록인 `f_op`다. 일반 파일이면 ext4 함수가, 소켓이면 TCP 함수가 여기 걸려 있다.

이 구조 때문에 생기는 동작이 몇 가지 있다.

- `fork()`하면 부모와 자식이 같은 `struct file`을 가리킨다. 그래서 offset도 공유한다.
- 셸의 `> out.txt`는 `dup2()`로 1번 칸이 파일의 `struct file`을 가리키게 바꾸는 것이다.
- `close(fd)`는 참조 카운트를 하나 줄일 뿐이다. 0이 되어야 진짜로 해제되고, 소켓이면 그때 FIN이 나간다.

## 공통 경로: 앱 호출 → syscall → FD 참조 → 종류별 분기

`read(4, buf, 4096)` 한 번이 커널에 들어가는 과정은 파일이든 소켓이든 앞부분이 같다.

![read(4, buf, 4096) 한 번이 커널에 들어가는 길](/assets/img/posts/linux-socket-fd-io-flow/01.gif)
_앱은 fd 번호만 넘기고, 커널이 fd 테이블에서 객체를 찾아 f_op로 종류별 함수를 고른다_

1. 앱이 `read(4, buf, 4096)`을 호출한다.
2. libc 래퍼가 레지스터에 syscall 번호(x86_64에서 read는 0)와 인자를 넣고 `syscall` 명령을 실행한다. CPU가 user mode에서 kernel mode로 넘어간다.
3. 커널이 `sys_read()`로 들어와서 현재 프로세스의 fd 테이블(`current->files`)에서 4번 칸을 찾는다. 그 칸이 가리키는 `struct file`을 얻는다.
4. `file->f_op->read_iter`를 호출한다. 4번이 소켓이면 `sock_read_iter`를 거쳐 TCP로, 일반 파일이면 `ext4_file_read_iter` 같은 파일시스템 코드로 간다.

앱 입장에서는 언제나 `read(fd)` 하나다. 갈림길은 4단계의 함수 포인터 하나다. 여기서부터 파일 I/O와 네트워크 I/O가 완전히 다른 길을 간다.

## 파일 Read: page cache에 있으면 바로, 없으면 디스크까지

![파일 Read 흐름](/assets/img/posts/linux-socket-fd-io-flow/02.gif)
_page cache hit이면 메모리 복사로 끝나고, miss일 때만 block layer와 드라이버를 거쳐 디스크를 읽는다_

파일 읽기의 중심은 page cache다. 커널은 디스크에서 읽은 내용을 메모리에 페이지 단위로 남겨둔다.

- 읽을 위치의 페이지가 page cache에 있으면, 즉 hit이면 `copy_to_user`로 앱 버퍼에 복사하고 끝난다. 디스크는 건드리지도 않는다.
- 없으면, 즉 miss면 빈 페이지를 잡고 block layer에 읽기 요청(bio)을 만든다. I/O 스케줄러를 거쳐 NVMe 드라이버가 SSD에 명령을 보낸다. 그동안 앱 프로세스는 잠들어 있다(`ps`에서 `D` 상태로 보이는 그것).
- SSD가 DMA로 page cache를 직접 채우고 인터럽트로 완료를 알린다. 커널이 앱을 깨워 버퍼로 복사해준다.

순차로 읽는 것처럼 보이면 커널이 뒤쪽 페이지까지 미리 읽어둔다(readahead). 그래서 큰 파일을 처음부터 읽을 때 대부분의 `read()`는 hit가 된다.

핵심은 디스크 I/O를 시작하는 쪽이 앱이라는 점이다. 앱이 읽어달라고 하기 전에는 아무 일도 일어나지 않는다.

## 파일 Write: page cache에 쓰고 바로 돌아온다

![파일 Write 흐름](/assets/img/posts/linux-socket-fd-io-flow/03.gif)
_write()는 page cache에 복사하고 dirty로 표시한 직후 돌아온다. 디스크 기록은 나중에 writeback 스레드가 한다_

쓰기도 page cache를 거친다. 다른 건 돌아오는 시점이다.

1. `copy_from_user`로 앱 데이터를 page cache에 복사한다.
2. 해당 페이지를 dirty로 표시한다.
3. `write()`가 성공으로 돌아온다. 이 시점에 디스크에는 아무것도 없다.
4. 나중에 커널의 flusher 스레드가 오래된 dirty 페이지를 모아 디스크로 내린다.

"나중에"가 언제냐는 sysctl로 정해진다. `vm.dirty_expire_centisecs`(기본 3000, 즉 30초)보다 오래 dirty였던 데이터는 다음 flusher가 깨어날 때 내려간다. flusher는 `vm.dirty_writeback_centisecs`(기본 500, 5초)마다 깨어난다. dirty 양이 `dirty_background_ratio`를 넘으면 백그라운드 기록이 시작되고, `dirty_ratio`까지 차면 쓰는 프로세스가 직접 기록을 떠안으면서 느려진다.

그래서 `write()` 성공은 "커널에 맡겼다"는 뜻이지 "디스크에 썼다"는 뜻이 아니다. 전원이 나가도 남아 있어야 하는 데이터라면 `fsync(fd)`로 기록 완료를 기다려야 한다. DB가 커밋마다 fsync를 부르는 이유가 이거다.

## 네트워크 Receive: 데이터는 recv() 전에 이미 와 있다

![네트워크 Receive 흐름](/assets/img/posts/linux-socket-fd-io-flow/04.gif)
_패킷은 NIC → NAPI → IP → TCP를 거쳐 소켓 recv buffer에 먼저 쌓이고, recv()는 거기서 꺼내기만 한다_

수신은 경로가 둘로 나뉜다. 그리고 첫 번째 경로는 앱이 recv()를 부르든 말든 돌아간다.

패킷 쪽 경로는 이렇다.

1. NIC가 패킷을 DMA로 RX ring 메모리에 쓰고 인터럽트를 올린다.
2. 인터럽트 한 번 뒤로는 NAPI가 softirq에서 폴링으로 패킷을 몰아서 꺼낸다. 패킷마다 인터럽트를 받으면 고속 NIC에서 CPU가 인터럽트 처리만 하다 끝나기 때문이다.
3. 패킷은 `sk_buff`에 담겨 IP 계층을 거쳐 TCP로 올라간다. TCP는 `(src IP, src port, dst IP, dst port)`로 이 패킷의 주인 소켓을 찾는다. 순서를 맞추고 ACK를 보낸다.
4. 데이터를 그 소켓의 recv buffer에 넣고, 기다리던 프로세스나 epoll을 깨운다.

앱 쪽 경로는 짧다. `recv()`가 `tcp_recvmsg`를 부르고, recv buffer에 데이터가 있으면 복사해서 돌아온다. 비어 있으면 blocking 소켓은 잠들고, non-blocking 소켓은 바로 `EAGAIN`을 돌려준다. 버퍼에서 데이터를 꺼낸 만큼 TCP receive window가 넓어지고, 그게 상대에게 "더 보내도 된다"는 신호가 된다.

파일 Read와 결정적으로 다른 점이 여기 있다. 데이터를 보내는 시점은 상대방이 정한다. 앱은 언제 올지 모른다. 그래서 수만 개 연결을 다루는 서버는 "어느 소켓에 데이터가 왔는지 알려줘"라는 통지 장치, 즉 epoll이 꼭 필요하다.

## 네트워크 Send: 소켓 버퍼에 넣으면 send()는 끝난다

![네트워크 Send 흐름](/assets/img/posts/linux-socket-fd-io-flow/05.gif)
_send()는 send buffer에 복사한 직후 돌아오고, 실제 전송은 TCP가 윈도우에 맞춰 한다. ACK가 와야 버퍼에서 지운다_

송신은 파일 Write와 닮았다.

1. `tcp_sendmsg`가 앱 데이터를 `sk_buff`로 복사해 send buffer에 넣는다.
2. 여기서 `send()`가 돌아온다. 상대는 아직 아무것도 받지 못했다.
3. TCP가 혼잡 윈도우(cwnd)와 상대의 receive window가 허락하는 만큼만 세그먼트를 만든다.
4. IP 헤더를 붙이고 라우팅으로 나갈 인터페이스를 정한 뒤 qdisc에서 순서를 기다린다.
5. 드라이버가 TX ring에 적어두면 NIC가 DMA로 읽어 선로로 내보낸다.
6. 상대의 ACK가 돌아오면 그만큼 send buffer에서 지운다. ACK가 안 오면 버퍼에 남아 있는 데이터로 재전송한다.

send buffer가 가득 차 있으면 blocking 소켓은 자리가 날 때까지 잠들고, non-blocking 소켓은 `EAGAIN`을 받는다. 상대가 느리게 읽으면 상대 receive window가 줄고, 내 send buffer가 차고, 결국 내 `send()`가 막힌다. TCP 흐름 제어가 앱까지 전달되는 경로다.

## 네 경로 한눈에 비교

| | 파일 Read | 파일 Write | 네트워크 Receive | 네트워크 Send |
|---|---|---|---|---|
| 중간 커널 버퍼 | page cache | page cache | socket recv buffer | socket send buffer |
| I/O를 시작하는 쪽 | 앱 요청 | 커널 writeback | 상대방 | TCP 흐름·혼잡 제어 |
| 앱이 기다리는 경우 | cache miss | 거의 없음 (dirty 과다 시 throttle) | 버퍼가 비었을 때 | 버퍼가 가득 찼을 때 |
| syscall이 돌아오는 시점 | 앱 버퍼 복사 후 | page cache 복사 직후 | 앱 버퍼 복사 후 | send buffer 복사 직후 |
| 진짜 완료 확인 | 반환 시 완료 | `fsync()` | 반환 시 완료 | 상대 ACK (앱은 직접 못 봄) |
| 하드웨어 쪽 | 디스크, NVMe | 디스크 | NIC RX ring | NIC TX ring |

표를 세로로 읽으면 패턴이 보인다. 네 경우 모두 앱은 커널 버퍼하고만 데이터를 주고받는다. 하드웨어와의 전송은 커널이 DMA로 따로 한다. 그리고 Write와 Send는 "커널에 맡긴 시점"에 돌아온다.

## 직접 확인해 보기

흐름을 눈으로 보려면 아래 명령이 편하다. 리눅스 서버에서 돌려보면 된다.

```bash
# 프로세스가 가진 fd와 각 fd가 가리키는 대상 (socket:[inode] 형태로 소켓이 보인다)
$ ls -l /proc/$(pgrep -n nginx)/fd

# syscall 단위로 흐름 보기: fd 번호가 인자로 넘어가는 게 보인다
$ strace -f -e trace=socket,connect,sendto,recvfrom,read,write curl -s https://example.com -o /dev/null

# 소켓별 recv/send buffer에 쌓인 양 (Recv-Q, Send-Q)
$ ss -tnm

# page cache와 dirty 양
$ grep -E '^(Cached|Dirty|Writeback):' /proc/meminfo

# fd 상한: 프로세스당 / 시스템 전체 사용량
$ ulimit -n
$ cat /proc/sys/fs/file-nr
```

`ss -tnm`의 `Recv-Q`가 계속 쌓여 있다면 데이터는 도착했는데 앱이 `recv()`를 못 따라가고 있다는 뜻이다. `Send-Q`가 쌓여 있다면 상대가 느리게 받고 있거나 네트워크가 막혀 있다는 뜻이다. 위 그림에서 어느 버퍼가 차 있는지를 바로 보여주는 지표라 장애 볼 때 가장 먼저 찍어보게 된다.

## 흔한 오해

`write()`가 성공했으니 디스크에 있다고 생각하기 쉽다. 나도 처음엔 그랬다. 위에서 봤듯 page cache에 들어간 것뿐이다. 전원 장애에서 살아남아야 하면 `fsync()`가 필요하다.

`send()`가 성공했으니 상대가 받았다는 것도 같은 착각이다. send buffer에 들어간 것뿐이고, 상대가 받았는지는 TCP ACK로만 알 수 있다. 앱 레벨에서 확실히 하려면 응답 메시지를 받는 수밖에 없다.

일반 파일에 `O_NONBLOCK`을 걸면 디스크 대기를 피할 수 있을 것 같지만 효과가 없다. 리눅스 man page에도 일반 파일과 블록 디바이스에는 이 플래그가 영향을 주지 않는다고 적혀 있다. 일반 파일 fd를 epoll에 등록하려 하면 `EPERM`이 돌아온다. 파일 I/O를 비동기로 다루려면 `io_uring` 같은 다른 도구가 필요하다.

`Too many open files`(EMFILE)는 파일만 많이 열어서 생기는 게 아니다. 소켓 하나가 fd 하나를 쓰기 때문에, 연결이 많은 서버에서는 소켓 때문에 먼저 상한에 닿는다.

## 요약

fd는 커널 객체를 부르는 번호이고, `read`/`write` 같은 syscall은 그 번호로 객체를 찾은 뒤 `f_op`로 파일 경로와 소켓 경로를 나눈다. 두 경로 모두 앱과 하드웨어 사이에 커널 버퍼가 있다. Write와 Send는 버퍼에 넣는 순간 돌아오고, Receive만 상대방이 시작한다.

다음에는 이 흐름에 epoll이 끼면 무엇이 달라지는지, 그리고 `sendfile()` 같은 zero-copy가 위 그림에서 어느 복사를 없애는지 정리해 볼 생각이다.

## 참고

- [socket(7) - Linux manual page](https://man7.org/linux/man-pages/man7/socket.7.html)
- [open(2) - O_NONBLOCK와 일반 파일](https://man7.org/linux/man-pages/man2/open.2.html)
- [epoll_ctl(2) - EPERM 조건](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html)
- [NAPI - The Linux Kernel documentation](https://docs.kernel.org/networking/napi.html)
- [Documentation for /proc/sys/vm - dirty_* 설정](https://docs.kernel.org/admin-guide/sysctl/vm.html)
