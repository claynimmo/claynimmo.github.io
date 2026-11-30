---
layout: default
title: Portfolio | TCP/IP Protocol
---

[Home](../../../../index.md) / [Smaller Projects](../index.md) /

# TCP/IP Protocol

The TCP/IP code is written using POSIX sockets, and so is only usable on Unix operating systems. The code has methods for creating and connecting to a server, and sending and receiving messages. Receive includes a non-blocking version, to allow the program to perform other tasks while waiting.
## Header
```c
#include <stdio.h>
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <stddef.h>
#include <string.h>

#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <signal.h>
#include <errno.h>
#include <poll.h>

#ifndef TCPIP
#define TCPIP

#define MAX_MESSAGE_LENGTH 4096U
#define CONTROLLER_PORT 3001

#define RECIEVE_OK 1
#define RECIEVE_DISCONNECT -1
#define RECIEVE_TIMEOUT -2

/* error codes for when trying to connect to the server */
#define SOCKET_FAILURE -1
#define CONNECTION_FAILURE -2
#define BIND_FAILURE -3
#define LISTEN_FAILURE -4

extern volatile sig_atomic_t stop_flag;

typedef struct {
    uint8_t buf[4096];
    size_t used;
} recv_state_t;

void send_message(int fd, const char *buffer);
char *receive_message(int fd);
int connect_to_server(void);
int create_server(void);
char *receive_message_unblocked(int fd);

#endif
```

## Create and Connect to Server

```c

// ignore sigpipe to prevent the server from closing on disconnects
static void ignore_sigpipe(void){
    struct sigaction sa;
    memset(&sa, 0, sizeof(sa));
    sa.sa_handler = SIG_IGN;
    sigaction(SIGPIPE, &sa, NULL);
}

// configures the server adress and hosts it on port 3001. Returns the server fd, or several failure types
int create_server(void){
    ignore_sigpipe();s
    struct sockaddr_in serveraddr;
    int serverfd;

    serverfd = socket(AF_INET, SOCK_STREAM, 0);
    if(serverfd == -1){
        return SOCKET_FAILURE;
    }

    int opt = 1;
    if(setsockopt(serverfd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt)) < 0){
        close(serverfd);
        return SOCKET_FAILURE;
    }

    memset(&serveraddr, 0, sizeof(serveraddr));
    serveraddr.sin_family = AF_INET;
    serveraddr.sin_port = htons(CONTROLLER_PORT);
    serveraddr.sin_addr.s_addr = htonl(INADDR_LOOPBACK);

    if(bind(serverfd, (struct sockaddr*)&serveraddr, sizeof(serveraddr)) < 0){
        close(serverfd);
        return BIND_FAILURE;
    }

    if(listen(serverfd, SOMAXCONN) < 0){
        close(serverfd);
        return LISTEN_FAILURE;
    }
    return serverfd;
}

// connect to TCP server, returning the fd. It returns SOCKET_FAILURE on an error.
int connect_to_server(void){
    struct sockaddr_in serveraddr;
    int serverfd;

    serverfd = socket(AF_INET, SOCK_STREAM, 0);
    if(serverfd == -1){
        return SOCKET_FAILURE;
    }

    memset(&serveraddr, 0, sizeof(serveraddr));
	serveraddr.sin_family = AF_INET;
	serveraddr.sin_port = htons(CONTROLLER_PORT);
	serveraddr.sin_addr.s_addr = htonl(INADDR_ANY);

    if(connect(serverfd, (struct sockaddr *)&serveraddr, sizeof(serveraddr)) == -1){
        close(serverfd);
        return CONNECTION_FAILURE;
    }

    return serverfd;
}
```

## Send Message
The message sends a header and the message, where the header is the amount of bytes being sent.

```c
// repeately sends bytes until all bytes in the buffer have been successfully sent
static void send_bytes(int fd, const void *buffer, size_t bytes_to_send){
    const char *ptr = buffer;
    size_t remain = bytes_to_send;

    while (remain > 0) {
        ssize_t sent = write(fd, ptr, remain);
        if (sent == -1) {
            if (errno == EINTR) continue;
            perror("write()");
            return;
        }
        ptr += sent;
        remain -= sent;
    }
}

// sends the length of the message, to assist in receiving
static void send_message_length(int fd, size_t buffer_size){
    uint32_t message_length = htonl((uint32_t)buffer_size);
    send_bytes(fd, &message_length, sizeof(message_length));
}

// sends the length of the message, followed by the message
void send_message(int fd, const char *buffer){
    size_t buffer_size = strlen(buffer);
    send_message_length(fd, buffer_size);
    send_bytes(fd, buffer, buffer_size);
}
```

## Receive Message

```c

// loops repreatedly until all bytes have been read and stored in the buffer, with a timeout to prevent endless waiting
static int receive_bytes(int fd, void *buffer, size_t bytes_to_read, int timeout_ms){
    char *ptr = buffer;
    size_t remain = bytes_to_read;

    while (remain > 0) {
        struct pollfd pfd = {
            .fd = fd,
            .events = POLLIN
        };

        int rc = poll(&pfd, 1, timeout_ms);
        if(rc == 0){
            errno = EAGAIN;
            return RECIEVE_TIMEOUT;
        }

        if(rc < 0){
            if(errno == EINTR) continue;
            perror("poll()");
            return RECIEVE_DISCONNECT;
        }

        ssize_t received = read(fd, ptr, remain);

        if(received == 0){
            fprintf(stderr, "ERROR: Unexpected end of stream.\n");
            return RECIEVE_DISCONNECT;
        }
        if(received < 0){
            if(errno == EINTR) continue;
            if(errno == ECONNRESET) return RECIEVE_DISCONNECT;
            perror("read()");
            return RECIEVE_DISCONNECT;
        }

        ptr += received;
        remain -= received;
    }
    return RECIEVE_OK;
}

// receive the length portion of the sent package. Returns 0 if the function failed
static uint32_t receive_message_length(int fd){
    uint32_t length;
    int ok = receive_bytes(fd, &length, sizeof(length), SAFETY_HEARTBEAT_TIMEOUT_MS);
    if(ok == RECIEVE_DISCONNECT || ok == RECIEVE_TIMEOUT){
        return 0;
    }
    uint32_t proper_length = ntohl(length);
    return proper_length;
}

// receives the entire message, first receiving the message length and using that to obtain the rest of the message
// The output may be NULL on failure. The message has to be freed after use
char *receive_message(int fd){
    uint32_t message_length = receive_message_length(fd);
    if (message_length == 0 || message_length > MAX_MESSAGE_LENGTH)
        return NULL;
    char *buffer = malloc(message_length + 1);
    if (!buffer) {
        perror("malloc()");
        return NULL;
    }

    buffer[message_length] = '\0';
    int ok = receive_bytes(fd, buffer, message_length,SAFETY_HEARTBEAT_INTERVAL_MS);

    if (ok != RECIEVE_OK) {
        free(buffer);
        return NULL;
    }
    return buffer;
}
```

## Receive Non-Blocking
Receiving messages can be significantly delayed, especially if the sent message is long, and so is important to allow the program to continue other tasks.

```c
static recv_state_t rstate = { .used = 0 };

// non blocking version of receive function, writing to a global rstate variable to handle the total receiving.
static int recv_nonblocking(int fd){
    ssize_t n = recv(fd, rstate.buf + rstate.used, sizeof(rstate.buf) - rstate.used, MSG_DONTWAIT);
    if (n > 0) {
        rstate.used += n;
        return RECIEVE_OK;
    }
    if(n == 0)
        return RECIEVE_DISCONNECT;
    if(errno == EAGAIN || errno == EWOULDBLOCK || errno == EINTR)
        return RECIEVE_OK;
    return RECIEVE_DISCONNECT;
}

// receive the entire message unblocked. The message is NULL until the entire message is read, then it becomes the message
// the message must be freed after use if it is not NULL
char *receive_message_unblocked(int fd){
    int rc = recv_nonblocking(fd);
    if(rc == RECIEVE_DISCONNECT)
        return NULL;
    if(rstate.used < 4)
        return NULL;

    uint32_t msg_len;
    memcpy(&msg_len, rstate.buf, sizeof(msg_len));
    msg_len = ntohl(msg_len);

    if(msg_len == 0 || msg_len > MAX_MESSAGE_LENGTH) {
        rstate.used = 0;
        return NULL;
    }

    if(rstate.used < 4 + msg_len)
        return NULL;

    char *msg = malloc(msg_len + 1);
    if(!msg)
        return NULL;

    memcpy(msg, rstate.buf + 4, msg_len);
    msg[msg_len] = '\0';

    size_t remaining = rstate.used - (4 + msg_len);
    memmove(rstate.buf, rstate.buf + 4 + msg_len, remaining);
    rstate.used = remaining;

    return msg;
}
```