# Serial console on macOS (Nucleo UART, 115200 baud)

## Open
Find the port (the number can change after reconnecting):

```bash
ls /dev/cu.usbmodem*
```

Open it, using the port shown above:

```bash
screen /dev/cu.usbmodem11303 115200
```

## Quit
Press **Ctrl+A**, release, then **K**, then **Y**.

Closing the Terminal window does not quit `screen`. It keeps holding the port.

## "Could not find a PTY" or port busy
List leftover sessions:

```bash
screen -ls
```

Reconnect to one, or close it (replace `<id>` with the number shown):

```bash
screen -r <id>
screen -X -S <id> quit
```
