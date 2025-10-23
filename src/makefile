# Minimal Makefile for ncps
CC ?= gcc
TARGET ?= ncps
CFLAGS ?= -O3
LDLIBS ?= -lpthread

SRCS := $(wildcard *.c)

all: $(TARGET)

$(TARGET): $(SRCS)
	$(CC) $(CFLAGS) $(SRCS) $(LDLIBS) -o $(TARGET)

clean:
	rm -f $(TARGET)
