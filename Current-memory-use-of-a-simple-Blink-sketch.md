## ESP8266

blink sketch
```
Executable segment sizes
IROM   *: 228440          - code in flash         (default or ICACHE_FLASH_ATTR)
IRAM   *: 26564   \ 32768 - code in IRAM          (ICACHE_RAM_ATTR, ISRs...)
DATA   *: 1236  )         - initialized variables (global, static) in RAM\HEAP
RODATA *: 1528  ) \ 81920 - constants             (global, static) in RAM\HEAP
BSS    *: 25208 )         - zeroed variables      (global, static) in RAM\HEAP
Program size: 257,768 bytes (used 25% of a 1,044,464 byte maximum) (2.45 secs)
Minimum Memory Usage: 27972 bytes (34% of a 81920 byte maximum)
``` 
 
using CoopTask
```
Executable segment sizes
IROM   *: 237692          - code in flash         (default or ICACHE_FLASH_ATTR)
IRAM   *: 26900   \ 32768 - code in IRAM          (ICACHE_RAM_ATTR, ISRs...)
DATA   *: 1244  )         - initialized variables (global, static) in RAM\HEAP
RODATA *: 1652  ) \ 81920 - constants             (global, static) in RAM\HEAP
BSS    *: 25504 )         - zeroed variables      (global, static) in RAM\HEAP
Program size: 267,488 bytes (used 26% of a 1,044,464 byte maximum) (30.84 secs)
Minimum Memory Usage: 28400 bytes (35% of a 81920 byte maximum)
```

CoopTask adds:
```
IROM: 9252
IRAM: 336
DATA: 8
RODATA: 124
BSS: 296
Program size: 9,720
Minimum Memory Usage: 428
```

## ATmega328P

blink sketch
```
Compiling 'CoopMemoryTest' for 'ATmega328P (3.3V, 8 MHz) (Arduino Pro or Pro Mini)'
Program size: 928 bytes (used 3% of a 30,720 byte maximum) (1.09 secs)
Minimum Memory Usage: 9 bytes (0% of a 2048 byte maximum)
```
 
using CoopTask
```
Compiling 'CoopMemoryTest' for 'ATmega328P (3.3V, 8 MHz) (Arduino Pro or Pro Mini)'
Program size: 5,510 bytes (used 18% of a 30,720 byte maximum) (0.97 secs)
Minimum Memory Usage: 161 bytes (8% of a 2048 byte maximum)
```

CoopTask adds:
```
Program size: 4582
Minimum Memory Usage: 152
```

## ESP32

blink sketch
```
Program size: 207,753 bytes (used 16% of a 1,310,720 byte maximum) (24.62 secs)
Minimum Memory Usage: 15228 bytes (5% of a 327680 byte maximum)
```
 
using CoopTask
```
Program size: 210,989 bytes (used 16% of a 1,310,720 byte maximum) (5.10 secs)
Minimum Memory Usage: 15348 bytes (5% of a 327680 byte maximum)
```

using CoopTask with unofficial local patch to delay()
```
Program size: 210,261 bytes (used 16% of a 1,310,720 byte maximum) (8.91 secs)
Minimum Memory Usage: 15340 bytes (5% of a 327680 byte maximum)
```

CoopTask adds:
```
Program size: 3236
Minimum Memory Usage: 120
```
Comment: On ESP32, the simple sketch uses the minimal set of FreeRTOS features, while CoopTask is heavily based on the task and scheduler API of FreeRTOS, which was required by the ESP32 Arduino core maintainers.

## The code
```cpp
/*
    Name:       CoopMemoryTest.ino
    Created:	2019-11-12 13:14:04
*/

#define USECOOPTASK

#ifdef USECOOPTASK
#include <CoopTaskBase.h>
#include <CoopTask.h>
#include <CoopSemaphore.h>
#include <CoopMutex.h>
#include <BasicCoopTask.h>
#endif

void blink()
{
    digitalWrite(LED_BUILTIN, LOW);
    delay(100);
    digitalWrite(LED_BUILTIN, HIGH);
    delay(100);
}

void setup()
{
    pinMode(LED_BUILTIN, OUTPUT);
#ifdef USECOOPTASK
#ifdef ESP8266
    CoopTaskBase::useBuiltinScheduler();
#endif
    createCoopTask("blink", []() { for (;;) blink(); return 0; });
#endif
}

// Add the main program code into the continuous loop() function
void loop()
{
#ifndef USECOOPTASK
    blink();
#elif !defined(ESP8266)
    runCoopTasks([](const CoopTaskBase* const) {});
#endif
}
```