Sockets are a way to speak to other programs using standard Unix file descriptors. To get the file descriptor for network communication, we need to make a call to the ```socket()``` system routine. It return the socket descriptor. We communicate through it using ```send()``` and ```recv()``` socket calls. 

We can also use ```read()```and ```write()```, but ```send()``` and ```recv()``` offer much greater control over the data transmission.

## socket()

```socket()``` creates an endpoint for communication and returns a file descriptor that refers to that endpoit.

```c
#include <sys/socket.h>

ssize_t	socket(int domain, int type, int protocol);
```

Valid socket types include **SOCK_STREAM** to open a stream socket, **SOCK_DGRAM** to open a datagram socket, and **SOCK_RAW** to open a raw socket to access the IP protocol directly.

* **0** and **IPPROTO_TCP** for TCP stream sockets
* **0** and **IPPROTO_UDP** for datagram socket
* **IPPROTO_SCTP** for SCTP stream sockets

### example :

```c
int	serverSocket = socket(AF_INET, SOCK_STREAM, 0);
```
AF_INET		->	Internet protocol v4 addresses (IPV4) \
SOCK_STREAM	->	TCP socket

## sockaddr - type

```sockaddr``` is a structure for a socket address. ```sockaddr_in``` stand for an IPV4 Internet domain socket address. ```sockaddr_in6``` describes an IPV Internet domain socket address. 

### example :
```c
	sockaddr_in	serverAdress;
	serverAdress.sin_family = AF_INET;
	serverAdress.sin_port = htons(8080); // Converts port to network byte order.
	serverAdress.sin_addr.s_addr = INADDR_ANY; // Accept connections on any IP.
```

## bind()

```c
#include <sys/socket.h>

int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

When a socket is created with ```socket()```, it has no address assigned to it. ```bind()``` assings the address specified by **addr** to the socket reffered to by the file descriptor **sockfd**. addrlen specifies the size. It's similar to assigning a name to a socket.

**Return value**

On success, zero is returned, on error, -1 is returned and **errno** is set to indicate the error. In **webserv** checking the value of **errno** to adjust the server behaviour is strictly **FORBIDDEN** after performing a **read** or **write** operation.

## send()

Send data out over a socket. ```send()``` is used fot TCP SOCK_STREAM connected sockets. the parameter **s** is the socket, **buf** is a pointer to the data, len is the number of bytes you want to send, and flags allows to specify more information about the data is to be sent (set to 0 if it's "normal" data).

```c
#include <sys/socket.h>

ssize_t	send(int s, const void *buf, size_t len, int flags);
```

|	MACRO	|	Description	|
|---		|---			|
|	MSG_OOB	|	Send *out-of-bound* data on sockets. The receiver will receive the signal ```SIGURG``` and can receive this data without receiving all the rest of the "normal" data in the queue.|
|	MSG_DONTROUTE	|	Keep the data in local, don't sending it over a router. |

**Return value**

Returns the number of bytes actually send, or -1 on error. The number of bytes might be less than expected (It can be handled). if the socket has been closed, we will get the signal SIGPIPE.

## recv()

Receive data on a socket.

## stream sockets