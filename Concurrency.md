The microcontroller I am currently experimenting with (The Raspberry Pi Pico family) has two clear needs for concurrent software execution.

Firstly, it manages hardware and other events via CPU interrupts, which can come at any time. The function run in response will intrude into whatever is currently executing on the CPU.

Secondly, it offers two CPU cores, which can both execute instructions at the same time.

The chip contains a boot sequence, but otherwise offers software the 'bare metal' of the chip. I'm building on the Pico C SDK, which offers a rich C runtime, and extensions to interact with the many peripherals on the chip.

Notably not included is an OS, so there is no scheduler or thread concept.