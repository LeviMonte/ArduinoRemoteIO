# ModbusResponder

A tiny Modbus TCP server for Arduino. It answers one kind of request, Read Holding Registers (function code 03), so a PLC or SCADA system can read values from your board without pulling in a full Modbus library.

I wrote it during my summer at Jefferson Lab (SRGS internship). I was reading cryogenic pressure transducers with an Arduino and serving the readings to an Allen-Bradley PLC, and the standard Modbus library didn't leave enough of the board's 2 KB of RAM for anything else. The PLC only ever asks for holding registers, so I wrote a server that handles exactly that. It freed up about 1 KB of RAM and 11 KB of flash.

It's header-only and has no dependencies besides the Arduino core. It works with anything that implements Arduino's `Client` class (Ethernet, WiFi, and so on). Your sketch owns the register array and fills it however you want; the library just answers requests for it.

## Installing

In the Arduino IDE: Sketch → Include Library → Manage Libraries, search for `ModbusResponder`, and install.

Or download this repo as a ZIP and use Sketch → Include Library → Add .ZIP Library.

## Quick start

```cpp
#define MODBUS_MAX_REGS 2        // how many registers you're serving
#include <ModbusResponder.h>

uint16_t holdingRegs[MODBUS_MAX_REGS] = { 0 };
ModbusResponder responder(holdingRegs, MODBUS_MAX_REGS, /* baseAddr */ 0);

// in loop(), when a client has data:
responder.serve(client);         // any Arduino Client, e.g. EthernetClient
```

## API

```cpp
ModbusResponder(uint16_t* regs, uint16_t regCount, uint16_t regBaseAddr);
```

| Parameter     | What it is |
|---------------|------------|
| `regs`        | Your holding-register array. You own it and update it. |
| `regCount`    | How many registers are in it (capped at `MODBUS_MAX_REGS`). |
| `regBaseAddr` | The Modbus address that `regs[0]` maps to. |

```cpp
bool serve(Client& client);
```

Handles one request. Call it once per loop when the client has data. It returns `false` if you should drop the connection (bad framing, short read, or the socket closed).

### Why you set `MODBUS_MAX_REGS` yourself

Define it before the `#include` to size the internal buffer. If you don't, it defaults to 125, the most FC03 allows, which wastes RAM on small boards. This is also why the library is header-only: a `#define` in your sketch can only reach code in a header, not a separately compiled `.cpp`.

## Examples

- **BasicHoldingRegisters**: the smallest working sketch. Serves two registers with demo values over Ethernet.
- **example_transducer**: the real use case. Two 4–20 mA pressure transducers read through a shunt resistor and the ADC, filtered, and served to a PLC.
- **real_transducer**: the original hand-written version I pulled this library out of. It does the Modbus framing inline, so you can see what `serve()` is doing under the hood.

## Limits

Only Read Holding Registers over Modbus TCP. Any other function code gets an "illegal function" exception (0x01), and out-of-range requests get "illegal data address" (0x02). If you need writes, more function codes, or Modbus RTU over RS-485, use [ArduinoModbus](https://github.com/arduino-libraries/ArduinoModbus) instead. This library trades all of that for being small.

Protocol reference: [Modbus Application Protocol v1.1b3](https://www.modbus.org/specs.php).

## License

Apache 2.0. See [LICENSE](LICENSE).
