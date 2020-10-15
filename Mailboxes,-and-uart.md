Mailboxes
=======================

Before we could go on with UART0, we need mailboxes. So in this page introduce the mailbox interface.
We'll use it to query the board's serial number and print that out on UART1.

NOTE: qemu does not redirect UART1 to terminal by default, only UART0, so you have to use `-serial null -serial stdio`.

# Uart.h, uart.c
--------------

`uart_hex(us);` prints out a binary value in hexadecimal format.
A very minimal implementation.

`uart_init()` initializes the device and maps it to the GPIO ports.

`uart_send(c)` sends a character over the serial line.

`uart_getc()` receives a character. The carrige return character (13) will be converted into a newline character (10).

`uart_puts(s)` prints out a string. On newline, a carrige return character will also be sent (13 + 10).

# Mbox.h, mbox.c
--------------

The mailbox interface. First we fill up the message in `mbox` array, then we call
`mbox_call(ch)` to pass it to the GPU, specifying the mailbox channel.
In this example we have used the [property channel](https://github.com/raspberrypi/firmware/wiki/Mailbox-property-interface),
which requires the message to be formatted as:

```
 0. size of the message in bytes, (x+1)*4
 1. MBOX_REQUEST magic value, indicates request message
 2-x. tags
 x+1. MBOX_TAG_LAST magic value, indicates no more tags
```

Where each tag looks like:

```
 n+0. tag identifier
 n+1. value buffer size in bytes
 n+2. must be zero
 n+3. optional value buffer
```
Example | Uart init
-------------------
```
    /* set up clock for consistent divisor values */
    mbox[0] = 9*4;
    mbox[1] = MBOX_REQUEST;
    mbox[2] = MBOX_TAG_SETCLKRATE; // set clock rate
    mbox[3] = 12;
    mbox[4] = 8;
    mbox[5] = 2;           // UART clock
    mbox[6] = 4000000;     // 4Mhz
    mbox[7] = 0;           // clear turbo
    mbox[8] = MBOX_TAG_LAST;
    mbox_call(MBOX_CH_PROP);
```

