# USB serial protocol (v0.1)

The firmware communicates over native USB Serial/JTAG. The host opens the serial device at 115200 (the host setting; this is USB, not external UART). It must tolerate diagnostic lines and send raw binary frames, not hex strings or newline-terminated text.

## Host to device: EasyCon HID state

Each frame contains a complete state. Pack the following 7 bytes in order into a 56-bit MSB-first stream, split it into eight 7-bit values, then set bit 7 of the final value only.

| Raw byte | Meaning |
| --- | --- |
| 0 | Button mask high byte |
| 1 | Button mask low byte |
| 2 | Hat (0 up, then clockwise through 7; 8 neutral) |
| 3–6 | LX, LY, RX, RY (0–255, 128 neutral; Y increases downward) |

Button bits 0–13 are Y, B, A, X, L, R, ZL, ZR, Minus, Plus, LClick, RClick, Home, Capture; bits 14–15 are unused. The firmware inverts Y when converting to controller coordinates.

Reference Python encoder (no dependency):

```python
def encode_state(buttons=0, hat=8, lx=128, ly=128, rx=128, ry=128):
    raw = bytes([buttons >> 8, buttons & 255, hat, lx, ly, rx, ry])
    value = int.from_bytes(raw, "big")
    frame = bytearray((value >> shift) & 0x7f for shift in range(49, -1, -7))
    frame[-1] |= 0x80
    return bytes(frame)

assert encode_state().hex() == "0000010804020180"
assert encode_state(0xa55a, 6, 1, 127, 128, 255).hex() == "525640600b7e01ff"
```

Send the current state periodically (the remote controller uses a 500 ms keepalive). Firmware reverts to neutral after 1.2 seconds without fresh valid input. Send neutral explicitly when ending control.

## Device to host

The device emits newline-delimited text, interleaved with ESP-IDF boot and informational logs. Buffer partial lines and ignore unrecognized messages. Some telemetry is cumulative since boot and should be reset or treated as a new epoch on reconnect/reset.

| Line | Values |
| --- | --- |
| DI | Input state change event |
| RV:seq:strong:weak | Rumble sequence and strong/weak raw intensity (0–1023) |
| DC:units | BLE connection interval in 1.25 ms units |
| DQ:free:ceiling:congestion:pending:completed | BLE queue metrics |
| DX:changes:presses:releases | Input transition counters |
| DH:enqueued:enqueueChanges:dequeued:dequeueChanges:drops | HID queue metrics |
| DB:notifications:changes | BLE notification counters |
| DR:duplicates:depth:highWater:failures:recoveries | HID reliability counters |

The remote controller accepts the older three-field DQ line as well. Free-form log text is diagnostic rather than a stable API. Keep the frame format and documented telemetry backwards compatible within this protocol version. If an incompatible change is needed, coordinate firmware and host releases rather than silently changing the format.
