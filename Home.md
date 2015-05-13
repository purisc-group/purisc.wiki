##Introduction

In recent years, RISC processors have been growing in popularity, largely due
to their reduced power consumption[1]. While it may appear that most popular
performance processors use a complex instruction set (x86), internally these
processors use pipelined RISC instructions, translated from x86 in hardware[2].
We agree that innovation in processor design requires a reduced instruction
set, and would like to demonstrate an extension of this philosophy with a
practically useful Ultimate Reduced Instruction Set Computer (URISC), that is,
a one-instruction processor. 

Implementations of a single instruction computer exist, Oleg Mazonka[3]
implemented a subtract and branch if less than or equal to zero (SUBLEQ)
processor with a simple C compiler. We intended to follow this example by
implementing a SUBLEQ processor on an Altera DE2-115 board. Since this
processor is intended to be used as a heterogeneous compute device, we will
implement an OpenCL compiler and communicate with it using a similar interface
to OpenCL.

##Design Methodology

Our first design decision was to create the simplest possible CPU core, so as
to use as few logic elements (LEs) as possible. In theory, such a CPU core can
be replicated many times on a single FPGA or ASIC die, and its relatively slow
execution time can be offset with parallelism. In an effort to further simplify
our design and to improve its compatibility with other one-instruction
machines, we chose not to use any special function registers, ALUs, or special
instruction sequences to emulate the behaviour of more complex instruction sets
(with the exception of an IO memory region and flag). By abiding by this rule
in each iteration of our design, we guarantee that all versions of the hardware
can be simulated in any software simulator, and will be compatible with any
other truly one-instruction machine. One advantage of such a minimalistic
design is that it does not require any of the additional logic typically found
inside a CPU core, such as instruction decoding, arithmetic logic, or dynamic
scheduling. Our assumption was that the reduction in hardware complexity would
outweigh the decreased execution speed, and that when offset with a large
degree of parallelism, would produce better performance per LE than some
commonly used architectures.

A notable idiosyncrasy of this purist architecture is that it cannot implement
load/store operations without abandoning universality will all one-instruction
machines. As a result, our architecture has no registers, and all memory is
accessible from each instruction (making each instruction 96 bits long).  In
order to implement pointers and arrays with one instruction, it is necessary to
employ self-modifying code. As a result our design does not separate
instruction memory from data memory, and the memory region accessible to each
instruction contains other instructions.

The PURISC is similar to a graphics card in that it has many simple cores
capable of executing tasks in parallel. We decided to look to general purpose
programming on graphics processing units (GPGPU) as a guideline for our
execution of parallelizable tasks. Rather than implementing an operating system
to manage multiple threads of execution, we decided to use the much simpler
OpenCL model, where our device would be a client which is assigned work by our
host computer, which has distributed the work in advance. Rather than writing a
demo program with decision-making code, we chose a largely parallelizable task
(2d convolution). And rather than relying on a slow but simple IO interface
(such as UART), we leveraged the development board’s high-speed ethernet port
to communicate with the host.

###Processor Core

In order to achieve the greatest number of calculations per clock cycle and to
increase the maximum operating frequency of the device, the processor core was
initially divided into a 4-stage pipeline, with stages ‘read instruction’ (RI),
‘read data’ (RD), ‘execute’ (EX), and ‘write back’ (WB). Each stage consisted
of either a memory operation or a calculation, but never both. This was done to
minimize the critical path thereby increasing the maximum operating frequency
of the processor core alone. However, as the design evolved and the
register-based memory was abandoned, the operating frequency of the design was
no longer limited by the processor core but rather by the memory multiplexing
logic. As a result, the pipeline was shortened so that each stage would perform
a memory operation, and optionally a calculation as well, resulting in a
combined EX and WB stage, now referred to simply as EX.

###Memory

The processor core requires that memory provide five reads and one write on
every clock cycle. In order to achieve six memory operations concurrently the
memory was split into an array of 8 individual dual port rams. All addresses
are first fed into a load balancer which decides if core 1 or core 0 within a
compute group gets a turn at the memory during this cycle. The load balancer
then passes the six addresses from the chosen core to the ram array. This
decision is based on a one bit counter, simply flipping between core 1 and core
0 every access. The memory array accepts the six addresses and computes the row
and column numbers for each address to feed to the array. The column number is
the lowest 3 bits of the addresses and selects which dual port ram will be
servicing the given address. The row is the remaining bits of an address and is
used as the index to the given dual port ram. The ram accesses are encoded in
an opcode which is ideally one-hot however this may not necessarily be the
case. If a core has requested addresses that fall into the same dual port ram,
like say adresses 0, 8 and 16, a hazard is incurred and has to be serviced
across multiple clock cycles. After the addresses are fed to the rams, the same
opcodes are passed along to the route section. This section takes the output
data from the rams and, based on the opcodes, assigns it to the appropriate
output data lines. If a hazard was incurred the router will buffer the data
into internal registers so as to not lose the values on the next clock cycle
before assigning data to the outputs. This router can take care of all three
cases, one where the is no hazard, one where the hazard requires a one clock
cycle delay, and the worst case scenario of a two clock cycle delay hazard.
While servicing a hazard the stall signals remain high for both cores to allow
for execution to complete.

###Compiler

The compiler was designed by leveraging the open source compiler infrastructure
tool chain LLVM. This was done because several functions (such as parsing C
code, optimizing code, etc) are not unique to our compiler and we would be able
to reuse LLVM’s work. Using LLVM we would parse C code using Clang as a front
end to generate LLVM Intermediate Representation (IR) assembly. The IR assembly
would then be converted to SUBLEQ assembly using a backend and finally an
assembler would be used to convert the SUBLEQ into machine code. This modular
approach made developing the pieces easier and reduced the complexity. It
allowed us to develop the assembler first, without implementing anything else,
and use it for developing and testing the CPU core. We initially intended to
use LLVM’s framework for developing a backend but that ultimately was
unsuccessful because our processor does not have registers and the framework is
designed for multiple instructions, in a generalize way which did not work well
with our single instruction. We decided it would be easier to write our own
backend ourselves which would parse the IR assembly file Clang generated and
convert it into SUBLEQ assembly.

###OpenCL

Initially, we intended to make an OpenCL implementation for our processor so
that it would be able to be used like a GPU or Coprocessor. Due to time
constraints and complexity, we decided that instead of true OpenCL, we would
create an OpenCL-like implementation. We would follow the general flow of an
OpenCL program without any of the overhead OpenCL has to identify the devices
associated with the platform that is running it, this implementation would be
specific for our processor. The program would consist of compiling an OpenCL
kernel (using the compiler), building the program, setting the arguments and
sending the kernel to the device and receiving a result when complete. This
allowed us to show what OpenCL might look like on our processor without having
to implement absolutely everything required by OpenCL.

##Analysis

We opted to do a Y lumma conversion as a benchmark test between our design and
a NIOS II e softcore on an image of size 640 by 480. The NIOS completes this
task in 575,556,604 clock cycles running at 50 MHz which equates to 11.5
seconds of execution time. Our design can theoretically complete the same task
in 154,636,805 clock cycles (calculated using the output of the compiler)
running at an effective 25 MHz if memory hazards are not taken into account. It
is impossible to factor in memory hazard delays in theoretical calculations as
they are random occurrences. The ideal execution time for our design is then
6.2 seconds. This theoretical result places our design at being 47% faster than
a NIOS core. Our original assumption was that we could clock our design at 100
MHz however design complexity did not allow this, This complexity is largely
rooted in the memory logic. Despite this we have proven what we set out to
prove, that a single core architecture employing parallelism can be useful and
competitive in today’s RISC soft-processor market.

##Implementation

###High Level Layout

In order to realize the single instruction 8 core coprocessor, we had to
implement an assembler, an LLVM IR to SUBLEQ compiler, a host-side IO driver,
an IO protocol, a client-side IO controller, a bootloader and execution
procedure, cache-like memories, as well as various supporting programs and
hardware modules. To run the project outside of simulation, we used an Altera
DE2-115 development board, which houses the Cyclone IV FPGA and 100Mbps
Ethernet PHY. The board was only used for testing and demonstration, and as
such cannot be included in the cost of the design.

The compiler and assembler convert subsets of the C and OpenCL languages to
machine code that is executable by the device. In order to get the machine code
from the host to the device, we use the host’s IO driver, which constructs
ethernet frames in accordance with a protocol we designed, and the client’s IO
controller module, which analyzes the incoming packets and writes them to the
appropriate memory region within the device. The programs are executed by many
pipelined cores in parallel. Memory logic provides each of the core’s pipeline
stages with data on the rising edge after it is requested - behaving like an
extremely large register bank.

Multiple cores within the coprocessor share memory in order to communicate with
one another. In hardware, memory was laid out as local scope and global scope -
corresponding to the OpenCL address spaces in software (__local and __global).
Groups of processing cores sharing local scope are called compute groups. Their
access to local memory is managed by a load-balancer. When any compute group
tries to access global memory, its access is managed by a round-robin
scheduler. Although we decided to implement four compute groups in our design
containing two cores each, this was an arbitrary restriction, and the design
can easily be extended to support any number of cores per compute group, and
any number of compute groups.

![HLD Diagram](http://i.imgur.com/4s9gRqo.png)

###Processor Core

In order to improve the execution efficiency of the device, the processor core
is organized as a 3 stage pipeline. The PURISC pipeline stages are read
instruction (RI), read data (RD), and execute and write back (EX). The RI stage
reads a SUBLEQ instruction, which consists of three memory addresses. Since the
processor must operate on the values at these addresses, the pointer
dereferencing happens in the next stage RD. The EX stage simply executes the
SUBLEQ instruction and writes the data back.

Since the pipeline can potentially begin executing instructions that occur
after a branch, the results from such an instruction must not be written back
to memory, and any branches that follow must be ignored. This process is
commonly referred to as flushing the pipeline, and it is fully supported in the
PURISC processor core. 

Data hazards - situations when data is needed by an instruction before it is
written back by another instruction which is still in the execution pipeline -
are dealt with in the processor core using data forwarding. To achieve this,
each pipeline stage can use the write value of the final stage instead of the
value it has just read from memory. The PURISC processor core can fully support
data forwarding, but support for forwarding recently modified instructions was
never tested and has been disabled. As a result, the compiler must simply add a
noop (i.e. a branch to the next instruction) in any situation where an
instruction rewrites the previous instruction, or the instruction before the
previous instruction. 

###IO Protocol

This project uses a custom network protocol for sending data and programs
between the host and client. The data link layer protocol consists of a header
containing essential metadata to implement a go-back-N arq system. The header,
shown in FIGURE makes arq possible by numbering packets, and aids the IO
controller by specifying the length of each packet and the total length of the
transmission. Fields labeled with lighter text are part of a standard ethernet
frame.

![Protocol Header Diagram](http://i.imgur.com/zbD0Uov.png)

The network protocol could be kept very simple because the client phy will see
every packet sent to it, and because the packets will always be sent in order.
As a result, failed packets can always be detected on the client side by
checking the frame check sequence (FCS), and on the host side by detecting
missing packets in the sequence or by timing out. A simple transaction using
our protocol is shown in FIGURE.

![Protocol ARQ Diagram](http://i.imgur.com/Qa3dxn1.png)

###Client-side IO Controller

The IO controller on the device consists of the io_controller module, the
OpenCores ethmac IP core, and the io_memory_controller. The io_controller
module sets and reads flags from compute groups depending on the state of the
transmission, configures the ethernet MAC module (ethmac) to send or receive
data from appropriate virtual memory regions, and ensures that the sequence IO
reads and writes occur in accordance with the custom protocol. The
io_memory_controller module translates operations virtual memory to actual
memory operations on the corresponding memory module, be it one of the compute
group’s local memories, global memory, or state registers. The purpose of the
ethmac module is to transmit and receive data to and from memory over the
network link, and providing status information and interrupts for the other
modules.

Before any IO operations begin, the IO controller must configure ethmac with
pointers to virtual memory, specifying where data should be written to and read
from. As packets arrive, the IO memory controller intercepts data from the
header and does not write it to any real memory region other than its own
registers. The actual payload of the packet is written either to a compute
group’s local memory module or to the global memory module, depending on the
memory identifier in the packet header. Any errors in transmission are reported
to the IO controller by ethmac’s IRQ register. In addition to translating
addresses and reading protocol headers, the IO memory controller also generates
packet headers for transmission, and generates the entire ARQ packet.

After testing the design on the development board, it became clear that errors
in transmission seldom occurred (they were never observed in any of our tests).
As a result, TX ARQ was never implemented.

###Booting, Execution Sequence, and Memory layout

All of the local scope RAMs in the design are initialized with a bootloader
program that polls the ‘ready flag’. This flag is set by the IO controller when
the transmission of data and programs over the network is complete. After each
core has finished executing the program in its local scope, it sets its ‘done
flag’, and returns to its bootloader, where it will wait for the IO controller
to indicate another successful transmission. When the IO controller sees that
all done flags have been set, it begins transmitting the results back to the
host. 
The bootloader and IO flags use reserved regions of memory that should never
written to during program execution. These regions are shown in FIGURE

![Memory Regions Diagram](http://i.imgur.com/DlDjy9c.png)

###Memory

The design of the core mandates the use of a 6 port memory. In every clock
cycle a processor may request up to five reads an one write for a total of 6
accesses due to its pipelined architecture. The initial design of the memory
was a combinational look up table that could be modified by any core at any
given time. Functionally this was a perfect design as it guaranteed no memory
access latency for any core trying to access it and allowed 6 access ports or
more with ease. Unfortunately this approach burned up a lot of the FPGA
resources and was thus scrapped in favor of utilizing the built-in memory
blocks available. The built-in blocks allowed the design to have 32KB of memory
for each compute group and 128KB of memory shared between all cores for a total
of 256KB. This however came at the cost of complexity. Firstly the M9K blocks
utilized have a 1 clock cycle latency which was overcome by clocking the memory
at double the frequency of the cores. Secondly, the M9K blocks only support the
topology of dual port ram which meant multiple blocks had to be used with
routing logic before and after the ram itself to emulate 6 port operation that
the cores required. The routing logic proved to be too complicated to implement
at a high speed and the entire design was downgraded to run at the same
frequency as the cores. Due to this stall signals had to be implemented to hide
the access latency. These stall signals give the cores an effective frequency
of 25 MHz. This topology also introduced the possibility of hazards as the
cores could now make impossible requests to the ram array. This was dealt with
by implementing hazard detection logic which buffered the output incrementally
and extended the access delay by the necessary amount of cycles to finish
servicing the request. This increased delay was further hidden in the stall
signal to give cores an illusion of a combinational cache. These speed and
complexity tradeoffs were deemed worthy due to the drastic increase in memory
capacity. This design functions very slowly but delivers high capacity memory.
Extensive testing proved the memory to deliver the correct output under all
reasonable operational conditions with the only tradeoff being a speed cap of
50 MHz for the memory, and an effective speed of 25 MHz for the cores.

###Assembler

The assembler reads a SUBLEQ assembly file and resolves all instructions and
variables into addresses. In each SUBLEQ file, you must specify a series of
instructions (labelling them with PROGRAM_MEM_XX identifier at the beginning)
and a series of initial data memory values (labelling them with DATA_MEM_XX
identifier). It starts the program memory addresses at the first location of
memory and fills all memory locations necessary for the instructions. Data
memory starts after a predefined offset, and every time the assembler sees a
new variable, it allocates a new memory location. The assembler is able to
allocate memory for multiple programs in the memory space. It divides the total
memory among all the programs equally and allocates program memory and data
memory into each of those allocated spaces. 

###Compiler Backend

The backend reads an IR assembly file and converts it to SUBLEQ assembly. For
each instruction it sees, it determines the type of instruction and then
generates the appropriate conversion from IR to SUBLEQ. When literals are
involved in operations (such as adding 5), the most efficient way to implement
this is to initialize a constant in data memory so each conversion will add a
certain number of instructions to program memory and a certain number of values
to initial data memory. Most of the cross compile instructions were
straightforward except for pointer and multiplication and division. To
implement pointer, instructions had to be written which would rewrite
instructions yet to be executed once the pointer values had been resolved.
Multiplication involved decomposing one argument into powers of 2 and
successively adding an appropriate number of times. Division was implemented in
a similar fashion with subtractions. See Appendix B for pseudo code of the
algorithm. Not all features of OpenCL were implemented. Due to the lack of an
ALU, we opted to only support signed integers and operations related to signed
integers. In order to implement kernel behaviour, the entire kernel program is
wrapped in a loop that will loop through all the indices the kernel is
responsible for and when the loop is done, set a specific location in memory
corresponding to the “done” flag. These are stored in a certain location of
data memory (again, the exact location gets resolved by the assembler).

###OpenCL-like Implementation

The OpenCL-like implementation was also written in Python. First when you
create a kernel object in your program, the compiler is called to compile the
OpenCL kernel you specified. There are a number of locations that cannot be
determined at compile time (such as the pointers to arguments to the function)
so the compiler will return a list of locations that it could not resolve. The
next step is to set up the argument using set methods to the kernel object.
Finally, you tell the kernel how you want to split up the data among cores
(very similar fashion to OpenCL) and execute the kernel. The execution call
will use the arguments that were set to resolve where the input argument data
will be in global memory and will be able to determine the value of the points,
allowing those values to be set (previously missing). Then the kernel objects
breaks up the 8 memory blocks (one for each core, but 2 for each compute group)
and global memory and sends it over ethernet to the Processor. It then waits
for a response, and returns that to the host program.

##References

[1] David A. Patterson. (2014, August 6). Instruction Sets Should Be Free: The
Case for RISC V [Online]. Available:
http://www.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-146.pdf

[2] David. A. Patterson. (2012). Computer Organization and Design: The Hardware
/ Software Interface (4th ed.) [Book]

[3] Oleg Mazonka A Simple Multi-Processor Computer Based on Subleq
