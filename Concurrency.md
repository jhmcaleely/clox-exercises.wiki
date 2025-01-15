The microcontroller I am currently experimenting with (The Raspberry Pi Pico family) has two clear needs for concurrent software execution.

Firstly, it manages hardware and other events via CPU interrupts, which can come at any time. The function run in response will intrude into whatever is currently executing on the CPU.

Secondly, it offers two CPU cores, which can both execute instructions at the same time.

The chip contains a boot sequence, but otherwise offers software the 'bare metal' of the chip. I'm building on the Pico C SDK, which offers a rich C runtime, and extensions to interact with the many peripherals on the chip.

Notably not included is an OS, so there is no scheduler or thread concept.

I'd like to use a language that supports this concurrency, so that it is easier to reason about it. I'm inspired by:

 - Co-routines, for example those in Lua
 - Go, and it's model of Goroutines & Channels

I believe I need to extend both. Both lack an explicit model for interrupt service routines (although, perhaps they *could* be goroutines?). Lua only supports co-operative concurrency, so would not use both cores by default.

My objective is to write software that makes use of interrupts to trigger activity, but is otherwise in a low power state. Along the way, I'd like to be able to model co-operatively scheduled concurrent tasks within the language, and make use of both cores for compute when needed. It may be useful to divide the problem domain across cores, with some minimal communication between them.