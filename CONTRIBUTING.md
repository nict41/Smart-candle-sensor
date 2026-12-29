# Contributing

Nobody has built this sensor yet, so the most useful thing you can do is build one and
[say how it went](https://github.com/nict41/Smart-candle-sensor/issues).

## If you build one

Please include:

- the board and sensors you used, and any change to the wiring
- the value of R1, and the distance from the sensor to the candle
- readings with the candle lit and unlit, taken with `DEBUG_CSV 1` in `config.h`
- what works and what doesn't in Zigbee2MQTT or ZHA

Photos of the finished sensor are welcome too.

## Changing the firmware

The detection code in `FlameDetector.h` doesn't need the hardware, so you can test it on a
computer with a C++17 compiler:

```bash
make -C firmware/test
```

Add a test there when you change how a flame is detected. The rest of the firmware can
only be tested on a board, so say in the pull request whether you did.

## Pull requests

1. Create a branch from `main`.
2. Update the wiring, parts list and design document if your change affects them.
3. Describe what you tested and how.

## License

By contributing you agree that your work is released under the
[MIT License](LICENSE).
