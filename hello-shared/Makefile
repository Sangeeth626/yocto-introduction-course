CROSS_COMPILE ?= aarch64-linux-
CC = $(CROSS_COMPILE)gcc
CFLAGS = -Wall -Wextra

.PHONY: all clean

all: hello libmessage.so

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

libmessage.so: message.o
	$(CC) -shared -o libmessage.so message.o

main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

hello: main.o libmessage.so
	$(CC) -o hello main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f hello libmessage.so main.o message.o
