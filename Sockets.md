# Sockets

Sockets are a way to speak to other programs using standard Unix file descriptors. To get the file descriptor for network communication, we need to make a call to the ```socket()``` system routine. It return the socket descriptor. We communicate through it using ```send()``` and ```recv()``` socket calls. 

We can also use ```read()```and ```write()```, but ```send()``` and ```recv()``` offer much greater control over the data transmission.

## send()

Send data out over a socket. ```send()``` is used fot TCP SOCK_STREAM connected sockets. the parameter **s** is the socket, **buf** is a pointer to the data, len is the number of bytes you want to send, and flags allows to specify more information about the data is to be sent (set to 0 if it's "normal" data).

```c
#include <sys/types.h>
#include <sys/socket.h>

ssize_t	send(int s, const void *buf, size_t len, int flags);
```

|	MACRO	|	Description	|
|---		|---			|
|	MSG_OOB	|	Send *out-of-bound* data on sockets. The receiver will receive the signal ```SIGURG``` and can receive this data without receiving all the rest of the "normal" data in the queue.|
|	MSG_DONTROUTE	|	Keep the data in local, don't sending it over a router. |

### return value

Returns the number of bytes actually send, or -1 on error. The number of bytes might be less than expected (It can be handled). if the socket has been closed, we will get the signal SIGPIPE.

## recv()

Receive data on a socket.

## stream sockets