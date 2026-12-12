---
title: "Supermicrocomputer"
github: "https://github.com/untitled-duck/Supermicrocomputer"
description: "A distributed array of microcontroller that acts as a small supercomputer for parallel computing"
created_at: "06-12-2026"
total_time: "TBD"
---

# December 6, 2026: Journal entry 1º 

## Pinning things down
Before starting anything I wanted to make a rough design of the project and parts I'll need.
I made this diagram to show the structure
![image](https://cdn.hackclub.com/01a24c0d-1284-7db2-ae8f-0c6e4b1eac9f/paste-1796572254190.png)
- The ESP32 decodes a given file in a language I called tasklang(WIP) and splits it into n (n being the number of units) number of parts equally 
- The ESP32 distributes each part to each unit's scheduler over SPI
- Each scheduler divides its assigned part equally for each worker (number of workers per unit TBD) and sends the tasks over SPI
- When a worker is finished it sends an interrupt to the pico (each worker having an assigned GPIO in the pico so interrupts don't get mixed)
- The pico then gathers the results and sends an interrupt to the ESP32
- The ESP32 gathers and processes the results

## Microcontrollers
I went with each microcontroller for a reason
- The ESP32 is the most powerful one that I have on hand and is widely supported
- I already have multiple pi picos and they are widely supported
- For the workers I went with the ATtiny1614 because they are pretty much the best option of the tinyAVR series that supports SPI and are under 1€(I expect around 10-25 workers per unit and 2-5 units so price is important), I found useful the [Wikipedia page that classifies each chips capabilities](https://en.wikipedia.org/wiki/ATtiny_microcontroller_comparison_chart). I went with the TinyAVR series because they are widely supported and have non BGA options (i don't have the equipment ot work with BGA)
**Total time spent: 0.75h**


# December 10, 2026: Journal entry 2º 
Since until my aliexpress package arrives I can't really start coding I started designing the human readable language and thinking how am I going to fit everything the worker needs into 2KB of SRAM
Not much to say, Taskcode is assembly-like and quite simple, hopefully tomorrow i will have more time to finish the language and start the translator
**Total time spent: 0.6h**
# December 10, 2026: Journal entry 3º
Finished more or less the language and started with the bytecode. Not that many changes but I have learnt much more about the attiny1614 and the avr-libc.
Now I have planned out in my head much better how the interpreter is going to work, if my package takes too much to arrive I might start writing out the structure of the interpreter in C.
**Total time spent: 2h**