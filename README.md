# WDTZero

## Using WDTZero with RTCZero on SAMD21

`watchdog.setup(interval)` uses generic clock generator 2 (GCLK2). RTCZero
also programs GCLK2 and can select a different clock source. With a shared
generator, whichever library starts last sets the source for both peripherals.

Use `setupWithClock(interval, generator)` in place of `setup(interval)` to
give the watchdog its own generator. For example, if GCLK7 is free on your
board, the following sketch leaves GCLK2 to RTCZero.

```cpp
#include <RTCZero.h>
#include <WDTZero.h>

RTCZero rtc;
WDTZero watchdog;

void setup() {
  rtc.begin();
  if (!watchdog.setupWithClock(WDT_HARDCYCLE16S, 7)) {
    // Invalid generator. The watchdog was not started.
    while (true) {}
  }
}

void loop() {
  watchdog.clear();
  delay(1000);
}
```

Choose the generator before starting the watchdog. The SAMD21 Arduino core
uses 0, 1 and 3 at startup. The method accepts 2 and 4 through 8 and returns
`false` for other IDs without changing the configuration. It reprograms the
selected generator and cannot detect other libraries using it. Check your
board and peripherals before choosing one. Existing watchdog intervals and
`setup(WDT_OFF)` work as before.
